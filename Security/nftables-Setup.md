# nftables Setup

Network isolation (restricted, allowlist and none modes), learn mode (see [Learn Mode](Network-Isolation#learn-mode)), and open mode's cloud metadata block require nftables. If you see the error "nft is not available or passwordless sudo is not configured", you have two options.

> This page covers the egress-isolation firewall (the FORWARD-chain rules that enforce network modes). The separate ruleset used by the security monitor is documented in [nftables Monitoring Internals](nftables-Monitoring-Internals).

## Option 1: Use Open Network Mode (Quick Fix)

```toml
# ~/.coi/config.toml
[network]
mode = "open"
block_metadata_endpoint = false
```

This disables all egress filtering but allows you to work immediately. Open mode blocks the cloud metadata endpoint with nftables, so without nftables it needs `[network] block_metadata_endpoint = false` (see [Open Mode](Network-Isolation#open-mode)). If you also want Coi to never invoke `sudo` for network operations, add `[network] use_sudo = false` (see [Running without sudo](Network-Isolation#running-without-sudo-use_sudo--false)).

## Option 2: Install and Configure nftables (Recommended)

nftables provides the FORWARD chain filtering needed for network isolation. Re-running `install.sh` sets this up — in a terminal it asks first, and in non-interactive mode the sudo rule needs `COI_ASSUME_YES=1` (see [Unattended Install](Linux-Setup-Guide#unattended-install)) — or do it manually:

```bash
# 1. Install nftables (Ubuntu/Debian)
sudo apt install nftables

# 2. Allow Coi to manage firewall rules (passwordless sudo for nft)
coi health --fix
```

`coi health --fix` writes `/etc/sudoers.d/coi-nft` safely: the rule names you by numeric UID and is checked with `visudo` before it is installed (see [System Health Check](System-Health-Check#fixing-problems---fix)). To do the same by hand:

```bash
rule="#$(id -u) ALL=(ALL) NOPASSWD: $(command -v nft || echo /usr/sbin/nft)"
tmp=$(mktemp) && echo "$rule" > "$tmp" \
  && sudo visudo -cf "$tmp" && sudo install -m 0440 "$tmp" /etc/sudoers.d/coi-nft
rm -f "$tmp"
```

Always validate with `visudo` first: a syntax error in `/etc/sudoers.d` disables `sudo` for the whole system, including the command you would need to fix it.

## Key Points

- nftables plus passwordless sudo for `nft` must be available for network isolation to work
- Coi adds nftables rules to its own `ip coi` table (a forward-hook chain, plus an input chain for traffic to the host itself, which holds the allowlist DNS block) to filter container traffic
- In restricted, allowlist and none modes, Coi also adds one ingress chain per container to its own `netdev coi` table, bound to the container's host-side veth (`coi6-<name>`): it drops all IPv6 from the container, to every destination, the host included, also when root in the container re-enables IPv6 (see [Restricted Mode](Network-Isolation#restricted-mode-default)). If Coi cannot add this chain, container setup fails
- The `ip coi` filter rules are scoped by container IP address. The IPv6 drop chain is bound to the host-side veth instead
- In restricted, allowlist and none modes, Coi also adds two per-container chains to its own `bridge coi` table. The bridge isolation chain (`coi-iso-<name>`, a forward-hook chain) drops every frame the bridge switches from or to the container's host-side veth. The hairpin chain (`coi-hp-<name>`, an output-hook chain) drops a packet carrying the container's own IPv4 address that the host routes back onto the container's bridge. If Coi cannot add either chain, container setup fails. Open and learn modes add the hairpin chain too when `nft` and passwordless sudo for it are available, and only warn if it cannot be added. They add none with `[network] use_sudo = false`, and none for `coi run` in open mode with `[network] block_metadata_endpoint = false`. What these drops mean for reaching another container is in [Container Access to Other Containers](Network-Isolation#container-access-to-other-containers)
- The boot block is a temporary ingress chain in the `netdev coi` table, on the same veth (`coi-boot-<name>`). It lets through only DHCP broadcasts and drops all other IPv4 and IPv6 from the container. In restricted, allowlist and none modes, Coi adds it right after the container starts and keeps it until the mode's rules are in place. If Coi cannot add it, the command fails with `boot network block failed in <mode> mode` and the container is deleted or stopped: `coi shell` deletes a container this launch created (a delete-protected one is stopped and kept) and stops and keeps one it restarted (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)); `coi run` deletes a non-persistent one and stops a persistent one; `coi container start` and `coi container launch` stop a coi container (Incus deletes an ephemeral one on stop; a container outside coi's naming scheme is left alone). With `[network] use_sudo = false`, Coi adds no boot block, and restricted, allowlist and none mode then fail when Coi applies their rules. In open and learn modes, only `coi shell` adds the boot block, and only when it can. With `use_sudo = false`, it adds none. When adding it fails, Coi prints `Warning: boot block not applied (open mode): <reason>` and goes on without it, but with `[network] block_metadata_endpoint = true` (the default) the session still fails when `nft` or passwordless sudo for it is missing, and the container is deleted or stopped as described in [Open Mode](Network-Isolation#open-mode). `coi run`, `coi container launch` and `coi container start` add no boot block in open or learn mode
- Rules are removed when containers are stopped/deleted

## How It Works

- Coi gets the container's IP address from Incus
- The `ip coi` filter rules are applied per container IP and evaluated in order (first match wins)
- Restricted mode: Allow gateway (forward chain), allow port 53 to the `[network] dns_servers` and block it to all else (only if `dns_servers` is set), block RFC1918 and 100.64.0.0/10 (with `allow_local_network_access`: allow them instead, on `allowed_ports` if set; with `block_private_networks = false`: no block), block 169.254.0.0/16 unless `block_metadata_endpoint = false`, allow all else (with `allowed_ports`: only those ports and ping, block the rest). A project config cannot set `allow_local_network_access = true`, `block_private_networks = false` or `block_metadata_endpoint = false` (see [Restricted Mode](Network-Isolation#restricted-mode-default))
- Allowlist mode: Block all DNS, allow gateway DHCP only, block RFC1918, 100.64.0.0/10 and 169.254.0.0/16 (except the ports of private `[[network.hosts]]` entries; with `[network] allow_local_network_access`: allow RFC1918 and 100.64.0.0/10 instead, on `allowed_ports` if set, and block 169.254.0.0/16 unless `block_metadata_endpoint = false`), allow the allowlisted IPs on their ports, block all else
- None mode: as allowlist mode with an empty allowlist: block all DNS, allow gateway DHCP only, block RFC1918, 100.64.0.0/10 and 169.254.0.0/16, block all else
- Open mode: block 169.254.0.0/16 unless `[network] block_metadata_endpoint = false`, allow all else
- Learn mode: as open mode, and record the address, protocol and port of each new IPv4 TCP or UDP connection, up to 65535 distinct combinations per session (see [Learn Mode](Network-Isolation#learn-mode))
- Traffic to the host itself (restricted and allowlist mode, unless `allow_host_access` is set): allow replies, DHCP, ping and (restricted mode only) DNS to the gateway, allow the ports of `[[network.hosts]]` and `allowed_domains` entries that name a host address, block all else. In none mode `allow_host_access` is ignored and the entries are dropped, so only replies, DHCP and ping to the gateway are allowed; see [Container Access to Host Services](Network-Isolation#container-access-to-host-services)
- In open or learn mode with `[network] block_metadata_endpoint = false` and `use_sudo` not set to `false`, if `nft` is unavailable, `iptables` is available and the host's FORWARD policy is DROP, Coi falls back to iptables rules for the network the container's `eth0` is attached to, so container traffic can still be forwarded (restricted/allowlist/none always require nft)

## Bridge Forwarding Rules at Launch

Coi checks that the host's FORWARD chain lets the traffic of the container's network through, so the container can get an IP over DHCP. It checks two networks:

- **The bridge of the default Incus profile**, which a new container gets: before `coi build` starts its build container, and when `coi shell` or `coi run` starts, also when it then reuses an existing container.
- **The network the container's `eth0` is attached to**, once the container exists, in restricted, allowlist or none mode (`coi shell` and `coi run` when they set up its network, `coi container launch`, `coi container start`), so a reused container on another network is covered too. This is the `network` of the `eth0` device, or, for a `bridged` NIC without one, its `parent`. An `eth0` with no `network` whose `nictype` is not `bridged` (for example macvlan, ipvlan, routed or physical) has no such network: Coi adds no rules for it and prints a `could not ensure bridge forwarding rules` warning.

Coi checks each network once per command. What it does depends on what sudo allows:

- **sudo allows `iptables`:** Coi reads the chain with `iptables -S FORWARD` and adds its two `coi-bridge-forward` ACCEPT rules (traffic in from and out to that network) when they are missing. It adds them even when the chain accepts the traffic now, so a DROP policy set later (for example by Docker or ufw) does not cut containers off. It then prints a line that starts with `Added iptables FORWARD rules for <bridge>`.
- **sudo refuses `iptables`** (for example, only the `coi-nft` rule is in place), and iptables is the nf_tables variant or not installed: Coi reads the chain with `nft list chain ip filter FORWARD` and adds no rules. If the chain accepts that network's traffic, or there is no such chain, Coi changes nothing and prints nothing. If the chain drops the traffic, Coi prints one warning.
- **sudo refuses `iptables` and iptables is the legacy variant**, or Coi cannot read the chain: Coi prints one warning that it could not inspect the FORWARD chain, and adds no rules.
- **`[network] use_sudo = false`:** Coi runs no sudo for this check and changes nothing.

For the warnings and what to do about them, see [Troubleshooting](Troubleshooting#warning-could-not-ensure-bridge-forwarding-rules).

## Automatic Cleanup

Coi automatically manages firewall resources to prevent accumulation of stale configurations:

- **Cleanup on all termination paths**: Firewall rules are cleaned up during normal exit, `coi shutdown`, `coi kill`, and when the security responder auto-kills a container
- **Orphaned resource detection**: `coi clean --orphans` scans for and removes:
  - Orphaned veth interfaces (host veths Coi recorded for its containers in `~/.coi/veths`, with no master bridge, and not the host side of an Incus instance's NIC in any project; see [Running Coi Next to Other Incus Containers](Container-Operations#running-coi-next-to-other-incus-containers))
  - Orphaned nft rules (for non-existent container IPs)
  - Orphaned drop chains (the IPv6, boot-block, bridge isolation and hairpin chains, plus any IPv6 drop rules left in the forward chain of the `ip6 coi` table)
  - Orphaned nftables monitoring rules
  - Orphaned iptables bridge rules (coi-bridge-forward rules with no Coi containers running)

This prevents nftables from accumulating stale rules over time, which could otherwise cause configuration bloat and potential conflicts.

**Manual cleanup:**
```bash
# Clean up all orphaned resources (veths and stale nft/iptables rules)
coi clean --orphans

# Dry run to see what would be cleaned
coi clean --orphans --dry-run
```

Only when `coi clean --orphans` finds stopped containers that are neither persistent nor delete-protected does it first ask to delete them. Answering `N` ends the command before the cleanup, so the orphaned rules stay (see [Container Operations → Clean Up](Container-Operations#clean-up)).

## See Also

- [Network Isolation](Network-Isolation) - the network modes these rules enforce
- [nftables Monitoring Internals](nftables-Monitoring-Internals) - the separate monitoring ruleset and chains
- [System Health Check](System-Health-Check) - verifies `nft` and the sudoers rule are configured
- [Troubleshooting](Troubleshooting) - firewall rule accumulation, the bridge forwarding warning and related issues
