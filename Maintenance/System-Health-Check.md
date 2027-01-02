# System Health Check

Use `coi health` to diagnose setup issues and verify your environment is correctly configured.

## Usage

```bash
# Basic health check
coi health

# JSON output for scripting/automation
coi health --format json
coi health --json                # shorthand for --format json

# Verbose output with additional checks
coi health --verbose
```

## Fixing Problems (`--fix`)

`coi health --fix` applies safe fixes for failing checks, then re-runs each check to confirm the fix worked:

| Check | Fix |
|-------|-----|
| Permissions | Adds you to the `incus-admin` group, which is root-equivalent on the host (log out and back in for it to take effect; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group)) |
| IP forwarding | Enables IPv4 forwarding (`net.ipv4.ip_forward=1`) |
| nft | Configures passwordless sudo for `nft`, needed for restricted/allowlist/none network isolation, learn mode, and open mode's `[network] block_metadata_endpoint` |
| iptables sudo | **Shown, not applied** — prints the command for you to run (see below) |

```bash
coi health --fix --dry-run   # show what would be done, change nothing
coi health --fix             # apply the fixes (asks for your sudo password)
```

- Commands are printed ready to copy and paste.
- The IP forwarding fix runs `sudo sysctl -w net.ipv4.ip_forward=1`, which sets the value in the running kernel only: a reboot can undo it unless something else sets it. To keep it, write `net.ipv4.ip_forward=1` to a file ending in `.conf` under `/etc/sysctl.d/` — on hosts with systemd, `systemd-sysctl.service` reads these files at boot, and the value holds unless another sysctl file with a name that sorts later sets a different value.
- The sudoers rules name you by numeric UID and are checked with `visudo` before being installed, so an invalid rule is never written — a broken file in `/etc/sudoers.d` would otherwise disable `sudo` entirely.
- Passwordless sudo for `iptables` grants root-equivalent access, so `--fix` only prints the command for you to run deliberately. It is offered only when sudo is what's failing — not when iptables itself is broken.
- The sudo checks ignore a recently typed sudo password, so a missing rule isn't hidden for the ~15 minutes sudo remembers it.
- `--fix` can't be combined with `--json`.

## Example Output

```text
Coi Health Check
==========================

SYSTEM:
  [OK]   Operating system  : Ubuntu 24.04.5 LTS (amd64)
  [OK]   Kernel version    : Kernel 6.8.0-142-generic (>= 5.15)
  [OK]   Kernel build age  : Kernel built 46 days ago
  [OK]   Kernel mitigations: CPU mitigations enabled (no disable flags on the kernel command line)
  [OK]   Distro support    : ubuntu 24.04 supported until 2029-05-31
  [OK]   Timezone          : Host timezone: Etc/UTC

CRITICAL:
  [OK]   Incus             : Running (version 7.6)
  [OK]   Permissions       : User in incus-admin group
  [OK]   Default image     : coi-default (fingerprint: 3c946d37f573)
  [OK]   Image age         : 2 days old
  [OK]   Privileged check  : Default profile uses unprivileged containers
  [OK]   Security posture  : Full isolation — unprivileged containers with seccomp and AppArmor
  [OK]   Immutable cap     : Host-side immutable protection available (CAP_LINUX_IMMUTABLE present)
  [OK]   Secret masking    : Secret masking working (masked secret_paths read empty inside the container)
  [OK]   Host cred isolation: Host credentials isolated (host home not reachable inside the container)

NETWORKING:
  [OK]   Network bridge    : incusbr0 (10.128.178.1/24)
  [OK]   IP forwarding     : Enabled
  [OK]   nft firewall      : nft available, Incus bridge NAT enabled (restricted mode available)
  [OK]   Bridge forward    : Bridge incusbr0 forwarding OK
  [OK]   iptables sudo     : Passwordless sudo configured for iptables
  [OK]   Docker FORWARD    : Docker running, FORWARD policy is not DROP
  [OK]   UFW conflict      : ufw is not active
  [OK]   Container connect : DNS and HTTP working (status 200)
  [OK]   Network restriction: Restricted mode working (external OK; private networks + metadata endpoint blocked)
  [OK]   Firewalld Veth Bloat: no firewalld nft table on this host

MONITORING:
  [OK]   Monitoring config : Monitoring is properly configured
  [OK]   Audit log dir     : Audit log directory is ready
  [OK]   cgroup v2         : Cgroup v2 is available with controllers

STORAGE:
  [OK]   Coi directory     : ~/.coi (writable)
  [OK]   Sessions dir      : ~/.coi/sessions-claude (writable)
  [OK]   Disk space        : 455.0 GB available
  [OK]   Incus storage pools: default (zfs): 26.1 GiB free of 50.0 GiB (48% used)

CONFIGURATION:
  [OK]   Config loaded     : /home/user/.coi/config.toml
  [OK]   Network mode      : restricted
  [OK]   Tool              : claude
  [OK]   Git branch guard  : Protecting main, master (no direct commits/pushes)

STATUS:
  [OK]   Containers        : 1 running
  [OK]   Saved sessions    : 12 session(s)
  [OK]   Orphaned resources: No orphaned resources

STATUS: HEALTHY
All 39 checks passed
```

