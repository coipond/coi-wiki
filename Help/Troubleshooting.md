# Troubleshooting

## Agent Freezes Completely Mid-Task

**Symptom:** The agent stops producing output entirely - no error, no progress, just silence for minutes at a time. Often happens partway through `npm install`, a `cargo build`, running tests, or any operation that writes a lot of temporary data.

**Cause:** `/tmp` inside the container is full. `/tmp` is disk-backed by default (`tmpfs_size = ""`), so this freeze only applies when you have set `[limits.disk] tmpfs_size` in your config - in that case `/tmp` is a tmpfs, a RAM-backed filesystem with a hard size cap. When it fills up the kernel returns `ENOSPC` to every process that tries to write. Most build tools (npm, cargo, pytest, TypeScript compilers, Docker) are not written to handle this gracefully - they freeze waiting for a write that never succeeds.

Common sources of large `/tmp` usage:

- `npm` / `yarn` / `pnpm` - package tarballs and unpack staging
- `cargo` - incremental compilation artefacts and linker inputs
- Test runners - coverage reports, snapshots, JUnit XML output
- `tsc` / Babel - intermediate `.js` files and source maps
- Docker builds - layer staging and build context tarballs
- `sort`, `grep`, `awk` on large datasets - write temp files to `/tmp` by default

