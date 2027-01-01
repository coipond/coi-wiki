# nftables Monitoring Internals

> **Technical deep-dive.** This page documents the internals of Coi's nftables
> network monitoring — the LOG-rule layout, kernel log format, detection
> pipeline, and threat model. For user-facing setup and configuration, see
> [Security Monitoring](Security-Monitoring).

## Overview

Coi's nftables-based network monitoring provides event-driven, kernel-level visibility into the IPv4 container traffic that the host forwards. Traffic from the container to the host itself, such as the Incus bridge gateway, is not seen. Forwarded IPv6 traffic is not seen either: every LOG rule matches IPv4 only. Unlike polling-based monitoring that samples the TCP and UDP connection tables (IPv4 and IPv6) every `poll_interval_sec` seconds (default: 2), nftables monitoring captures forwarded network events at the kernel level, including short-lived connections, blocked attempts, and DNS queries. Ordinary traffic is logged up to `rate_limit_per_second` packets/second (default: 100); see [Rate Limiting Strategy](#rate-limiting-strategy).

## Architecture

```text
Container Network Activity
    ↓
ip filter FORWARD chain (kernel)
    ↓ (LOG rules inserted at the top of the chain)
Kernel logs → journald
    ↓
NFT Daemon (internal/nftmonitor/)
    ├─ JournalReader: Stream kernel logs
    ├─ LogReader: Parse nftables entries
    ├─ NetworkDetector: Analyze threats
    └─ Daemon: Orchestrate + integrate with responder
    ↓
ThreatEvent → Responder (pause/kill) + AuditLog
```

## What It Detects

### Network Threats (Real-Time)

**CRITICAL Level:**

- **Metadata endpoint access** - `169.254.169.254` (cloud provider metadata)
- **Suspicious ports** - 1234, 4444, 5555, 6666, 6667, 6697, 8080, 12345, 31337 (common C2/backdoor ports), except a host and port you permitted explicitly and, in restricted, allowlist and none mode, a private address that the firewall does not allow on that port: the private network check runs first and rates it as private network access

**HIGH Level:**

- **Private networks** - 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10 (should be blocked by firewall), except a destination and port the container's firewall rules deliberately accept, such as a `[[network.hosts]]` LAN service, and except in `open` and `learn` mode, which allow LAN traffic; WARNING when the firewall rejects the attempt, HIGH for a burst or a TCP connection past its handshake
- **Allowlist violations** - In allowlist and none mode, connections to an address outside the allowlist that the firewall does not allow on that port (in `none` mode the allowlist is empty, so every address counts as outside it), except a private address, the metadata endpoint, or a suspicious port not permitted explicitly for that host, which an earlier check rates first; WARNING when the firewall rejects the attempt, HIGH for a burst or a TCP connection past its handshake

**WARNING Level:**

- **DNS query anomalies** - Queries to unexpected DNS servers
- **High DNS volume** - >100 logged port-53 packets/minute by default (potential DNS tunneling)

### Forwarded Traffic Visibility

- **Short-lived connections** - HTTP requests that open and close between two polls, which polling can miss
- **Blocked attempts** - Connection attempts rejected by firewall (still logged; ordinary destinations up to `rate_limit_per_second`)
- **DNS queries** - Port 53 traffic that the host forwards (volume and destination servers); queries to the gateway are not seen; UDP port 53 is unlimited with `log_dns_queries = true` (the default), other port-53 traffic to ordinary destinations up to `rate_limit_per_second`
- **Other forwarded connection attempts** - Even those that fail immediately, up to `rate_limit_per_second`

## Installation & Setup

### 1. Install System Dependencies

```bash
# Automated setup (recommended)
./scripts/install-nft-deps.sh

# Manual setup
sudo apt-get install -y libsystemd-dev nftables
sudo usermod -a -G systemd-journal $USER

# Configure passwordless sudo for nft commands (validated with visudo, then
# installed atomically — an invalid sudoers file would disable sudo entirely)
./scripts/install-sudoers-dropin.sh '%incus-admin ALL=(ALL) NOPASSWD: /usr/sbin/nft' /etc/sudoers.d/coi-nft
```

**IMPORTANT:** Run `newgrp systemd-journal` for the group membership to take effect. It opens a new shell with the group active, so run it on its own and continue from that shell; log out and log back in instead where `newgrp` is not installed.

### 2. Verify Setup