Versions, addresses, sizes and counts depend on your host.

**Note:** The MONITORING section always shows the monitoring config, audit log directory and cgroup v2 checks. Three more rows (nftables, systemd journal, libsystemd-dev) appear only when `monitoring.nft.enabled = true` in your config. The `--verbose` flag adds an OPTIONAL section: DNS resolution and process monitoring capability.

## Exit Codes

- `0` = healthy (all checks pass)
- `1` = degraded (warnings but functional), or `coi health` stopped before any check ran (for example `coi health --profile <unknown name>`); in the latter case stdout is empty and the error is on stderr
- `2` = unhealthy (critical failures)
- `5` = the configuration and the `--profile` are each valid but invalid when merged

These are `coi health`'s own codes. Other commands use the codes in [Container Operations - Exit Codes](Container-Operations#exit-codes). `coi health` with a positional argument (for example `coi health x`), an unknown flag, or an invalid `--format` value also exits `2`, as a usage error, before any check runs.

## What Is Checked

| Category | Checks |
|----------|--------|
| **System** | OS info and Colima/Lima detection, kernel version (warns if < 5.15), kernel build age (warns when built >6 months ago — distribution lag means unpatched kernel bugs), kernel mitigations (warns when CPU side-channel mitigations are disabled on the kernel command line, e.g. `mitigations=off`), distro support (warns past or within 6 months of the distribution's standard-support EOL), timezone |
| **Critical** | Incus availability and version (>= 6.0 required, 7.6+ recommended as an advisory note that older Incus lacks security fixes), group permissions, default image, image age, privileged profile detection (`security.privileged=true`), security posture (seccomp + AppArmor verification), immutable capability |
| **Networking** | Network bridge, IP forwarding, nft (mode-aware, with masquerade check), bridge forward rules (warns if FORWARD policy is DROP without bridge ACCEPT rules), iptables sudo, ufw conflict (warns if ufw's FORWARD DROP could block container traffic), Docker FORWARD policy (warns if Docker sets FORWARD to DROP), firewalld veth bloat (warns when dead veth registrations accumulate in firewalld zones — the ruleset grows quadratically; see [Troubleshooting](Troubleshooting#firewall-ruleset-grows-huge-firewalld--networkmanager)) |
| **Storage** | Coi directory, sessions directory, disk space (warns if <5GB; on macOS, run through the `coi` command that [`install-macos.sh`](https://github.com/coipond/coi/blob/master/install-macos.sh) installs on the Mac, the check shows the Mac's free space when that command passes it into the VM (only when `limactl` supports `--preserve-env`) and it is less than the VM's, and then warns below 5GB of it), Incus storage pools (per-pool stats and **driver**; warns if <5GB free or >80% used, fails if <2GB free or >90% used; on macOS that `coi` command passes the Mac's free space into the VM when `limactl` supports `--preserve-env`, and a pool then warns at host free <5GB and fails at <2GB — the VM's disk is sparse, so the Mac's free space is the real limit; **warns on `dir`-driver pools** — every launch re-unpacks the whole image, ~5-6s per unpacked GB — **and on LVM pools without a thin pool**, which do a full logical-volume copy instead of a thin-provisioned clone; for the fix see [Troubleshooting](Troubleshooting#profiling-slow-startup)) |
| **Configuration** | Config files, network mode, tool, git protected-branch guard |
| **Status** | Running containers, saved sessions, orphaned resources (veth interfaces that Coi recorded for its containers — see [Running Coi Next to Other Incus Containers](Container-Operations#running-coi-next-to-other-incus-containers) — and, when `nft` is usable, nft rules/chains; the check does not look for orphaned iptables bridge rules; `coi clean --orphans` and `coi clean --all` find them) |
| **Monitoring** | nftables availability, systemd journal access, libsystemd-dev (these three when NFT monitoring enabled), monitoring config, audit log directory, cgroup availability |
| **Container Networking** | Container connectivity (DNS + HTTP to external host; see [Container Connectivity Details](#container-connectivity-details)), network restriction verification (confirms restricted mode blocks private networks), secret masking proof, host-credential isolation proof |
| **Optional** | DNS resolution, process monitoring capability (with `--verbose`) |

### Security Posture Details

The Security posture check inspects the default Incus profile to verify container isolation:

| Status | Meaning |
|--------|---------|
| **OK** (full isolation) | Unprivileged + seccomp enabled + AppArmor available |
| **OK** (seccomp-only) | Unprivileged + seccomp enabled + AppArmor not available (macOS/Lima) |
| **Warning** | `raw.seccomp` or `raw.apparmor` overridden on default profile - custom settings should be verified |
| **Failed** | `security.privileged=true` - all isolation disabled (seccomp and AppArmor inactive) |

JSON output (`--format json`) includes detailed fields: `seccomp`, `apparmor`, `privileged`, `raw_seccomp_override`, `raw_apparmor_override`.

### Version Checks

Coi checks critical dependencies against required minimum and recommended versions:

- **Incus >= 6.0** - Required for UID mapping support. `coi health` warns; `coi shell`/`coi run`/`coi build` fail with an actionable error and a link to install from the Zabbly repository.
- **Incus >= 7.6** - Recommended, because older Incus lacks security fixes. `coi health` adds a note to the Incus check, which stays OK; `coi shell`/`coi run`/`coi build` print a warning on stderr but do not block.
- **nftables >= 0.9.0** - Required for network monitoring features. `coi health` warns if below minimum.
- **Kernel >= 5.15** - Recommended for security features. `coi health` and CLI commands warn on stderr but do not block.

### Container Connectivity Details

The `Container connect` check (`container_connectivity`) opens its probe container's network path with open-mode forward rules. It adds no metadata-endpoint block, so `[network] block_metadata_endpoint` does not affect this check. A problem with that setup is reported in the check's own line:

- **No forward rule could be added** — the check reports a warning, not a failure, and runs no DNS or HTTP tests: `Failed to apply firewall rules: <problem>`. This is the case when `nft` is usable but the container's IP address could not be read (for example no DHCP lease), the nft forward rules could not be added, or, on the iptables fallback (`nft` unavailable, `iptables` available, sudo allowed, FORWARD policy DROP), the bridge name could not be read or the iptables bridge rules could not be added.
- **The path stayed open** — the check runs its DNS and HTTP tests and appends the problem to their result after `; `. The problem comes from the hairpin block (`<err>; a route via the gateway can reach sibling containers`), the base rules (`failed to ensure base rules: <err>`), or the cleanup of stale state for the container's IP (`failed to purge stale nft rules for <ip>: <err>`, `failed to purge stale input rules for <ip>: <err>`, `failed to purge stale nft sets for <ip>: <err>`). So an OK line can read `DNS and HTTP working (status 200); failed to ensure base rules: <err>`.

`<problem>` is the warning coi logged for the failed step, with its leading `Warning: ` removed and newlines replaced by spaces; when more than one step warned, they are joined with `; `. `<err>` is the error text the failed step returned.

The `Network restriction` check (`network_restriction`) is separate: there, `Failed to apply firewall rules: <err>` is a failure.

## JSON Output

```bash
coi health --format json
```

Returns structured JSON with all check results, suitable for scripting and CI integration:

```json
{
  "status": "healthy",
  "timestamp": "2026-03-29T12:00:00Z",
  "checks": {
    "security_posture": {
      "name": "security_posture",
      "status": "ok",
      "message": "Full isolation — unprivileged containers with seccomp and AppArmor",
      "details": {
        "seccomp": "enabled (default)",
        "apparmor": "enabled (default)",
        "privileged": false,
        "raw_seccomp_override": false,
        "raw_apparmor_override": false
      }
    }
  },
  "summary": {
    "total": 39,
    "passed": 39,
    "warnings": 0,
    "failed": 0
  }
}
```

## Notes

**Colima/Lima detection:** When running inside a Colima or Lima VM, the health check automatically detects this and shows `[colima]` (a VM whose hostname starts with `colima`) or `[lima]` in the OS info. If `nft` is not available or passwordless sudo is not configured, the nft check provides Colima-specific guidance (set `[network] mode = "open"` and `block_metadata_endpoint = false`). AppArmor is not available in Lima VMs, so the security posture check reports seccomp-only isolation.

**Privileged profile detection:** If `security.privileged=true` is set on the default Incus profile, both the `privileged_profile` and `security_posture` checks fail. Fix with: `incus profile unset default security.privileged`

**Config does not load:** when the configuration fails to load — including an invalid profile file, because `coi health` reads every profile — `coi health` without `--profile` runs its checks on the default config and does not print the load error; `coi health --profile <name>` exits `1` with `profile '<name>' not found` for any `<name>`, even one that exists and is valid (see [Container Operations - Exit Codes](Container-Operations#exit-codes)). On the run without `--profile`, the `Config loaded` row stays OK: the check only tests which config files exist, so it does not prove that any of them loaded. The row names the highest-priority config file that exists, or reads `Defaults only (no config files)` when none exists.

**Host UID inside a `/etc/subuid` range:** if a `root:` line in `/etc/subuid` with a count above 1 holds your UID (e.g. a Google Cloud OS Login UID inside `root:1000000:1000000000`), Incus can't map the UID into the container. `coi shell` stops with an explanation instead of giving you an unwritable workspace, and `coi health` skips the secret-masking and credential-isolation probes with a warning naming the cause. Fix it by giving Incus a dedicated mapping for your UID, then restarting Incus:

```bash
echo "root:$(id -u):1" | sudo tee -a /etc/subuid /etc/subgid
sudo systemctl restart incus
```

Until the line is in **both** files and Incus has been restarted, `coi health` keeps the warning and says which step is still missing. After that, the credential-isolation probe runs. A UID of 65536 or above still gets the secret-masking warning described below.

**Host UIDs of 65536 or above (e.g. FreeIPA, LDAP or AD accounts):** a UID of 65536 or above needs no fix of its own. If a `root:` line in `/etc/subuid` with a count above 1 also holds the UID, apply the fix above first. `coi health` cannot run its secret-masking check for such a UID, so it reports that check as a warning that names the UID and says it is not a masking failure. Sessions are not affected: they map the UID with `raw.idmap` and mask secrets as usual. `coi build` also works for such a UID. `coi health` takes 65536 (Incus' default `security.idmap.size`) as the limit, also on a host that sets another size.


## Updating Coi

Updating `coi` (and its GTFOBins + Sigma detection databases) has moved to its own page: **[Updating Coi](Updating-Coi)**.

```bash
coi update          # update the binary AND the detection databases
coi update core --check  # check for a newer release without installing
```

After updating, re-run `coi health` (this page) to confirm the environment is still correctly configured, and `coi build --force` if the release notes mention image changes.

## See Also

- [Updating Coi](Updating-Coi) - Updating the binary and detection databases
- [Troubleshooting](Troubleshooting) - Detailed diagnosis steps for specific issues
- [Image Management](Image-Management) - Rebuilding images to fix environment issues
- [Security Monitoring](Security-Monitoring) - Verifying monitoring is active and healthy