**Why the `/tmp` cleanup does not prevent it:** By default `tmp_max_age` removes only files not used for 7 days, so it does not remove the files a running build writes. `tmp_max_size` checks `/tmp` only every 15 minutes and keeps files used in the last hour, and with a tmpfs smaller than `tmp_max_size` the tmpfs fills up first. There is no back-pressure mechanism - the kernel does not evict files when space runs low the way it pages out memory. See [Resource and Time Limits - `/tmp` Cleanup](Resource-and-Time-Limits#tmp-cleanup-tmp_max_age-tmp_max_size).

**Diagnosis:** From your host while the agent is running:

```bash
# Check how full /tmp is
incus exec <container-name> -- df -h /tmp

# Find the largest files/directories (sh -c: the host shell must not expand /tmp/*)
incus exec <container-name> -- sh -c 'du -sh /tmp/* 2>/dev/null' | sort -rh | head -20
```

**Immediate fix (without restarting):** Clear known large cache directories:

```bash
incus exec <container-name> -- find /tmp -maxdepth 1 -name 'npm-*' -exec rm -rf {} +
incus exec <container-name> -- find /tmp -maxdepth 1 -size +100M -delete
```

**Permanent fix:** Increase the `/tmp` size cap in your config (takes effect on next session start):

```toml
# ~/.coi/config.toml  or  .coi/config.toml in your project
[limits.disk]
tmpfs_size = "8GiB"   # default is "" (disk-backed, no size cap)
```

**Alternative:** Move `TMPDIR` onto disk instead of the RAM-backed tmpfs, avoiding the size limit entirely at the cost of slightly slower temp IO:

```bash
# Add to your project's .claude.json or run at the start of the session
export TMPDIR=/workspace/.tmp   # if the workspace is mounted at its host path, use that path/.tmp
mkdir -p "$TMPDIR"
```

Note: the temp dir is inside your workspace, so it is on your host filesystem and files persist after the session - add it to `.gitignore` and clean it up periodically.

**Coi's built-in protection:**

- `/tmp` defaults to the container's root virtual disk - no RAM cap, shares the storage pool
- Old `/tmp` files removed by age and total size (`tmp_max_age`, `tmp_max_size`; see [Resource and Time Limits - `/tmp` Cleanup](Resource-and-Time-Limits#tmp-cleanup-tmp_max_age-tmp_max_size))
- Optional RAM-backed tmpfs available by setting `tmpfs_size = "4GiB"` in `[limits.disk]`

## DNS Issues During Build

**Symptom:** `coi build` hangs at "Still waiting for network..." even though the container has an IP address.

**Cause:** On Ubuntu systems with systemd-resolved, containers may receive `127.0.0.53` as their DNS server via DHCP. This is the host's stub resolver which only works on the host, not inside containers.

**Automatic Fix:** Coi automatically detects and fixes this issue during build by:

1. Detecting if DNS resolution fails but IP connectivity works
2. Injecting public DNS servers (8.8.8.8, 8.8.4.4, 1.1.1.1) into the container
3. The resulting image uses static DNS configuration

**Permanent Fix:** Configure your Incus network to provide proper DNS to containers:

```bash
# Option 1: Enable managed DNS (recommended)
incus network set incusbr0 dns.mode managed

# Option 2: Use public DNS servers
incus network set incusbr0 raw.dnsmasq "dhcp-option=6,8.8.8.8,8.8.4.4"
```

After applying either fix, future containers have working DNS automatically.

**Note:** The automatic fix only affects the built image. Other Incus containers on your system may still experience DNS issues until you apply the permanent fix.

**Why does Coi not automatically run `incus network set` for me?**

Coi deliberately uses an in-container fix rather than modifying your Incus network configuration:

1. **System-level impact** - Changing Incus network settings affects all containers on that bridge, not just Coi containers
2. **Network name varies** - The bridge might not be named `incusbr0` on all systems
3. **Permissions** - Users running `coi build` might not have permission to modify Incus network settings
4. **Intentional configurations** - Some users have custom DNS configurations for their other containers
5. **Principle of least surprise** - Modifying system-level Incus config without explicit consent could break other setups

The in-container approach is self-contained and only affects Coi images, leaving your Incus configuration untouched.

## Container Paused by Security Monitoring

**Symptom:** Your session suddenly freezes and `coi list` shows the container in "Frozen" state.

**Cause:** The security monitoring daemon detected a HIGH-severity threat and automatically paused the container to prevent potential data exfiltration or malicious activity. With `auto_kill_on_critical` enabled, a CRITICAL threat also pauses a container the check sees as persistent (see [Security Monitoring → Automated Response](Security-Monitoring#automated-response) and [Container Killed by Security Monitoring](#container-killed-by-security-monitoring)).

**Common triggers:**

- Large file read operations (by default more than 50MB in one poll interval, or faster than 10MB/s) - could be legitimate if analyzing big files
- Large file write operations (same thresholds as reads) - could be legitimate if creating archives
- A connection to a suspicious port other than 4444 or 5555, seen by process-level monitoring, that the firewall does not reject and you have not permitted explicitly on that port, except on a network inside the container (see [Security Monitoring → Process-Level Threats](Security-Monitoring#process-level-threats)): a rejected attempt is a WARNING unless it is part of a burst (see the next entry). An attempt to a host address the container's forward rules accept on that port (in restricted mode, the bridge gateway on every port) counts as not rejected and stays HIGH: coi reads only the forward rules, not the host's input chain that rejects it (see [Security Monitoring → Network-Level Threats](Security-Monitoring#network-level-threats-nftables))
- A burst of firewall-rejected connection attempts: attempts to `rejected_burst_threshold` (default 10) or more distinct destinations (address and port) within `rejected_burst_window_sec` (default 60) seconds. A single rejected attempt is a WARNING and does not pause (an attempt to a host address the forward rules accept on that port is not counted as rejected: on a suspicious port it stays HIGH, on any other port it raises nothing and does not count for the burst - see the previous entry); a burst is HIGH, so a scan still pauses the container with `auto_pause_on_high` on (the default). The rule covers the HIGH checks - a private address and an address outside the allowlist in both monitors, a suspicious port in the process-level monitor - and not the CRITICAL ones: the metadata endpoint, ports 4444 and 5555 in the process-level monitor, and a suspicious port seen by nftables monitoring except on a private address, which the private network check rates first. When coi cannot get the container's IP address, rejected attempts stay HIGH. It runs in `restricted`, `allowlist` and `none` mode. See [Security Monitoring → Network-Level Threats](Security-Monitoring#network-level-threats-nftables) for the full rule
- Suspicious process patterns that match known attack tools
- A write to a persistence or credential file, such as `~/.bashrc` or a tool's credential file when the tool refreshes its token (see [Security Monitoring → Sensitive File Access](Security-Monitoring#sensitive-file-access))

**Note:** A large read or write while the container's monitor starts up does not pause it: the monitor does not check these thresholds until one poll interval stays under them, at most 30 seconds. So a pause from a `coi run` command without `--prompt`, from a `coi shell` on a container whose monitor is already running, or after that window, is real I/O over the thresholds. See [Security Monitoring → Filesystem Threats](Security-Monitoring#filesystem-threats) for the rule.

**Diagnosis:**

```bash
# Check the audit log for what triggered the pause
coi audit <container-name>

# Look for HIGH-level threats
coi audit <container-name> | grep '"level":"high"'

# A persistent container can also be paused by a CRITICAL threat
coi audit <container-name> | grep '"level":"critical"'
```

A threat flagged by the nftables monitor is not in `coi audit`: also check `~/.coi/audit/<container-name>-nft.<YYYY-MM-DD>.jsonl`.

**Resolution:**

If the activity was legitimate (e.g., you asked the AI to analyze a large codebase):

```bash
# Unfreeze the specific container
coi unfreeze <container-name>

# Or unfreeze all frozen Coi containers
coi unfreeze
```

If you are unsure, review the audit log first. Look at the `title`, `category`, and `evidence` fields to understand what was detected.

`coi unfreeze` starts a container only under its network policy. When it refuses, the container stays frozen and the error names the cause:

- **No saved policy** - the error reports `no saved network policy for <name> and its current rules are not a complete coi policy, so it stays frozen`. Start the container again under your configured policy: `coi container stop --force <container-name>` and then `coi container start <container-name>` (Incus deletes an ephemeral container when it stops: run `coi persist <container-name>` before the stop to keep it). `coi kill <container-name>` removes it.
- **nft cannot enforce the saved policy** - the error reports `nft is not available or passwordless sudo is not configured` (open mode with the metadata block: `cannot block the cloud metadata endpoint (169.254.0.0/16) in open mode: ...`). Install nftables and the passwordless-sudo rule (`coi health --fix` helps), then unfreeze again; `coi container start` fails the same way until then.
- **The saved policy has `use_sudo = false`** - the same nft error, and fixing the host does not help: coi reads `use_sudo` from the policy the container's session saved. Set `use_sudo = true` in trusted-scope config, then restart the container with `coi container stop --force <container-name>` and `coi container start <container-name>` (`coi persist <container-name>` first if it is ephemeral): `start` applies the current config and saves a new policy. `coi kill <container-name>` removes it.
- **The rules could not be put in place around the resume** - coi reports the error. If this fails before the resume, the container was not resumed and stays frozen. If it fails after the resume, coi freezes the container again; if that second freeze fails too, the container keeps running and the error says so (`failed to apply network isolation (...), and failed to refreeze the container: ...`).

When the saved policy has `open` or `learn` mode with `block_metadata_endpoint = false`, there is nothing for nft to enforce, and the container resumes. See [Security Monitoring - Unfreezing Paused Containers](Security-Monitoring#unfreezing-paused-containers).

**Prevention:**

For projects that legitimately need large file operations, increase the thresholds. The start-up burst of a `coi shell` or `coi run --prompt` that starts the container's monitor is not a reason to do it: the monitor does not check it until the window closes, at most 30 seconds.

```toml
# ~/.coi/config.toml - a project .coi/config.toml cannot raise these
[monitoring]
file_read_threshold_mb = 200    # Increase from default 50MB
file_read_rate_mb_per_sec = 40  # Increase from default 10MB/s
rejected_burst_threshold = 25   # Distinct firewall-rejected destinations that make a HIGH (default 10)
```

For a legitimate burst of firewall-rejected connection attempts, raise `rejected_burst_threshold` in your own config as above: a project `.coi/config.toml` cannot raise it or shrink `rejected_burst_window_sec` (default 60 seconds). Or permit the destination, so the firewall accepts it: a destination accepted on that port is not rated as a private address or as outside the allowlist. In allowlist mode an `allowed_domains` entry opens a public address (see [Network Isolation → Allowlist Mode](Network-Isolation#allowlist-mode)); a private address can be opened with a [`[[network.hosts]]`](Static-Host-Entries) entry, in restricted and allowlist mode alike. Name the port in the entry's own `ports` (or the `:ports` suffix): the monitors exempt a suspicious port only for a host and port permitted explicitly, so a permit that does not name it can turn a WARNING into a HIGH or CRITICAL on an accepted connection. `none` mode ignores both settings.

**Note:** Only increase thresholds if you understand the security implications. The defaults are set to catch most exfiltration attempts while allowing normal development work.

## Container Killed by Security Monitoring

**Symptom:** Your session terminates unexpectedly and `coi list` shows no container for your workspace.

**Cause:** The security monitoring daemon detected a CRITICAL-severity threat and automatically killed the container to prevent malicious activity. A container the check sees as persistent is not killed: it is paused (see [Security Monitoring → Automated Response](Security-Monitoring#automated-response) and [Container Paused by Security Monitoring](#container-paused-by-security-monitoring)).

**Common triggers:**

- Reverse shell patterns detected (an interactive `bash -i`, a shell opening a `/dev/tcp/` connection to another machine, `nc` with suspicious flags)
- Metadata endpoint access (169.254.169.254) - cloud credential theft attempt
- Connection to a suspicious port, seen by nftables monitoring, except a private address the firewall does not allow on that port (rated as private network access: a WARNING, or HIGH for a burst or a TCP connection past its handshake) and a host and port you permitted explicitly (see [Security Monitoring → Network-Level Threats](Security-Monitoring#network-level-threats-nftables))
- Connection to port 4444 or 5555, seen by process-level monitoring, except a host and port you permitted explicitly and a network inside the container (see [Security Monitoring → Process-Level Threats](Security-Monitoring#process-level-threats))
- A shell whose input or output is a TCP connection (see [Security Monitoring](Security-Monitoring))

**Diagnosis:**

```bash
# Check the audit log (the day files and the -nft day files persist after the
# container is gone; aged day files are deleted by default)
cat ~/.coi/audit/<container-name>.*.jsonl ~/.coi/audit/<container-name>-nft.*.jsonl

# Look for CRITICAL-level threats
cat ~/.coi/audit/<container-name>.*.jsonl ~/.coi/audit/<container-name>-nft.*.jsonl | grep '"level":"critical"'
```

A day file is deleted once its whole day is older than `[monitoring] audit_log_retention_days`; `0` keeps everything (pruning off). See [Retention and Pruning](Audit-Log#retention-and-pruning).

**Resolution:**

CRITICAL threats are serious and typically indicate:

1. A prompt injection attack tricked the AI into malicious behavior
2. Malicious code in the project attempted to run
3. A false positive (rare, but possible)

Before starting a new session:

1. Review what the AI was doing when killed
2. Check if the project contains suspicious code
3. If it was a false positive, report it as an issue

**Interpreter one-liners (`python -c`, `perl -e`, `ruby -e`, `php -r`):** these
are flagged only when the command also carries a real network indicator (a
`socket`/`tcp`/`udp` keyword, an IP, or a `host:port` endpoint) — a benign
`python3 -c "print(2+2)"` will not kill the container. If your workflow
legitimately runs interpreter one-liners that reach the network (and you already
enforce a network allowlist), you can downgrade just this class instead of
disabling auto-kill:

```toml
[monitoring]
auto_kill_on_critical = true
reverse_shell_one_liners = "warn"   # audit interpreter one-liners; "off" to ignore them
```

The unambiguous patterns (`nc -e`, `socat EXEC:`, `/dev/tcp/`, `bash -i`, ...)
always stay CRITICAL; with monitoring on, only `auto_kill_on_critical = false` prevents the kill, or the pause of a persistent container. A plain `socat` that only reaches the container's own loopback raises no reverse-shell alert; an `EXEC:` or `SYSTEM:` address still alerts. See [Security Monitoring → Interpreter one-liner policy](Security-Monitoring#interpreter-one-liner-policy-reverse_shell_one_liners).

**Note:** Unlike HIGH threats (pause), a CRITICAL threat that kills the container requires starting a new session. This is intentional - the container state may be compromised.

## Docker or Docker Compose Fails Inside Session Containers

**Symptom:** `docker` or `docker compose` commands fail inside containers started with `coi shell`.

**Cause:** Docker support is off, so Coi does not set the Docker support flags (`security.nesting`, `security.syscalls.intercept.mknod`, `security.syscalls.intercept.setxattr`) on the session container. For the settings that turn it off, see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally).

**Fix:** Remove the setting that turns Docker support off; `[container] docker = true` in a project config does not turn it back on. With Docker support on (the default), Coi launches the container in three steps: `incus init` → configure flags → `incus start`, so the flags are set before the container starts.

## "missing or unsuitable terminal" With a Non-Standard TERM

**Symptom:** `coi shell` fails immediately with a "missing or unsuitable terminal" error.

**Cause:** Your terminal exports a `TERM` value that the container's terminfo database lacks, so tmux refuses to start the session. Coi maps to `xterm-256color` every `xterm-*` value except `xterm`, `xterm-color` and `xterm-256color` (for example kitty's `xterm-kitty`), and values that start with `wezterm`, `alacritty`, `kitty`, `foot`, `rio`, `contour`, `st-`, `tmux-256color` or `screen-256color`. Other values reach the container unchanged.

**Fix:** Start the session with a `TERM` value the container has: `env TERM=xterm-256color coi shell`.

## "Permission denied" or "I have no name!" in Container

**Symptom:** You see `I have no name!` as your shell prompt, or get `Permission denied` errors when accessing files like `.bashrc` inside the container.

**Cause:** The container's `code` user has a default UID/GID of 1000 baked into the base image, but your `code_uid` config is set to a different value. The mismatch means files owned by UID 1000 are inaccessible to the new UID.

**Fix:** Coi remaps the container user's UID/GID when `code_uid` differs from the image default, running `groupmod`, `usermod`, and `chown` during session setup.

If you need to fix this manually for a persistent container:

```bash
incus exec <container-name> -- usermod -u <your-uid> code
incus exec <container-name> -- groupmod -g <your-uid> code
incus exec <container-name> -- chown -R <your-uid>:<your-uid> /home/code
```

## Security Settings Silently Disabled

**Symptom:** Security features like `[network] block_private_networks`, `[monitoring] auto_pause_on_high`, or `[monitoring] auto_kill_on_critical` appear to be disabled even though you have not explicitly turned them off.

**Cause:** A config layer of higher priority sets the field to `false`, or another setting overrides it: for example, `[network] allow_local_network_access = true` turns private-network blocking off while `block_private_networks` stays `true`.

**Fix:** A field that a config file omits does not override the value from a lower-priority layer. Find the layer that sets the field to `false`, or the overriding setting, and remove it. A project config's `[network] block_private_networks = false` is ignored with a warning.

**Verification:** Check that your security settings are applied:

```bash
coi health --format json | jq '.checks.monitoring_configuration.details'
```

Confirm `auto_pause_on_high: true` and `auto_kill_on_critical: true` (the text output shows only each check's summary message, not these values).

## Firewall Rules Accumulating (Thousands of Rules)

**Symptom:** `sudo nft list ruleset` shows hundreds or thousands of stale rules. System may slow down processing a bloated ruleset.

**Cause:** Coi removes a container's firewall rules when the container ends through Coi: normal exit, shutdown, kill, or security responder auto-kill. A container that ends any other way leaves its rules behind.

**Fix:** To clean up stale rules:

```bash
# Dry run - see what would be cleaned
coi clean --orphans --dry-run

# Clean orphaned veths that Coi recorded and stale nft rules
coi clean --orphans
```

Only when `coi clean --orphans` finds stopped containers that are neither persistent nor delete-protected does it first ask to delete them. Answering `N` ends the command before the cleanup, so the orphaned rules stay (see [Container Operations → Clean Up](Container-Operations#clean-up)).

**Prevention:** Always stop containers via `coi shutdown` or `coi kill` rather than directly via `incus stop/delete`.

## Leftover Veth Interfaces Not Removed

**Symptom:** A host veth with no master bridge, left by a Coi container, stays after `coi clean --orphans`, and `coi health` does not count it as orphaned.

**Cause:** `coi clean --orphans` removes only veths that Coi recorded in `~/.coi/veths`, and Coi did not record this one (see [Container Operations → Running Coi Next to Other Incus Containers](Container-Operations#running-coi-next-to-other-incus-containers) for which veths Coi does not record).

**Fix:** Delete the veth by hand:

```bash
sudo ip link delete <veth>
```

Delete only a veth that you know a Coi container left: other tools (CNI plugins, manual `ip link` pairs) also make host veths with no master bridge.

## Warning: "could not ensure bridge forwarding rules"

**Symptom:** `coi shell`, `coi run`, `coi build`, `coi container launch` or `coi container start` prints one of these warnings when it starts a container:

```text
Warning: could not ensure bridge forwarding rules: the FORWARD chain drops <bridge>'s traffic and coi cannot add rules: ...
Warning: could not ensure bridge forwarding rules: could not inspect the FORWARD chain for <bridge>, no rules added: ...
Warning: could not ensure bridge forwarding rules: could not determine bridge name: no eth0 network found for container <name>
```

**Cause:** Coi cannot add its `coi-bridge-forward` rules (see [nftables Setup → Bridge Forwarding Rules at Launch](nftables-Setup#bridge-forwarding-rules-at-launch)). For the first two warnings, Coi could not run `iptables` through sudo (for example, only the `coi-nft` rule is in place):

- **"the FORWARD chain drops"**: Coi read the chain through `nft`, and it drops the bridge's traffic. The container may not get an IP.
- **"could not inspect the FORWARD chain"**: Coi could not read the chain (for example, iptables is the legacy variant, which `nft` does not show). Coi does not know whether the traffic is dropped.
- **"no eth0 network found"**: the container's `eth0` has no `network` and is not a `bridged` NIC (for example macvlan, ipvlan, routed or physical), so Coi has no network to add rules for. Coi adds no rules and the command continues; whether the container gets network access then depends on how that NIC is set up in Incus, not on Coi's rules. The fixes below do not apply to this warning.

**Fix:** do one of these:

- Grant passwordless sudo for `iptables`, so Coi adds its rules itself. This is root-equivalent: `coi health --fix` prints the command for you to run, and does not apply it (see [System Health Check → Fixing Problems](System-Health-Check#fixing-problems---fix)).
- Add ACCEPT rules for the bridge yourself, the same ones Coi adds:

  ```bash
  sudo iptables -I FORWARD -i incusbr0 -j ACCEPT -m comment --comment coi-bridge-forward
  sudo iptables -I FORWARD -o incusbr0 -j ACCEPT -m comment --comment coi-bridge-forward
  ```

  Replace `incusbr0` with the bridge name from the warning.

When Coi can read the FORWARD chain through `nft` and the chain accepts the bridge's traffic, Coi prints no warning, even if it cannot run `iptables` through sudo.

## Settings.json Overwritten (Lost API Credentials)

**Symptom:** Your `~/.claude/settings.json` is overwritten with sandbox/bypass settings after running `coi shell`. Custom settings like AWS Bedrock credentials, environment variables, or personal preferences are lost.

**Cause:** The existing `~/.claude/settings.json` is not valid JSON. Coi then warns `Existing <file> has invalid JSON, overwriting with sandbox settings` and writes only the sandbox settings.

**Fix:** When the file is valid JSON, Coi performs a deep merge of settings, preserving your existing configuration while adding sandbox permissions. Your `env` variables, `allowedTools`, and other custom settings are preserved.

Fix the JSON before the next session. If your settings are already lost, restore them from backup or recreate them.

## Sandbox Context Duplicated in ~/.claude/CLAUDE.md

**Symptom:** `~/.claude/CLAUDE.md` inside a persistent container holds the Coi sandbox context multiple times, and Claude Code warns the file exceeds its 40k-character limit.

**Cause:** The file holds unmarked copies of the sandbox context block (one report hit 16 copies / 108k characters).

**Fix:** The block is delimited by `# BEGIN COI Sandbox Context` / `# END COI Sandbox Context` markers and injection is idempotent: each session replaces the managed block with a single fresh copy while preserving your own content. Already-bloated files are healed automatically on the next session — unmarked copies are removed. Start a session; no manual cleanup needed.

## Cross-Device Link Error When Saving Session

**Symptom:** Session save fails with `EXDEV` (cross-device link) error, typically when `/tmp` and the session storage directory are on different filesystems or mount points.

**Fix:** Coi falls back to a recursive copy when `os.Rename` fails with `EXDEV`. The saved session leaves out symlinks and special files (FIFOs, sockets, device nodes).

## Parent Dir of a Protected Path Cannot Be Renamed or Removed

**Symptom:** In the container, renaming or removing a dir such as `.git`, `.git/info`, `.claude` or `.codex` fails with `Device or resource busy`. Moving a file between that dir and the rest of the workspace with a plain `rename(2)` (for example Python's `os.rename`) fails with `EXDEV` (`Invalid cross-device link`).

**Cause:** The dir lies between the workspace root and a protected path, so Coi mounts it over itself - see [Security Best Practices - Parent Dirs Are Pinned](Security-Best-Practices#parent-dirs-are-pinned). The pin exists only in the container. This is a different cause from [Cross-Device Link Error When Saving Session](#cross-device-link-error-when-saving-session).

**What to do:**

- **Moving files:** use `mv`, which falls back to copy and delete; in your own code, copy the file and then delete the original.

## Workspace Refused: It Contains Coi's Own Directory

**Symptom:** `coi shell` or `coi run` stops before any container work with `refusing to use <dir> as the workspace: it contains coi's own directory ~/.coi ...`.

**Cause:** The workspace is the home directory, `/home`, `/`, or any other directory that contains `~/.coi` - whether it comes from the current directory, `--workspace`, an alias, or a symlink to one of these. Such a session would mount coi's own directory into the container and set the immutable flag on protected paths inside it, so coi could not save the record it needs to remove the flags, and every later coi command would fail with `launch lock: open ~/.coi/locks/...: operation not permitted`. Mounting `~/.coi` would also expose coi's sessions, logs and config to the agent.

**Fix:** Run coi from a project directory, or pass `--workspace <project dir>`. If `~/.coi` already has the immutable flags set, clear them with `sudo chattr -R -i ~/.coi`.

## Coi Refuses to Start: "security.privileged=true"

**Symptom:** `coi shell`, `coi run`, or `coi build` fails immediately with an error about `security.privileged=true` being detected.

**Cause:** The default Incus profile (or the container config) has `security.privileged=true` set. Privileged containers disable all container isolation - seccomp, AppArmor, and UID mapping are all bypassed. Coi refuses to run in this configuration because it defeats the entire security model.

**Fix:**

```bash
# Remove the privileged setting from the default profile
incus profile unset default security.privileged

# Verify it's gone
incus profile get default security.privileged
# Should return empty or error (meaning it's unset - which is the safe default)
```

**Verification:**

```bash
coi health
# Should show:
#   [OK]   Privileged check  : Default profile uses unprivileged containers
#   [OK]   Security posture  : Full isolation — unprivileged containers with seccomp and AppArmor
```

**Note:** Incus containers are unprivileged by default. This setting is only present if someone explicitly set it. If you need privileged containers for other (non-Coi) workloads, use a separate Incus profile rather than changing the default.

## Kernel Version Warning on Startup

**Symptom:** `coi shell`, `coi run`, or `coi build` prints a warning on stderr about the host kernel being below 5.15.

**Cause:** Kernels older than 5.15 may lack security features (user namespaces, seccomp improvements, cgroup v2) that Incus relies on for safe container isolation. Coi warns but does not block - containers still start.

**What to do:**

- If your system is running a recent distribution (Ubuntu 22.04+, Fedora 36+, Debian 12+), you likely already have kernel >= 5.15
- If you see this warning, consider upgrading your kernel or distribution
- The warning is informational - Coi continues to work, but isolation may be weaker on very old kernels

**Verification:**

```bash
uname -r
# Should show 5.15 or higher

coi health
# Should show:
#   [OK]   Kernel version    : Kernel 6.x.x (>= 5.15)
```

**Note:** This check is skipped on macOS/darwin and on any failure to read the kernel version.

## Incus Version Warning on Startup

**Symptom:** `coi shell`, `coi run`, or `coi build` prints this warning on stderr:

```text
WARNING: Incus <version> is older than the recommended 7.6, which includes security fixes. Coi still runs on it. Please upgrade Incus to 7.6 or newer, for example from the Zabbly repository: https://github.com/zabbly/incus
```

**Cause:** The Incus server meets the required minimum 6.0 but is older than the recommended 7.6, so it lacks security fixes. Below 6.0 these commands stop with an error instead.

**What to do:** Upgrade Incus to 7.6 or newer: see the [Linux Setup Guide](Linux-Setup-Guide) or the [macOS Setup Guide](macOS-Setup-Guide).

**Verification:**

```bash
incus version
# "Server version" should show 7.6 or higher

coi health
# Should show:
#   [OK]   Incus             : Running (version <version>)
# On Incus older than 7.6 the check also stays [OK], with the note
# "works, but 7.6+ is recommended; older Incus lacks security fixes"
```

**Note:** No warning appears when Coi cannot read the Incus server version.

## Container Fails to Start

**Symptom:** `coi shell` / `coi run` stops with a start error, or a container that briefly looked up stops again during startup.

**What to do:** Coi stops waiting as soon as the container is no longer running and quotes the first errors from its start log (`lxc.log`) — read those first. See the full log with `incus info --show-log <container>`. After a failed `coi shell` start, coi removes a container the launch created unless it is delete-protected (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)), so this log stays only for a delete-protected container, one the launch restarted, or one coi could not check or delete (see [Leftover Container After a Failed or Interrupted Launch](#leftover-container-after-a-failed-or-interrupted-launch)). Common causes are a missing mount source (a path in `[[mounts]]` or a protected path that was deleted) and an idmap/shift problem on the mounted filesystem (`coi health` checks both). A start that keeps failing on the container's network device (`Failed to start device "eth0"`) is retried and has its own entry: [Start Fails on the Container's Network Device](#start-fails-on-the-containers-network-device).

## Start Fails on the Container's Network Device

**Symptom:** `coi shell`, `coi run`, `coi container start` or `coi container launch` cannot start a container and prints one warning per attempt:

```text
Warning: container coi-abc12345-1 could not get a network address (attempt 1/5): exit status 1: Error: Failed to start device "eth0": No available IP could not be found
```

`coi shell` prints these warnings with a `[setup] ` prefix. A network-device failure with another cause prints `failed to start on its network device` in place of `could not get a network address`. When all 5 attempts fail on the network device and the last one finds no free address, the command tries to log the network's DHCP leases and ends with `incus network address pool exhausted after 5 start attempts: ...`, exiting `6` (see [Container Operations - Exit Codes](Container-Operations#exit-codes)); another network-device failure ends with Incus's own error and exits `1`.

**Cause:** Incus could not bring up the container's `eth0`. When the warnings say `could not get a network address`, the Incus bridge has no free address for the container: a stopped container holds its address until it is deleted, and stale leases expire only with time. coi makes up to 5 start attempts over about two minutes; when no address is free, each wait is preceded by saving and deleting stopped non-persistent session containers that provably hold no live session, because deleting them is what frees their addresses (see [Container Lifecycle and Sessions - Slot Allocation](Container-Lifecycle-and-Sessions#slot-allocation)). A warning that says `failed to start on its network device` names another `eth0` cause: the Incus error at the end of the warning states it.

**What to do when no address is free:** delete stopped containers you no longer need, then start again:

- `coi kill <name>` stops and deletes one container; a delete-protected one is stopped and kept, so it keeps holding its address (see [Kill Containers](Container-Operations#kill-containers)).
- `coi clean` lists the stopped Coi containers and asks before it deletes them. It deletes the ones that are not persistent — also ones with no persistent mark, for example from `coi container launch` — and always keeps delete-protected ones; `--include-persistent` adds the persistent ones, and [`[clean] stopped_older_than`](Container-Operations#clean-up) limits the list to containers last started longer ago than that (see [Clean Up](Container-Operations#clean-up)).

Deleting containers frees addresses only when the pool is full; for another network-device cause it changes nothing. Neither `coi kill` nor `coi clean` saves a session before it deletes. A start retry keeps a stopped container when saving its session fails, and prints a warning ending with `keeping it so its conversation is not lost`: that container can hold the only copy of a recent conversation, so check the output of the failed start for that warning before you delete the container with either command.

## Leftover Container After a Failed or Interrupted Launch

**Symptom:** A `coi shell` launch failed or was interrupted (Ctrl+C or `SIGTERM`) after it created or restarted the container but before setup finished, and printed one of these warnings:

- `Warning: could not check container ...`, `Warning: Failed to delete container` or `Warning: Failed to stop container`: `coi list` still shows that container.
- `Warning: Failed to clear immutable on ...`: on the host, the protected paths it names (for example `.git/hooks`) cannot be changed or deleted, also when the container was removed.

**Cause:** A launch whose setup fails or is interrupted undoes its container start (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)). When that undo cannot check, delete or stop the container, the container stays. The undo first clears the host-side immutable bits on the protected paths; a path it cannot clear keeps its bit, and the undo still removes or stops the container (see [Security Best Practices - Host-Side Immutable Protection](Security-Best-Practices#host-side-immutable-protection)).

**What to do:**

1. If `coi list` still shows the container, delete it: `coi kill <container>` (running or stopped). `coi clean` also deletes it if it is stopped and not persistent, together with every other stopped Coi container that is not persistent (with [`[clean] stopped_older_than`](Container-Operations#clean-up) set, only stopped containers last started longer ago than that). A delete-protected container is the exception: `coi clean` never deletes it — no clean flag overrides protection — and `coi kill` stops it and keeps it unless it is ephemeral (Incus deletes an ephemeral container on stop), printing `stopped, kept (delete-protected)`. To delete one, run `coi container unprotect <name>` first (see [Container Operations - Start/Stop/Delete](Container-Operations#startstopdelete)); a protection key set through an Incus profile must be removed from that profile.
2. Run `coi clean`. It clears the immutable bits of containers that no longer exist, using the records in `~/.coi/immutable-locks/`. When it finds stopped Coi containers, it first asks before it deletes them; if you answer no, it stops before it clears the bits.

## Incus Is Not Available

**Symptom:** `coi shell`, `coi run`, `coi build` or `coi image list` stops with one of these messages and exits with code `3`. The container, file and snapshot commands in the exit `3` row also exit `3` when an Incus call fails because Incus is missing, its daemon does not answer, or the user may not open its socket (a `coi container exec --capture` in `json` format exits `0` instead; see [Container Operations - Exit Codes](Container-Operations#exit-codes)).

**What to do:** follow the message:

| Message | Fix |
|---------|-----|
| `incus is not installed — please install Incus first` | Install Incus: see the [Linux Setup Guide](Linux-Setup-Guide) or the [macOS Setup Guide](macOS-Setup-Guide). |
| `incus is not available — please ensure you are in the incus-admin group` | Check that your user is in the `incus-admin` group. |
| `the incus-admin group does not exist; please install Incus` | Install Incus: see the [Linux Setup Guide](Linux-Setup-Guide) or the [macOS Setup Guide](macOS-Setup-Guide). |
| `you have been added to the incus-admin group but your current session does not have it active yet` | Log out and back in, or run `newgrp incus-admin`. |
| `please add your user to the incus-admin group and re-login` | Run `sudo usermod -aG incus-admin $USER`, then log out and back in, or run `newgrp incus-admin`. |
| `please check that the Incus daemon is running (sudo systemctl start incus)` | Start the daemon: `sudo systemctl start incus`. |
| `The incus daemon doesn't appear to be started` | Start the daemon: `sudo systemctl start incus`. |
| `You don't have the needed permissions to talk to the incus daemon` | Check that your user is in the `incus-admin` group (see the rows above). |

The last two messages come from the incus client itself, which appends its socket path after the text. A `coi container exec --capture --format=raw` prints no message for a failed Incus call, only the exit code.

`coi health` also checks Incus availability and group permissions.

## "Waiting for another coi launch of this workspace"

Another `coi shell` / `coi run` for the same workspace is picking its slot at the same moment; launches take turns until each one's container is up, which usually takes a few seconds. Two workspaces that set the same `[container] session_name` share one launch lock, so a launch of either waits for the other even though the message names only this workspace (see [Named Sessions](Container-Lifecycle-and-Sessions#named-sessions-session_name)). If it waits much longer, the other launch is probably building the image. Ctrl-C cancels the wait.

## Profiling Slow Startup

**Symptom:** `coi run`, `coi shell`, or `coi build` takes tens of seconds to start and you want to see where the time actually goes before changing anything.

**Cause:** Almost all of a session's startup is `incus` subprocesses — typically ~95%+ of wall time — and most of that is a single `incus init` that unpacks the base image. On a `dir` storage pool that one unpack can be ~70% of a `coi run` (~5-6s per unpacked GB, every session).

**Check the storage pool first:** `coi health` names each pool's driver in its storage line (`default (zfs): …`) and warns outright on `dir` pools and LVM pools without a thin pool. If it warns on one of those, the fix is recreating the pool with a copy-on-write driver (zfs/btrfs) — re-running `install.sh` sets one up when it can — and startup cost drops to near-free cloning. On such pools, image size is a per-session cost, so lean images pay off twice.

**What to do:** Set `COI_TIMING_DEBUG=1` on any command to print a wall-clock startup timeline to stderr at exit — every pipeline phase, every teardown, and each `incus` and `nft` call, nested by containment, followed by per-category totals and the slowest `incus` calls. It also shows how long coi took before its first phase (process start, config load):

```bash
COI_TIMING_DEBUG=1 coi run -- true
```

For a machine-readable dump instead of stderr output, point `COI_TIMING_DEBUG_JSON` at a file:

```bash
COI_TIMING_DEBUG_JSON=/tmp/coi-timing.json coi run -- true
```

To average across several runs, `scripts/bench-run.py` in the source tree runs `coi run -- true` N times and reports the median split:

```bash
scripts/bench-run.py -n 5
```

The instrumentation lives permanently on the hot paths but records nothing unless one of these variables is set, so it is free to leave in place when unset.

## Firewall Ruleset Grows Huge (firewalld + NetworkManager)

**Symptom:** `sudo nft list ruleset` shows tens of thousands of rules in `table inet firewalld` — one report reached 101,888 rules — even with only a few containers running.

**Cause:** NetworkManager enrolls each container's host-side `veth*` interface into firewalld's default zone. When the container is deleted the veth vanishes, but the zone registration leaks — and firewalld generates its FORWARD policy rules as the cross product of zone interfaces, so the ruleset grows with the square of leaked veths (145 dead veths ≈ 145² × 4 rule shapes ≈ 100k rules). This is a NetworkManager/firewalld interaction, not a Coi rule leak: Coi's own `ip coi` tables stay small.

**Diagnose:**

```bash
# Which table holds the bulk?
sudo nft list ruleset | awk '/^table/ {t=$0} /^\t\t/ {r[t]++} END {for (x in r) print r[x], x}' | sort -rn | head -5

# Dead veths registered in zones (interfaces listed that no longer exist)
sudo firewall-cmd --get-active-zones
```

`coi health` detects this directly (the `firewalld_veth_bloat` check warns when dead veth registrations accumulate).

**Fix:**

```bash
# 1. FIRST verify the Incus bridge is in the trusted zone PERMANENTLY —
#    a runtime-only binding would be lost by the reload and break new
#    container traffic:
sudo firewall-cmd --permanent --zone=trusted --list-interfaces   # must include incusbr0
# if missing: sudo firewall-cmd --permanent --zone=trusted --add-interface=incusbr0

# 2. Rebuild runtime state — dead veth registrations drop out instantly:
sudo firewall-cmd --reload

# 3. Prevent recurrence — stop NM enrolling veths at all
#    (the install script sets this up automatically):
sudo tee /etc/NetworkManager/conf.d/99-coi-unmanaged.conf <<'EOF2'
[keyfile]
unmanaged-devices+=interface-name:veth*
EOF2
sudo systemctl reload NetworkManager

# 4. Sweep Coi's own orphaned rules while you're at it
#    (when it finds stopped containers to delete, it asks first: y or
#     --force deletes them; N ends the command and the rules stay):
coi clean --orphans
```

Established container connections survive the reload (conntrack state is kept, and only firewalld's own table is rebuilt — the `incus`/`coi` tables are untouched). Docker re-applies its firewalld state on reload automatically; if Docker networking looks off afterward, `sudo systemctl restart docker`. Excluding `veth*` from NetworkManager is safe alongside Docker and Incus: container traffic policy lives on the bridges (`incusbr0`, `docker0`, `br-*`), which stay zone-managed.

## Host Will Not Suspend While a Container Is Running

**Symptom:** With a coi container running (typically a laptop with the lid closed), the host refuses to sleep. Suspend aborts with `Device or resource busy`, `logind` retries forever so the machine never sleeps, and on lid-open it takes ~20 s to accept input.

**Cause:** The Ubuntu base image pulls in `udisks2` (as an `fwupd` dependency). `udisksd` keeps `/proc/swaps` open in its main loop to watch for swap changes. Under Incus, `/proc/swaps` is backed by `lxcfs`, so that `poll()` is a FUSE request served by a daemon on the host. When the host suspends, the kernel freezer stops `lxcfs` while the request is in flight - it can never be answered, `udisksd` wedges in uninterruptible `D` state and refuses to freeze, and after the freezer's 20 s timeout the whole suspend is aborted.

**Fix:** The image build disables and masks `udisks2` (it is disk / removable-media management, useless inside a sandbox), closing the deadlock.

**What to do:**

- Rebuild your base image so the mask is applied: `coi build --force`
- If you cannot rebuild yet, mask it in a running container as a stopgap:

```bash
sudo systemctl disable --now udisks2.service
sudo systemctl mask udisks2.service
```

**Verification:**

```bash
# Inside a session container - should report "masked"
systemctl is-enabled udisks2.service
```

## Chrome Sandbox, Rootless Podman or Flatpak Fail With a User-Namespace Error

**Symptom:** Running as the non-root user: Chrome reports it has no usable sandbox, rootless `podman` / `buildah` cannot set up their user namespace, `flatpak` apps will not start, or a plain `unshare -Ur` fails with `write failed /proc/self/uid_map: Operation not permitted`.

**Cause:** The host restricts unprivileged user namespaces (Ubuntu 24.04+, `kernel.apparmor_restrict_unprivileged_userns = 1`), and the restriction applies inside containers. Ubuntu exempts specific programs through AppArmor profiles, but the coi image masks `apparmor.service`, so the guest's AppArmor profiles are not loaded - see [Image Management - AppArmor Inside the Container](Image-Management#apparmor-inside-the-container).

**What to do:**

- **Chrome / Chromium:** run with `--no-sandbox`; the container is the sandbox. Playwright's headless default needs no change.
- **Podman / Buildah:** run them with `sudo` (not available with `[security] passwordless_sudo = false`), or use Docker, which works unchanged when Docker support is on (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)).
- **Flatpak:** install the tool another way (apt, mise, a release binary).
- **Snaps:** the image has no snapd ([Image Management - No snapd in the Image](Image-Management#no-snapd-in-the-image)); install the tool another way.

**Verification:**

```bash
# On the host - 1 means unprivileged user namespaces are restricted
cat /proc/sys/kernel/apparmor_restrict_unprivileged_userns

# Inside a session container - should report "masked"
systemctl is-enabled apparmor.service
```

## Still Stuck?

If none of the above solved your problem, [join us on Slack](https://slack.karafka.io) - the community is happy to help.

## See Also

- [FAQ](FAQ) - Common questions with conceptual answers
- [System Health Check](System-Health-Check) - Automated environment verification
- [Security Monitoring](Security-Monitoring) - Threat events that may look like errors
- [Network Isolation](Network-Isolation) - Network-related issues and diagnosis