`coi health` checks the nftables, systemd journal and libsystemd-dev prerequisites only once `[monitoring.nft] enabled = true` is set (see [Configuration](#configuration)); it skips them while it is off.

```bash
# Set [monitoring.nft] enabled = true (see Configuration below), then run health check
coi health

# Test journal access
journalctl -k -n 10

# Test nftables access
sudo -n nft list ruleset
```

### 3. Required Packages Summary

| Package | Purpose | Required For |
|---------|---------|--------------|
| `libsystemd-dev` | systemd development headers | Building Coi with NFT support |
| `nftables` | Kernel packet filtering | Runtime network monitoring |
| `systemd-journal` group | Read kernel logs without sudo | Runtime log access |
| Passwordless sudo (via `/etc/sudoers.d/coi-nft`) | Manage nft rules without prompts | Rule creation/deletion |

## Configuration

### Enable/Disable NFT Monitoring

```toml
# ~/.coi/config.toml

[monitoring]
enabled = true                    # Master switch for all monitoring
auto_pause_on_high = true        # Pause container on HIGH threats
auto_kill_on_critical = true     # Kill container on CRITICAL threats (pause a container the check sees as persistent)

[monitoring.nft]
enabled = true                   # Enable nftables network monitoring (disabled by default)
rate_limit_per_second = 100      # Log volume limit for normal traffic
dns_query_threshold = 100        # Alert if >N logged port-53 packets/minute
log_dns_queries = true           # Separate DNS logging (port 53)
lima_host = ""                   # Lima VM whose nft rules coi manages via limactl; empty for coi inside the VM
```

### Rate Limiting Strategy

NFT monitoring uses tiered rate limiting to prevent log explosion:

1. **Unlimited** - Logged without a rate limit:
   - Metadata endpoint and private-network destinations (any protocol)
   - Suspicious C2 ports TCP 1234, 4444, 5555, 6666-6697, 12345, 31337 (port 8080 is not matched, so only the rate-limited rule logs it, unless the destination is a private address or the metadata endpoint)
   - DNS queries (UDP port 53, and only with `log_dns_queries = true`)

2. **Rate Limited** - Limited to N packets/second:
   - Normal traffic (default: 100/second)

This keeps the traffic the unlimited rules match in full while capping the log volume of ordinary traffic: above the limit, ordinary packets are not logged.

## How It Works

### nftables LOG Rules

When a container starts, Coi inserts LOG rules at the top of the `ip filter FORWARD` chain (nftables has no per-rule priority — only chains carry one; `nft insert` places these ahead of any later verdict rules):

```bash
# Rule 1: Always log suspicious destinations (no rate limit)
nft insert rule ip filter FORWARD \
    ip saddr 10.47.62.50 \
    ip daddr { 169.254.169.254, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10 } \
    log prefix "NFT_SUSPICIOUS[10.47.62.50]: " level info counter

# Rule 2: Always log suspicious TCP ports (no rate limit)
nft insert rule ip filter FORWARD \
    ip saddr 10.47.62.50 tcp dport { 4444,5555,1234,31337,12345,6666-6697 } \
    log prefix "NFT_SUSPICIOUS[10.47.62.50]: " level info counter

# Rule 3: Log UDP DNS queries (no rate limit, only with log_dns_queries)
nft insert rule ip filter FORWARD \
    ip saddr 10.47.62.50 udp dport 53 \
    log prefix "NFT_DNS[10.47.62.50]: " level info counter

# Rule 4: Rate-limited logging for all other traffic
nft insert rule ip filter FORWARD \
    ip saddr 10.47.62.50 \
    limit rate 100/second \
    log prefix "NFT_COI[10.47.62.50]: " level info counter
```

**Key Points:**

- LOG rules sit at the top of the FORWARD chain, so they log before any firewall verdict rules further down
- No verdict - packets continue to firewall rules
- Scoped by container IP - only logs that container's traffic
- Distinct prefixes per traffic category (NFT_SUSPICIOUS, NFT_DNS, NFT_COI) allow filtering in journald

### Kernel Log Format

```text
Feb 9 12:34:56 kernel: NFT_COI[10.47.62.50]: IN=incusbr0 OUT=eth0 SRC=10.47.62.50 DST=8.8.8.8 PROTO=TCP SPT=54321 DPT=53 SYN
```

Parsed into:

```go
NetworkEvent{
    Timestamp:   2026-02-09 12:34:56,
    ContainerIP: "10.47.62.50",
    SrcIP:       "10.47.62.50",
    DstIP:       "8.8.8.8",
    SrcPort:     54321,
    DstPort:     53,
    Protocol:    "TCP",
    Flags:       "SYN",
}
```

### Threat Detection Pipeline

```text
1. Network packet → nftables LOG rule
2. Kernel log entry → journald
3. JournalReader streams log (via go-systemd)
4. LogReader parses NFT_* entries → NetworkEvent (one event per logged packet;
   a packet only the rate-limited rule matches is not logged above the limit,
   so it makes no event):
   - each LOG rule a logged packet matches writes its own line; the reader
     forwards only the first, so a packet logged by several rules is checked
     once and a flagged one writes one threat and audit record
   - exception: two rules share the NFT_SUSPICIOUS prefix, so that prefix
     appears twice for a TCP packet to a private or metadata address on a
     suspicious port; the reader makes two events from that packet, so it is
     checked twice and a flagged one writes two audit records (the second as
     deduplicated), unless the first event kills the container
5. NetworkDetector analyzes event (the first check that matches decides):
   - IsPrivateNetworkIP(dst) → HIGH (not in open or learn mode; WARNING
     when the firewall rejects the attempt, HIGH again for a burst of them)
   - dst == 169.254.169.254 → CRITICAL
   - isSuspiciousPort(dpt) → CRITICAL (unless you permitted that host and port explicitly)
   - inAllowlist(dst) → HIGH (if violated; WARNING when the firewall
     rejects the attempt, HIGH again for a burst of them)
   - analyzeDNSQuery() → WARNING (anomalies)
6. ThreatEvent → Responder → pause/kill + AuditLog
```

## Audit Logging

The daemon logs only the network events its detector flags as threats, to one file per UTC day:

```text
~/.coi/audit/<container-name>-nft.<YYYY-MM-DD>.jsonl
```

**Format:** JSON Lines (one JSON object per line)

For the `action` values an audit record can carry, see [Audit Log Field Reference](Audit-Log#audit-log-field-reference).

**Example Entry:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-02-09T12:34:56Z",
  "level": "critical",
  "category": "network",
  "title": "Metadata endpoint access",
  "description": "Attempted connection to cloud metadata endpoint",
  "evidence": {
    "network": {
      "connection": {
        "protocol": "TCP",
        "local_addr": "10.47.62.50:54321",
        "remote_addr": "169.254.169.254:80",
        "state": "",
        "suspicious": false
      },
      "reason": "TCP connection to 169.254.169.254:80",
      "remote_host": "169.254.169.254"
    }
  },
  "action": "killed"
}
```

### Viewing Audit Logs

```bash
# View all network security events (day files, oldest first)
cat ~/.coi/audit/coi-abc-1-nft.*.jsonl | jq

# Filter by severity
jq 'select(.level == "critical")' ~/.coi/audit/coi-abc-1-nft.*.jsonl

# Count events by category
jq -r '.title' ~/.coi/audit/coi-abc-1-nft.*.jsonl | sort | uniq -c
```

## Comparison: Polling vs nftables

| Feature | Polling (TCP and UDP connection tables) | nftables + journald |
|---------|-------------------------|---------------------|
| **Short-lived connections** | ❌ Can miss connections that close between polls | ✅ Catches them* |
| **Blocked attempts** | ❌ Open sockets only | ✅ Logged before drop* |
| **DNS queries** | ❌ Sockets in the tables at a poll, not queries | ✅ Port 53 traffic* |
| **Real-time** | ❌ Poll-interval delay | ✅ Immediate (ms) |
| **Performance** | ❌ CPU overhead (polling) | ✅ Event-driven |
| **Security** | ⚠️ /proc can be tampered | ✅ Kernel-level |
| **Completeness** | ⚠️ Active connections only | ✅ Forwarded attempts, not just active ones* |
| **Setup complexity** | ✅ No dependencies | ⚠️ Requires system setup |
| **Log volume** | ✅ Low (snapshots) | ⚠️ Higher (events)* |

*Rate limiting keeps log volume manageable (default: 100 packets/second for normal traffic): above it, ordinary packets are not logged, so a burst can be missed. See [Rate Limiting Strategy](#rate-limiting-strategy).

## macOS / Lima Support

NFT monitoring is Linux-only: a macOS build of Coi cannot run it (the daemon reports "nftables monitoring is only supported on Linux"). Coi running inside the Lima VM is a Linux build and needs no `lima_host`. `lima_host` only makes rule management wrap `nft` calls:

```go
if cfg.LimaHost != "" {
    cmd = exec.Command("limactl", "shell", cfg.LimaHost, "sudo", "-n", "nft", ...)
} else {
    cmd = exec.Command("sudo", "-n", "nft", ...)
}
```

## Troubleshooting

### NFT Monitoring Not Starting

**Check health:**

```bash
coi health --format=json | jq '.checks | {nftables, systemd_journal, libsystemd}'
```

While `[monitoring.nft] enabled` is off, these three checks do not run, so `jq` prints `null` for them.

**Common Issues:**

1. **nftables not installed**
   ```bash
   sudo apt-get install -y nftables
   ```

2. **No journal access**
   ```bash
   sudo usermod -a -G systemd-journal $USER
   # Activate the group: run newgrp systemd-journal, or log out and log back in
   ```

3. **Sudo password required**
   ```bash
   # Check sudoers file
   sudo cat /etc/sudoers.d/coi-nft
   # Should allow NOPASSWD for nft commands
   ```

4. **libsystemd-dev missing**
   ```bash
   sudo apt-get install -y libsystemd-dev
   # Rebuild Coi: go build ./...
   ```

### Rules Not Cleaning Up

Monitoring rules are removed when the session's container stops or is deleted.

If rules persist after a session ends, remove orphaned rules with:

```bash
coi clean --orphans --dry-run   # show what would be removed
coi clean --orphans
```

Only when `coi clean --orphans` finds stopped containers that are neither persistent nor delete-protected does it first ask to delete them. Answering `N` ends the command before the cleanup, so the orphaned rules stay (see [Container Operations → Clean Up](Container-Operations#clean-up)).

Or inspect and remove them by hand:

```bash
# List rules for specific container IP
sudo nft list ruleset | grep "NFT_.*\[10.47.62.50\]"

# Manual cleanup (replace IP)
sudo nft -a list ruleset | grep "NFT_.*\[10.47.62.50\]" | \
    grep -oP 'handle \K\d+' | xargs -I {} sudo nft delete rule ip filter FORWARD handle {}
```

### High Log Volume

If seeing too many log entries:

1. **Reduce rate limit:**
   ```toml
   [monitoring.nft]
   rate_limit_per_second = 50  # Lower from default 100
   ```

2. **Disable DNS logging:**
   ```toml
   [monitoring.nft]
   log_dns_queries = false  # Only suspicious traffic + general
   ```

3. **Check for chatty applications:**
   ```bash
   # View top destination IPs
   sudo journalctl -k | grep "NFT_COI" | grep -oP 'DST=\K[0-9.]+' | sort | uniq -c | sort -rn | head
   ```

## Performance Impact

**CPU Overhead:** <2% (journald streaming is efficient)

**Memory:** ~20MB for daemon process

**Disk I/O:**

- Default: ~100 packets/second logged
- Suspicious traffic: Unlimited (no rate limit)
- Log rotation handled by systemd

**Latency:** <100ms from network event to threat alert

## Testing

Comprehensive Python integration tests available:

```bash
# Run all NFT monitoring tests
pytest tests/integration/test_nft_monitoring.py -v

# Run specific test class
pytest tests/integration/test_nft_monitoring.py::TestNetworkThreatDetection -v

# Run with detailed output
pytest tests/integration/test_nft_monitoring.py -vvs
```

**Test Coverage:**

- Rule creation and deletion
- Threat detection (metadata, private networks, suspicious ports, DNS)
- Audit logging (format, content)
- Daemon lifecycle
- Health checks
- Edge cases (high volume, multiple containers)

## Security Considerations

### Why Kernel-Level Monitoring?

1. **Tamper-proof** - Cannot be disabled from inside container
2. **Forwarded-traffic coverage** - Catches forwarded connection attempts, even blocked ones; ordinary traffic up to `rate_limit_per_second`
3. **Fast connections** - No polling gap - <100ms connections are captured (ordinary ones within the same limit)
4. **Defense in depth** - Works even if container process monitoring is compromised

### Threat Model

**Protects Against:**

- ✅ Exfiltration via short HTTP requests
- ✅ DNS tunneling (query volume detection)
- ✅ C2 connections on non-standard ports
- ✅ Metadata endpoint access (cloud credentials)
- ✅ Lateral movement to private networks (not in `open` or `learn` mode)

**Does Not Protect Against:**

- ❌ Encrypted payload inspection (no DPI)
- ❌ Domain name visibility (only IP addresses and ports)
- ❌ Application-layer attacks (use WAF/IDS)

### Privacy

NFT monitoring only logs:

- Source/destination IP addresses and ports
- Protocol (TCP/UDP/ICMP)
- Flags (SYN, ACK, etc.)

**Not logged:**

- Packet payloads
- Domain names (only resolved IPs)
- HTTP headers or paths
- TLS/SSL encrypted content

## Future Enhancements

Potential future improvements:

1. **DNS payload inspection** - Integrate with systemd-resolved for domain visibility
2. **Connection tracking** - Track full connection lifecycle (SYN → FIN)
3. **Traffic statistics** - Bandwidth usage per destination
4. **Custom rules** - User-defined nftables rules for specific threats
5. **Integration with fail2ban** - Automatic IP blocking for repeated violations

## References

- [nftables Wiki](https://wiki.nftables.org/)
- [systemd Journal Documentation](https://www.freedesktop.org/software/systemd/man/systemd.journal-fields.html)
- [go-systemd Library](https://github.com/coreos/go-systemd)
- [Security Monitoring](Security-Monitoring)
