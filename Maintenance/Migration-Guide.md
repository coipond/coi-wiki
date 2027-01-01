# Migration Guide

This page documents breaking changes between Coi versions and how to migrate. Check this page after a `coi update` if the release notes mention configuration or behavior changes.

# Upgrading from 0.20

## Breaking: Commands

- **A start that still finds no free address on the container's Incus network after all start retries exits `6`** - `coi shell`, `coi run` when it restarts an existing persistent container and `coi container start` exited `1` when every start attempt failed and the last one found no free address; they now exit `6`. A fresh `coi run` and `coi container launch` did not retry the start at 0.20, so a full address pool exited `1` there; they retry it now (see [Container Lifecycle and Sessions - Slot Allocation](Container-Lifecycle-and-Sessions#slot-allocation)). See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **`coi image exists` exits `3` when the Incus check fails** - `1` now always means "no"; before, a failed check exited `1`, the same as a "no" answer. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **`coi image publish`, `delete`, `cleanup` and `info` exit `3` when an Incus call fails** - before, a failed Incus call (daemon unreachable, incus not installed) exited `1` like any other failure; an unclassified Incus failure or a missing image still exits `1`. `coi image publish` of a container that does not exist now exits `4`, before `1`. A failed `coi container launch` start likewise exits `3` when the Incus daemon is unreachable and `4` when the container is not found, instead of always `1`. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **`coi shell` and `coi run` refuse a workspace that contains `~/.coi`** - started from the home directory (or `/home`, `/`, or with `--workspace` or an alias naming one, also through a symlink), a session exposed coi's own directory to the container and set the immutable flag on it, so every later coi command failed until the flags were removed by hand. Both now stop before any container work with `refusing to use <dir> as the workspace: ...`. Run coi from a project directory, or pass `--workspace <project dir>`. See [Troubleshooting - Workspace Refused](Troubleshooting#workspace-refused-it-contains-cois-own-directory).
- **A failed check for the `code` user stops `coi shell` and `coi run`** - when coi could not check whether the container has the `code` user (an Incus error, or `id` not working in the container), `coi shell` logged a warning and ran the session as root, and `coi run` skipped the UID/GID remap of a new container; both now stop with the error. An image without a `code` user still runs as root. See [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally).
- **Cleanup reports a frozen container as frozen, not stopped** - when a session ended while the container was frozen (paused), coi said `Container kept (stopped)` for a persistent container and `Container was stopped, removing...` for an ephemeral one; they now say `Container kept (frozen) - run 'coi unfreeze <name>' to resume it` and `Container was frozen, removing...`. The actions are unchanged. See [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions#how-it-works-internally).
- **`coi build` and `coi health` open a container's network path the way a session does** - before, both put the iptables fallback rules on the default profile's bridge instead of the container's own network, installed no hairpin block, and removed the shared iptables bridge rules as soon as they finished, even while other containers still ran. Now both use the same open-mode path as `coi shell`: rules go on the container's own network, and cleanup removes the container's own rules while the shared bridge rules stay until no other container runs. `coi build` no longer prints `nft rules added for build container (<ip>)`; `coi health` can end its connectivity probe with `Failed to apply firewall rules: <problem>`. See [System Health Check - Container Connectivity Details](System-Health-Check#container-connectivity-details).
- **A container whose persistent mark cannot be read is not deleted** - when Incus could not answer the read of `user.coi.persistent` (a transient error), `coi shell --slot N`, `coi shell --resume` and `coi run --slot N` counted the container as unmarked and could delete one kept by `coi persist`; they now stop with `cannot read the persistent mark of container <name>: <reason>` before anything is deleted, and exit `3` when Incus is unreachable. At launch, the mark is read only when `[container] persistent` is not set and the launch is not already persistent; with an explicit `persistent = false` the launch does not read it and still deletes a stopped leftover (a delete-protected one is kept). Session-end cleanup keeps the stopped or frozen container with a warning, and the end of a non-persistent `coi run` stops the container instead of deleting it (it is kept only if `coi persist` marked it). `coi container protect` warns about the failed read and still protects the container. See [Container Lifecycle and Sessions - coi persist](Container-Lifecycle-and-Sessions#coi-persist).
- **The named-session fork warning no longer suggests `--slot N` or `--resume` with `[container] persistent = false`** - when a named session's launch forked to a new slot and its old container was stopped, the warning suggested reusing it with `--slot N` or `--resume`; with an explicit `persistent = false` both can delete that stopped container instead of reusing it (a delete-protected one is kept), so the warning now suggests restarting it with `coi shell --container <name>`. A launch that names a container with `--container` prints no fork warning, and without the explicit setting the warning is unchanged. Only the warning text changed, not what the launch does. See [Container Lifecycle and Sessions - Named Sessions](Container-Lifecycle-and-Sessions#named-sessions-session_name).
- **A failed Incus call in the container, file and snapshot commands exits `3`, not `1`** - `coi container stop`, `delete`, `mount`, `list`, `info` and `exec`, `coi file push` and `pull`, and `coi snapshot create`, `list`, `restore` and `delete` now exit `3` when an Incus call fails because the daemon is unreachable, incus is missing, or the user may not open its socket; before, such a failure exited `1`, except `2` for a `coi file push -r` destination check and `255` for a raw exec with the Incus 7.8+ client, and the snapshot commands already exited `3` when incus was missing, except `snapshot list --all`. A container that does not exist now exits `4`; before, it exited `1`, except `2` for a `coi file push -r` destination check and `255` for a raw exec with the 7.8+ client; for the snapshot commands this means a container name (with the prefix) or `COI_CONTAINER`, an alias matching no running container still exits `1`. A raw exec with the 7.8+ client that fails on a stopped or frozen container keeps `255`; when coi's own check whether the container exists fails with an error it does not recognize (for example `Project not found`), that exec now exits `1` (before: `255`). For `coi container exec`, a plain exec or `--capture --format=raw` returns the `3` and `4` codes; `--capture --format=json` exits `0` and reports the failure in the JSON. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **Plain `coi container exec` exits with the command's own code** - before, any failing in-container command exited `1`; now `coi container exec` without `--capture` exits with the command's own code, with and without `-t`. `--capture --format=raw` already passed the command's code and `--capture --format=json` still exits `0`. With the Incus 7.8+ client, a plain exec on a stopped container now exits `255` (before `1`), the client's own code; a raw exec already exited `255` there. A script that tests exec for exit `1` must test for non-zero or for the command's real code: a command can itself exit `3`, `4` or `255`, so those codes alone do not prove an Incus failure. See [Container Operations - Execute Commands](Container-Operations#execute-commands).
- **`coi snapshot list --all` and `coi snapshot delete --all` exit `3` when an Incus call fails** - when a snapshot listing failed for one container (`list --all`) or a snapshot delete failed (`delete --all`), the command tried the rest but exited `0`, and `list --all --format json` hid the failed containers entirely. Now every container and snapshot is still tried, the results of the ones that worked are kept, each failure is named on stderr (also in JSON mode), and the command exits `3` when any Incus call failed. When the container listing itself succeeds and finds Coi containers, `list --all --format json` stdout stays valid JSON: it holds only the containers whose snapshots were listed; with no Coi containers stdout is empty and the exit is `0`. See [Snapshot Management - List Snapshots](Snapshot-Management#list-snapshots).
- **A started container that never gets an IPv4 address exits `7` after a DHCP renewal and one restart** - when a running container stays without an address, `coi shell`, `coi run`, `coi container start` and `coi container launch` used to wait 30 s and fail with a bare timeout and exit `1`. Now, after 10 s without an address, coi asks the container's eth0 for a new lease, waits on to 30 s, and then restarts the container once - only when that command started the container; one that was already running is never restarted - and waits again. If the address still never arrives, coi logs the guest's eth0 state and the network's DHCP leases and exits `7`; for `coi container start` and `coi container launch` this holds only for a container whose name starts with the container prefix. `coi hosts add` also exits `7` (before: `1`) when a container has no address. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **Ctrl+C while `coi container start` waits for the address stops the container** - before, interrupting that wait left the container running; now it stops the container, also one that was already running before the command. This holds for a coi container (name starting with the container prefix) in `restricted`, `allowlist` and `none` mode or `open`/`learn` mode with `block_metadata_endpoint = true` (the default). Starting a frozen coi container resumes it, and Ctrl+C does not stop it after that, so it stays running. On a container whose name does not start with the container prefix, `coi container start` does not wait for an address, so Ctrl+C leaves it running. See [Container Operations - Start/Stop/Delete](Container-Operations#startstopdelete).
- **`coi unfreeze` resumes a container only under its network policy** - a frozen container could hold no nft rules (a session whose save failed keeps the container and removes its rules) and unfreeze started it with no filter. Now an intact policy is left exactly as it is and the container simply resumes; a torn-down one is rebuilt around the resume: egress is blocked while frozen, the container resumes, and coi applies the policy the container's session saved. The container stays frozen, and coi exits with an error naming the cause, when it has no saved policy and no complete coi policy is already in place (whatever the mode), or when its saved policy needs rules nft cannot enforce - except in `open` or `learn` mode with `block_metadata_endpoint = false`, where there is nothing to enforce without nft and the container resumes. In the unfreeze-all form a failed container stays frozen and is reported, the others are still tried, and the command still exits with an error; only a failed setup after the resume whose second freeze also failed leaves the failed container running. See [Security Monitoring - Unfreezing Paused Containers](Security-Monitoring#unfreezing-paused-containers).
- **`coi tmux send` types the text exactly as given** - the text used to go through a shell and tmux `send-keys` without `-l`: `$VAR` and backticks in it were expanded first (a backtick pair ran a command in the container as the code user), a text equal to a tmux key name (`Enter`, `C-c`) was sent as that key, and a newline, tab or ESC in the text was typed as the escape text `\n`, `\t` or `\x1b`. Now the bytes reach the pane as given: a newline arrives as a line feed (Ctrl+J) - a shell prompt runs each line, an agent that reads Ctrl+J as a new line keeps the text as one prompt - and other control bytes act as that key; the Enter that submits the text is appended after it. A text that starts with `-` needs `--` before it: `coi tmux send <name> -- "<text>"`. The host shell still expands `$VAR` in a double-quoted argument before coi runs it. See [Tmux Automation - Send Commands](Tmux-Automation#send-commands).
- **`coi clean --pools` no longer deletes running or frozen containers** - `coi clean --pools` (and `--all`) used to stop and delete running containers and force-delete frozen ones in unreferenced storage pools, although `coi clean --help` says running and frozen containers are never deleted. It now deletes only stopped ones: a running or frozen container in an unreferenced pool is kept and counted, a container in any other non-stopped Incus state (e.g. `Error`) is kept and counted on its own line, each container's state is read again just before its delete, and `--force` and `--include-persistent` do not change this. See [Container Operations - Clean Up](Container-Operations#clean-up).
- **The resume commands printed by two failure messages repeat a chosen profile** - after a failed session save kept the container, and after a `max_duration` restart whose supervisor did not exit, the printed `coi shell --resume=<session-id>` left out the profile the session ran under, so for a profile selected with `--profile` or saved on an alias, when the profile selects another tool, it looked for the session among the default tool's sessions and failed with `session '<id>' not found`; both messages now print `coi shell --resume=<session-id> --profile <name>`. A profile that came only from `[defaults]` or from the resumed session's metadata is not repeated: the next launch applies or re-derives it. See [Resource and Time Limits - Restarting a `coi shell` Session at `max_duration`](Resource-and-Time-Limits#restarting-a-coi-shell-session-at-max_duration).
- **A fresh `coi shell` refuses to launch when an Incus profile defeats the kernel-surface hardening** - with `[security] reduce_kernel_surface = true` (or `[container] docker = false`), an attached Incus profile pinning a key the hardening needs unset (e.g. `security.nesting=true`) used to be ignored by a fresh `coi shell`: the container booted with the wider surface. `coi run` and `coi container launch` already refused it. Now a fresh `coi shell` stops before the container's first boot with `kernel-surface policy cannot be enforced: <key>=<value> remain(s) in effect via an attached Incus profile ...`, naming the key, and removes the container it created (a delete-protected one is kept stopped). To launch again: remove the key from the container's Incus profile (`incus profile unset <profile> <key>`), or relax `[container] docker` / `[security] reduce_kernel_surface`. See [Threat Model: Containment Limits - What `reduce_kernel_surface` Does](Threat-Model-Containment-Limits#what-reduce_kernel_surface-does--and-does-not).

## Breaking: Tools in the Image

- **The image installs claude, codex, omp, goose and opencode (v1) with mise, at pinned versions** - `coi build` ran the claude, codex and omp install scripts and downloaded the newest OpenCode v1 release, so each build got the latest release. Now each tool is installed at a version pinned in coi, under `~/.local/share/coi/agents-mise/installs`, and `/usr/local/bin/<tool>` links it as before; a newer version comes with a newer coi image. Before, the build put claude at `~/.local/bin/claude`, codex at `~/.local/bin/codex`, omp at `~/.local/bin/omp` and opencode (v1) at `~/.opencode/bin/opencode` (each only when the tool was in `[container.build] agents`); a newer build puts none of them there. A script, alias or `[tool] binary` naming one of those old paths must use `/usr/local/bin/<tool>` to get the tool the image installs; it works in both the old and the new image. The image turns off Claude Code's auto-updater (`DISABLE_AUTOUPDATER` in `/etc/claude-code/managed-settings.d/coi.json`), so claude does not update itself. `claude update` still installs the latest release into `~/.local/bin`, but coi starts the pinned claude (unless `[tool] binary` names another executable), so a `[tool] pre_launch = ["claude update"]` no longer changes the claude coi starts. `codex update` fails, and `opencode upgrade` (v1) asks whether to install anyway. The image also installs a pinned OpenCode v2; `opencode2 upgrade` still installs the newest 2.x. Takes effect in containers created from an image built after the update (`coi build --force`). See [Supported Tools - Keeping Tools Up to Date](Supported-Tools#keeping-tools-up-to-date).
- **Docker starts on demand in images built by `coi build`** - `docker.service` and `containerd.service` are disabled and `docker.socket` stays enabled, so the first `docker` command starts dockerd; before, both daemons started at every boot. Docker containers with `--restart always` or `unless-stopped` no longer come back when a persistent coi container restarts, and containerd is not running for `ctr` or `nerdctl`, until a `docker` command starts the daemons; run `sudo systemctl enable docker.service containerd.service` in a persistent container to start them at every boot again. Takes effect in an image rebuilt with `coi build --force`. See [FAQ - Can I Use Docker and Docker Compose Inside Coi?](FAQ-Setup-and-Operation#can-i-use-docker-and-docker-compose-inside-coi).

## Breaking: Config and Profiles

- **coi skips a `.coi` in the current directory owned by neither the current user nor root** - before, coi loaded `<cwd>/.coi/config.toml` and `<cwd>/.coi/profiles` whoever owned them (sanitized as untrusted), so running coi in a shared directory such as `/tmp` loaded another user's config. Now coi skips such a `.coi` (directory, file or symlink) - its `config.toml`, its `profiles/` and its `[container] alias` - and prints one warning naming its path and owner. The check also covers the `.coi` of a `-w <dir>` or alias workspace: its `config.toml` is not applied. When `$COI_CONFIG` names a file directly inside it, coi still loads that file and the profiles next to it, as trusted. A deprecated `<cwd>/.coi.toml` owned by neither the current user nor root is now skipped with such a warning too: before, it stopped almost every coi command in that directory with the move-your-config error, which the caller cannot act on for another user's file; one owned by the current user or root still stops coi with the migration instructions. When `$COI_CONFIG` names a `.coi.toml` owned by neither the current user nor root, coi prints no warning and loads it as trusted. See [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration).
- **The launch auto-build builds a custom image from the profile's own `[container.build]`** - before, answering `y` at `Build it now?` in `coi shell` or `coi run` built a profile's custom image from the profile merged over `~/.coi/config.toml`, so a top-level `base`, `script`, `commands` or `compression` applied, and a profile without its own `[container.build]` used the top-level one; a `~/.coi/profiles/default` built a custom image set in the config from its own `[container.build]`, and without one a bare `coi build` failed and `coi build --all` skipped the image. Now a custom image is built from the selected profile's own `[container.build]`, and when no profile is selected - or the profile comes only from `[defaults] profile` and sets no image - from the `[container.build]` of the top-level or project config. A selected profile without its own `[container.build]` fails with `cannot auto-build ...`: add a `script` or `commands` to the profile's `[container.build]`. See [Image Management - Build Configuration in Project Config](Image-Management#build-configuration-in-project-config).
- **A repo's `allowed_domains` needs `coi trust`** - `.coi/config.toml` or a profile under `.coi/profiles/` could replace your `allowed_domains` with its own list, name an address of the host in it, or turn `allowlist` into `restricted` and reach every public host, all without a warning. Its `allowed_domains` is now ignored, with a warning, until you approve it with `coi trust` (`coi trust --profile <name>` for a profile); its `mode = "restricted"` no longer applies over an allowlist, and its `refresh_interval_minutes` and `use_sudo` are ignored, as `allowed_ports` and `dns_servers` already were. `coi trust` prints every entry and marks host addresses, private ranges and ranges wider than a /16; the approved list is added to yours, never replacing it, and any change to it needs approval again. See [Network Isolation - Project Network Settings](Network-Isolation#project-network-settings).
- **A project config or project profile can only tighten `[monitoring]` and `[limits.runtime]`** - `.coi/config.toml` or a profile under `.coi/profiles/` could set `[monitoring] enabled = false`, switch off the auto-responses, the forensic copy, DNS-query logging or the nft monitor, pick a milder `reverse_shell_one_liners` mode, raise the alert thresholds, disable `process_spawn_rate_threshold`, lower `rejected_burst_window_sec` or `[monitoring.nft] rate_limit_per_second`, shorten `audit_log_retention_days`, point `[monitoring.nft] lima_host` at a host of its choice, lengthen `max_duration`, switch off `auto_stop`, lengthen `stop_idle_wait` or `stop_idle_max_wait`, raise `max_processes` or set `restart_on_max_duration = true`, also under `--profile hardened` when the workspace was named with `-w` or an alias. `.coi/config.toml` alone could point `[detection] gtfobins_dir` or `sigma_dir` at rule directories of its choice (a profile has no `[detection]` section) or make an alert threshold negative to switch a detector off (a profile's schema accepts only 0 or more). Each such value is now ignored with a warning naming the file; a stricter value still applies (a lower threshold, a shorter `max_duration`, a lower `max_processes`), and the `[detection]` directories are honored from your own config only. `[monitoring] poll_interval_sec` is set by your own config only: any value different from the interval in force is ignored with a warning, a stricter one too; an equal value applies. Put weaker values in `~/.coi/config.toml`, `$COI_CONFIG` or a profile under `~/.coi/profiles/`. See [Configuration - What You Can Set In `.coi/config.toml`](Configuration#what-you-can-set-in-coiconfigtoml).
- **A declared tool's args keys refuse a placeholder they do not expand** - `launch_args`, `resume_args` and `continue_args` in a `tool.toml` accepted `{workspace}`, `{prompt_file}` and `{session_id}` wherever they were written: only `launch_args` and `resume_args` expanded `{session_id}`, every other occurrence went to the tool literally (or, for `{session_id}` in `continue_args`, as an empty string). coi now refuses the `tool.toml` at load, exit `5`, with an error naming the key and where the placeholder expands. See [Adding New Tools - Declaring a Tool](Adding-New-Tools#declaring-a-tool).
- **A declared tool's `config_dir` and `config_files` entries are limited to shell-safe characters** - a `config_dir` or `config_files` entry in `tool.toml` may now contain only letters, digits and `._/@+,=:-` (`memory_paths` already had that limit); before, any relative path was accepted and its characters went unquoted into the shell commands coi runs in the container to check the tool's config and to clear its memory. coi now refuses the `tool.toml` with `config_dir value "<dir>" must be letters, digits or ._/@+,=:- (no whitespace, quotes, globs or $)`, and the same for `config_files`. See [Adding New Tools - Declaring a Tool](Adding-New-Tools#declaring-a-tool).
- **An explicit `--profile` now re-applies its `[monitoring]` and `[limits.runtime]` over a workspace config** - before, with `--profile <name>`, the workspace's `.coi/config.toml` won for the profile's `[monitoring]` and `[limits.runtime]` settings whenever it was overlaid after the profile: a `-w <dir>` to another directory, or any alias launch (an alias overlaid its workspace's config even for the current directory). Now coi re-applies the profile's values for those two sections after that overlay, so they win, also over a stricter project value; a project profile (under the current directory's `.coi/profiles/`) can only tighten them with the values it sets itself; values it inherits from `hardened` or a profile of your own win like any profile. The built-in `default` profile is a copy of your own config made before that project config, so it re-applies neither section; a profile that inherits from it re-applies its own `[monitoring]` but not its `[limits.runtime]`. Started from the workspace itself without an alias, the profile already won. See [Configuration - Configuration Hierarchy](Configuration#configuration-hierarchy).

## Breaking: Security Monitor

- **A forensic copy of a persistent container is not persistent** - a forensic copy (`[monitoring] forensics_on_kill`) of a container marked persistent used to inherit `user.coi.persistent=true`, so `coi clean` kept it unless `--include-persistent`; the copy is now created with `user.coi.persistent=false`, so `coi clean` deletes it like any other stopped container (`[clean] stopped_older_than` still applies). The original container keeps its own persistence key. A persistent container is paused instead of killed, so a copy of one is only made when the check before the kill does not see the container as persistent - because the persistence key cannot be read or is not set to `true`, or the container was marked persistent after the check. See [Security Monitoring - Preserving a Killed Container for Forensics](Security-Monitoring#preserving-a-killed-container-for-forensics-forensics_on_kill).
- **The monitor does not raise large read and write threats for a session's start-up I/O burst** - before, a session's start-up I/O was counted from the monitor's first interval and could auto-pause a benign session with a HIGH "Large container I/O read detected"; now large read and write threats are not raised from the monitor's first sample until the first poll interval under every I/O threshold, at most 30 seconds. A session opens the window when a tool starts right after the monitor: `coi shell`, `coi run --prompt` and the supervisor that keeps monitoring after `coi shell` returns; a `coi run` command without `--prompt` is checked from its first poll interval. `coi monitor` opens the window at its first sample whatever the container runs. I/O still over the thresholds when the window closes is reported then; I/O that ends inside the window is not reported. No setting changes the window and the other checks (network, processes, /tmp) run from the first poll interval. See [Security Monitoring - Filesystem Threats](Security-Monitoring#filesystem-threats).
- **The `hardened` profile plants decoy credential files in the container's home** - a session with `--profile hardened`, or a profile that inherits it, now finds `~/password.txt`, `~/.aws/credentials.bak` and `~/.ssh/id_rsa_prod` with fake credentials in the home (`[monitoring] canary_files = true`); before, coi wrote no such files. To turn it off, use a profile of your own under `~/.coi/profiles` with `inherits = "hardened"` and `canary_files = false` under `[monitoring]`. See [Security Monitoring - Decoy Credential Files](Security-Monitoring#decoy-credential-files-canary_files).
- **Reported container disk I/O counts once on a stacked storage pool** - on a loop- or dm-backed pool, coi reported the same rootfs I/O once per layer: a 30 MB read through a loop over a dm spanning two disks reported 90 MB. `coi monitor` then raised a false HIGH "Large container I/O read detected" (and could auto-pause the container) at a third of the real rate, and `coi top` showed the inflated rates. Both now count I/O through a loop, dm or md stack once, so they report lower values there. Some I/O still counts more than once, for example I/O on a device whose sysfs does not say which devices are under it (that I/O counts on top of the rest of its stack), writes to a RAID1 mirror (once per disk), writes to an LVM raid0, raid10 or mirror volume with three or more images, and writes through dm-crypt with `no_write_workqueue`. Separate I/O on two layers of one stack, such as a loop device and the disk below it, can count as one, so a total can also be too low. If you raised `[monitoring] file_read_threshold_mb` or `file_read_rate_mb_per_sec` to get past the inflated numbers, lower them again: they set the write thresholds too, which have no key of their own. See [Security Monitoring - Filesystem Threats](Security-Monitoring#filesystem-threats).

## Breaking: Containers and Protected Paths

- **Claude Code hook scripts (`.claude/hooks`) are read-only in the container when present** - a `.claude/hooks` directory that exists at session start can no longer be edited from inside the container, and in-container `git checkout` or `git pull` cannot update a tracked file in it: change it on the host after the session stops, or opt out with `writable_paths = [".claude/hooks"]` in trusted-scope config. An absent `.claude/hooks` is not created, so the container can still create it. See [Security Best Practices - Default Protected Paths](Security-Best-Practices#default-protected-paths).

## Breaking: Audit Log

- **Audit logs are one file per UTC day** - the security monitor, the nft monitor and policy records now append to `~/.coi/audit/<container>.<YYYY-MM-DD>.jsonl` (and `<container>-nft.<YYYY-MM-DD>.jsonl`) instead of the single `~/.coi/audit/<container>.jsonl`. Retention now deletes whole day files older than `[monitoring] audit_log_retention_days`, so an entry can live up to one day past the retention. An existing `<container>.jsonl` is never written again but stays readable: `coi audit` prints it before the day files and `coi clean` still prunes its aged entries. Scripts that read the old path must switch to the day files; `coi audit --file <path>` now reads exactly one file. See [Audit Log](Audit-Log).

# Upgrading to 0.20

0.20.0 changes how `coi build` builds `coi-default`, moves the user config to a per-user directory when `$HOME` is unset, and changes output that scripts may read: `coi list --format json` keys, `coi run` warnings, `coi container exists` and `coi container running` exit codes, and the `coi shell` grants report. `[monitoring] audit_log_retention_days` now prunes the audit log. Check any script that reads these outputs.

```bash
coi update          # get the 0.20.0 binary
coi version         # confirm 0.20.0
```

## Breaking: Commands

- **`coi list --format json` saved sessions use snake_case keys** - the `saved_sessions` entries use the keys `id`, `saved_at` and `workspace` instead of `ID`, `SavedAt` and `Workspace`; scripts that read the old keys must change. See [Container Operations - List Containers](Container-Operations#list-containers).
- **`coi container exists` and `coi container running` exit `3` when the Incus check fails** - `1` now always means "no". See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **`coi run` warns about untrusted project config in one line per item** - the same warnings as `coi shell`, instead of a four-line `WARNING:` block or a count of dropped credential entries: `Warning: ignoring untrusted mount from <config>: <host> -> <container> (...)`, in the same form for sockets and credential entries, and `Warning: ignoring untrusted <port> from <config> (...)` for ports. On a reused persistent container, dropped mounts give one line instead: `Warning: <N> untrusted mount(s) remain attached from when this container was created; ...`. Scripts that match the old texts must match the new ones. See [Out-of-Workspace Mounts From a Project Config Now Need `coi trust`](#1-out-of-workspace-mounts-from-a-project-config-now-need-coi-trust).
- **`coi shell --background` refuses an environment variable name that is not a shell name** - as `coi shell` without `--background` does; rename e.g. `MY-VAR` to `MY_VAR`. See [Configuration - Full Config Reference](Configuration#full-config-reference).
- **Forwarded sockets count as private data in the `coi shell` grants report** - a forwarded SSH agent or `[[sockets]]` entry with public egress now gives a `Risk` row and a `sockets` `exfiltration_risk` item. See [Container Lifecycle and Sessions - Effective Grants at Startup](Container-Lifecycle-and-Sessions#effective-grants-at-startup).
- **`coi build` builds `coi-default` from the profile applied over `~/.coi/config.toml`, and `--all` builds it once** - a profile without its own `[container.build]` now inherits the top-level build settings. `coi build --all` ignores `--profile`, builds `coi-default` once from `[defaults] profile` (or the top-level config) and each custom alias once, and warns when two profiles set different builds for one alias. See [Image Management - Workflow 2: Profile with Build Script](Image-Management#workflow-2-profile-with-build-script).

## Breaking: Tools in the Image

- **`opencode2 upgrade` refuses OpenCode versions before 2.2.0** - it installs from OpenCode's GitHub releases, which start at 2.2.0, and exits `2` for an older version. Takes effect in containers created from an image built after the update (`coi build --force`). See [Supported Tools - opencode2](Supported-Tools#opencode2-opencode-v2).

## Breaking: Config and Profiles

- **Without `$HOME`, the user config, profiles, `aliases.json` and immutable-lock manifests are in a per-user directory** - they were read from `/tmp/.coi`, a directory any user on the host can create, so a `/tmp/.coi/config.toml` written by another user was loaded as yours. They now live in `$XDG_RUNTIME_DIR/coi` when `$XDG_RUNTIME_DIR` is an absolute path, else in `/tmp/coi-<uid>` (created with mode `0700`). Move your `config.toml`, `profiles/` and `aliases.json` from `/tmp/.coi` to that directory; coi does not read `/tmp/.coi`. While that directory cannot be created or checked, or an existing one is not a directory, belongs to another user or is group or world writable, coi prints `WARNING: user config and profiles not loaded: <reason>` on stderr and loads no user config and no user profiles. A path locked under a manifest in `/tmp/.coi/immutable-locks` stays immutable until you run `sudo chattr -R -i <path>` on it. See [Configuration - Without `$HOME`](Configuration#without-home).

## Breaking: Security Monitor and Audit Log

- **The network monitor checks a logged packet once, not once per log line** - a forwarded DNS query counted 2 or 3 times toward `dns_query_threshold` and could write duplicate threats. A threshold raised to allow for that can be lowered. See [Security Monitoring - Network-Level Threats](Security-Monitoring#network-level-threats-nftables).
- **`[monitoring] audit_log_retention_days` prunes the audit log** - entries older than N days (default 30) are removed by the monitor and `coi clean`; `0` keeps everything. Before, the key was ignored and the logs grew forever. See [Audit Log - Retention and Pruning](Audit-Log#retention-and-pruning).

# Upgrading to 0.19

0.19.0 makes usage errors exit `2`, gives the default profile CPU, memory and process limits, keeps stopped persistent containers out of `coi clean`, refuses to start `open` mode when it cannot block the cloud metadata endpoint, and widens what the security monitor flags and what coi mounts read-only. Check any script that tests coi's exit codes or reads `coi container exec --capture` output.

```bash
coi update          # get the 0.19.0 binary
coi version         # confirm 0.19.0
```

## Breaking: Commands

- **Usage errors exit `2`** - a wrong number of arguments, an extra positional argument (now rejected by every command instead of ignored), an unknown flag, an unknown command and a mistyped subcommand (which printed help and exited `0`) all exit `2`. A flag value of the wrong type still exits `1`. `coi kill`, `coi persist` and `coi shutdown` still take any number of names. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **A config load error prints only the error** - a config file that fails to load no longer prints the command's usage text before the `Error:` line; the exit code is still `5`. See [Container Operations - Exit Codes](Container-Operations#exit-codes).
- **`coi run` exits `124` when `max_duration` stops the container** - as `timeout(1)` does, whatever the command returned, and says so on stderr: `Command stopped: max_duration reached` (`Agent stopped: max_duration reached` with `--prompt`, `--prompt-file` or `--prompt-name`). See [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop).
- **`coi clean` keeps stopped persistent containers** - also with `--force`, `--all` and `--pools`; add `--include-persistent` to delete them. See [Container Operations - Clean Up](Container-Operations#clean-up).
- **`coi container exec --capture` reports the command's real stderr** - in `json` format the `stderr` field held the error text instead of the command's own output: `exit status N`, plus `: ` and the command's stderr when it wrote any, or coi's own message when coi cannot read the exit code. That text is now in a new `error` field. See [Container Operations - Execute Commands](Container-Operations#execute-commands).
- **Environment values are no longer on the host `incus` command line** - `coi shell`, `coi run` and `coi container exec` passed them as `--env KEY=VALUE`, readable by any host user with `ps`; they now go over stdin or a private temp file. A variable name that is not a shell name (e.g. `MY-VAR`) now fails, and an exec with variables needs `sh` in the image. See [Container Operations - Execute Commands](Container-Operations#execute-commands).
- **`coi tool spec` gives Claude the system prompt as `--append-system-prompt-file <file>`** - the previous `--append-system-prompt "$(cat …)"` failed at 128 KiB. See [Headless Orchestration - Flags](Headless-Orchestration#flags).

## Breaking: Config and Profiles

- **Default CPU, memory and process limits** - the default profile sets `[limits.cpu] allowance = "50%"`, `[limits.memory] limit = "80%"` (soft) and `[limits.runtime] max_processes = 10000`. A persistent container gets them on its next `coi shell` or `coi run`. Set `"100%"`, `"100%"` and `0` to lift them. See [Resource and Time Limits - When Limits Apply](Resource-and-Time-Limits#when-limits-apply).
- **A project profile cannot use a built-in profile's name, and `context` in a project profile is ignored** - rename a project profile named `default` or `hardened`; put `context` in a profile under `~/.coi/profiles`. See [Profiles - Directory Structure](Profiles#directory-structure) and [Profiles - Context Files](Profiles#context-files).

## Breaking: Network Isolation

- **`open` mode fails to start when it cannot block the cloud metadata endpoint** - `coi shell`, `coi run`, `coi container start` and `coi container launch` ran with 169.254.0.0/16 reachable when nft was unusable. Fix nft (`coi health --fix`) or set `[network] block_metadata_endpoint = false`. See [Network Isolation - Open Mode](Network-Isolation#open-mode).
- **`coi container launch` and `coi container start` set eth0 anti-spoofing on coi containers** - `coi container launch` sets the three `eth0` keys (`security.ipv4_filtering`, `security.mac_filtering`, `security.port_isolation`) before the first boot, as `coi shell` does, and fails in `restricted` and `allowlist` mode when they cannot be set (`open` mode warns). `coi container start` sets them only on a stopped container in those two modes, and refuses a running or frozen one that lacks them. When those keys are set, an `open`-mode container they launch does not reach a same-bridge container that also has `security.port_isolation`; a same-bridge container without the key still reaches it and is reached by it, for example a container coi did not create or a coi container whose keys were never set. See [Stricter IPv6 / Boot-Time Network Enforcement](#6-stricter-ipv6--boot-time-network-enforcement) for what those keys block.

## Breaking: Security Monitor

- **`[monitoring] auto_kill_on_critical` pauses a container the check sees as persistent instead of deleting it** - `coi list` shows `Reason: monitor:<threat>`; then `coi unfreeze` or `coi kill` it. Non-persistent containers are still deleted. See [Security Monitoring - Automated Response](Security-Monitoring#automated-response).
- **The monitor flags writes to tool credential files in root's home** - a HIGH threat that pauses the session (if `auto_pause_on_high` is enabled), as in the `code` user's home; a `sudo <tool> login` now pauses too. See [Security Monitoring - Sensitive File Access](Security-Monitoring#sensitive-file-access).
- **`coi monitor` checks connections with the session's `[network]` and `[monitoring]` settings** - not the current directory's, so it flags and permits what the session monitor does. See [Security Monitoring - Network-Level Threats](Security-Monitoring#network-level-threats-nftables).

## Breaking: Containers and Protected Paths

- **A persistent container does not start when a `[[mounts]]` source now resolves elsewhere** - point the path back or re-create the container. See [Configuration - Mounting Additional Files](Configuration#mounting-additional-files).
- **Host tool configs that host tools run or load without a prompt are read-only in the container when present** - edit them on the host, or opt out with `writable_paths`. See [Security Best Practices - Default Protected Paths](Security-Best-Practices#default-protected-paths) for the paths (the rows from `.pre-commit-config.yaml` on).

## Breaking: Audit Log

- **The audit log holds policy records, also without monitoring** - filter threat events with `.category != "policy"`. See [Audit Log - Policy Decision Records](Audit-Log#policy-decision-records).

# Upgrading to 0.18

0.18.0 makes config files strict, renames the tmux setting, changes what the security monitor flags and checks the NIC anti-spoofing of reused persistent containers. Fix your config files first: coi no longer loads a file with an unknown or removed key.

```bash
coi update          # get the 0.18.0 binary
coi version         # confirm 0.18.0
coi build --force   # rebuild the image (needed for the /tmp size limit)
```

## Breaking: Config

- **Config files refuse unknown keys** - `~/.coi/config.toml`, `$COI_CONFIG` and a project `.coi/config.toml` fail to load and name each unknown key, as profiles already did. Removed sections fail too: delete `[network.logging]`. See [Configuration](Configuration).
- **`[shell] use_tmux` is renamed to `[shell.tmux] enabled`** - the old key fails to load:

  ```toml
  # Before
  [shell]
  use_tmux = false

  # After
  [shell.tmux]
  enabled = false
  ```

- **Removed config-shaped flags fail as plain unknown flags** - `--tmux`, `--tool`, `--image`, `--persistent`, `coi build --compression` and `coi shutdown --timeout` no longer print a migration hint. For their config replacements, see [Config-Shaped CLI Flags Were Removed](#1-config-shaped-cli-flags-were-removed); `--tmux` maps to `[shell.tmux] enabled`.

## Breaking: Commands

- **`coi list` rejects positional arguments** - `coi list foo` exits `2` instead of ignoring `foo`. Filter with `--running`, `--stopped` or `--status`. See [Container Operations - List Containers](Container-Operations#list-containers).

## Breaking: Network Isolation

- **`restricted` and `allowlist` modes need NIC anti-spoofing on `eth0`, also on a reused persistent container** - the egress rules depend on the three `eth0` keys (`security.ipv4_filtering`, `security.mac_filtering`, `security.port_isolation`). coi sets the missing keys when `coi shell` or `coi run` restarts a stopped container, and refuses to start when it cannot (for example on a macvlan or unmanaged `eth0`): use a bridged `eth0` or `network.mode = "open"`. It also refuses a running container, or one named with `--container`, that lacks them. `open` mode still only warns. See [Stricter IPv6 / Boot-Time Network Enforcement](#6-stricter-ipv6--boot-time-network-enforcement) for what the keys block.
  - Running container: stop it with `coi container stop <name>`, then run `coi shell` or `coi run` again.
  - `--container`: stop the container, then set the keys yourself, or run without `--container`. For an `eth0` inherited from a profile: `incus config device override <name> eth0 security.ipv4_filtering=true security.mac_filtering=true security.port_isolation=true`. For an `eth0` already defined on the container: `incus config device set <name> eth0 security.ipv4_filtering=true security.mac_filtering=true security.port_isolation=true`.

## Breaking: Security Monitor

- **In `restricted` and `allowlist` mode, a connection attempt the firewall rejects is a WARNING, not a HIGH threat** - it no longer pauses the container. This covers the checks for a private address, an address outside the allowlist and a suspicious port; the CRITICAL checks (such as the metadata endpoint) are not affected. When coi cannot get the container's IP address, rejected attempts stay HIGH. Rejected attempts to `[monitoring] rejected_burst_threshold` (default 10) distinct destinations within `rejected_burst_window_sec` (default 60) seconds are HIGH. See [Security Monitoring - Network-Level Threats](Security-Monitoring#network-level-threats-nftables).
- **Writes to persistence and credential files are flagged** - the `~/.ssh/authorized_keys`, `~/.bashrc`, `~/.profile` or user crontab of the container's `code` user (`code` by default, set by `[incus] code_user`), or a tool credential file coi copies into that home. A write is HIGH and, with the default `[monitoring] auto_pause_on_high = true`, pauses the session; run `coi unfreeze` to continue. See [Security Monitoring - Sensitive File Access](Security-Monitoring#sensitive-file-access).

## Notes

- **Right-click no longer opens tmux's menu** - a right-click goes to the program in the pane, Shift+right-click reaches the terminal's menu, and the wheel still scrolls. Set `[shell.tmux] right_click_menu = true` to keep tmux's menu. A persistent container that already ran a 0.18.0 session gets the menu back only after its tmux server restarts: stop it with `coi container stop <name>` and start a new session.
- **The `hardened` profile uses `allowlist` network mode** - with a default host list; `coi profile info hardened` shows it. See [Profiles - Built-in `hardened` Profile](Profiles#built-in-hardened-profile-safe-open-for-untrusted-repos).
- **`/tmp` files are no longer removed after one hour unused** - `[limits.disk] tmp_max_age` (default `"7d"`) and `tmp_max_size` (default `"4GiB"`) replace that rule; `"0"` turns a limit off. The size limit needs an image rebuilt with `coi build --force`; a persistent container keeps its image until it is recreated. See [Resource and Time Limits - `/tmp` Cleanup](Resource-and-Time-Limits#tmp-cleanup-tmp_max_age-tmp_max_size).
- **Session start fails when Incus cannot mount an existing protected path read-only** - `coi shell` and `coi run` stop with an error instead of continuing without that path protected. See [Security Best Practices - How It Works](Security-Best-Practices#how-it-works).
- **`coi container exec --capture` keeps the command's exit code** - an Incus error no longer collapses it to `1` or prefixes the JSON `stderr`. See [Container Operations - Execute Commands](Container-Operations#execute-commands).

# Upgrading to 0.17

0.17.0 changes network isolation and what the security monitor flags, reuses persistent containers by default and builds the image from Ubuntu 26.04 LTS by default. The image changes reach only images built with 0.17.0.

```bash
coi update          # get the 0.17.0 binary
coi version         # confirm 0.17.0
coi build --force   # rebuild the image (default base Ubuntu 26.04, no snapd)
```

## Breaking: Network Isolation

- **`open` mode blocks the cloud metadata endpoint** - 169.254.0.0/16 is rejected by default. Set `[network] block_metadata_endpoint = false` to reach it. See [Network Isolation - Open Mode](Network-Isolation#open-mode).
- **`restricted` and `allowlist` modes block Tailscale and CGNAT addresses** - `100.64.0.0/10` is treated as a private network. To reach a peer, use `[[network.hosts]]` or `[network] allow_local_network_access = true`. See [Static Host Entries - Mode-Aware Reachability](Static-Host-Entries#mode-aware-reachability).

## Breaking: Security Monitor

- **LAN connections are flagged in `restricted` mode** - as they already were in `allowlist` mode. Destinations the firewall allows are not flagged. See [Security Monitoring - Network-Level Threats](Security-Monitoring#network-level-threats-nftables).
- **LAN connections are no longer flagged in `open` mode** - use `restricted` or `allowlist` mode to have them detected. See [Security Monitoring - Network-Level Threats](Security-Monitoring#network-level-threats-nftables).
- **I/O alerts count workspace I/O where possible** - installing packages or pulling images no longer counts as a large workspace read. Where coi cannot tell the two apart, the alert says "container I/O". See [Security Monitoring - Filesystem Threats](Security-Monitoring#filesystem-threats).

## Breaking: Containers and the Image

- **Persistent containers are reused when config does not say otherwise** - a container made persistent (for example with `coi persist`) is restarted and kept instead of being replaced. Set `[container] persistent = false` for the old behavior. See [Container Lifecycle and Sessions - Slot Allocation](Container-Lifecycle-and-Sessions#slot-allocation).
- **Restarting a persistent container applies the current `[limits]`** - limits set by hand with `incus config` are replaced. Move them into `[limits]`. See [Resource and Time Limits - When Limits Apply](Resource-and-Time-Limits#when-limits-apply).
- **`coi build` uses Ubuntu 26.04 LTS** - an existing image keeps its base until rebuilt. To stay on 24.04, set `[container.build] base = "ubuntu:24.04"`. See [Image Management - Base Image](Image-Management#base-image).
- **The image no longer includes snapd** - takes effect after `coi build --force`. See [Image Management - No snapd in the Image](Image-Management#no-snapd-in-the-image).

## Breaking: Commands and Config

- **`coi kill`, `coi shutdown` and `coi attach` reject arguments they used to ignore** - each of these exits `2` before it touches a container: `coi kill --slot` and `coi shutdown --slot` (the flag was ignored), `coi kill --all <name>` and `coi shutdown --all <name>` (the names were ignored and every container was killed or shut down), and `coi attach <name> --slot N` (the name was ignored). To target a slot, use `<alias>-<N>` or the container name. See [Container Operations - Kill Containers](Container-Operations#kill-containers).
- **An alias ending in `-<N>` means the alias** - `app-2` is no longer read as slot 2 of `app` when an alias with that full name exists. See [Container Lifecycle and Sessions - Aliases and Slots](Container-Lifecycle-and-Sessions#aliases-and-slots).
- **`coi run` passes everything after the command to the command** - put coi flags before the command. See [Container Operations - Running Sessions Non-Interactively](Container-Operations#running-sessions-non-interactively-coi-run).
- **`coi clean --orphans` removes a leftover network interface only when coi created it** - remove older leftovers with `sudo ip link delete <veth>`. See [Troubleshooting - Leftover Veth Interfaces Not Removed](Troubleshooting#leftover-veth-interfaces-not-removed).
- **`coi file pull` refuses symlinks on every Incus version** - pull the target path instead. See [File Transfer - Pull Files from Container](File-Transfer#pull-files-from-container).
- **An invalid `[ports]` section in a config file is an error** - config files get the same checks as profiles. See [Port Publishing - Troubleshooting](Port-Publishing#troubleshooting).

# Upgrading to 0.16

0.16.0 changes the default image: it installs OpenCode v2 (`opencode2`) instead of OpenCode v1 (`opencode`). This reaches only images built with 0.16.0.

```bash
coi update          # get the 0.16.0 binary
coi version         # confirm 0.16.0
coi build --force   # rebuild the image
```

## Breaking: The Image Ships opencode2 Instead of opencode

The default `[container.build] agents` set is now `claude`, `opencode2`, `pi`. To keep using OpenCode v1 (`[tool] name = "opencode"`), add `"opencode"` to `agents` before you rebuild:

```toml
[container.build]
agents = ["claude", "opencode2", "pi", "opencode"]
```

To move to v2, set `[tool] name = "opencode2"`. See [Supported Tools - opencode2](Supported-Tools#opencode2-opencode-v2).

## Other Breaking Changes

- **`default` and `hardened` profiles can't be deleted** - `coi profile delete` refuses both names. See [Profiles - Delete a Profile](Profiles#delete-a-profile).
- **`coi file push -r` no longer merges into an existing directory** - it follows the same destination rules as `coi file pull`. See [File Transfer](File-Transfer#push-files-to-container).
- **Project config can't forward host secrets** - `forward_env` and `[ssh] forward_agent = true` in a repo's `.coi/` config are ignored. Set them in `~/.coi/config.toml` or a profile under `~/.coi/profiles/`. See [Container Lifecycle and Sessions - Environment Variable Forwarding](Container-Lifecycle-and-Sessions#environment-variable-forwarding).

## Notes

- **opencode data moves out of the workspace** - opencode's session data is now stored on the host under `~/.coi/tool-data/<tool>/`. Data an older coi kept in the workspace (`.local/share/opencode/`, `.local/state/opencode/`) is moved once, to the first of opencode or opencode2 that runs on that workspace. If the move fails, coi warns and the data stays in the workspace. See [Supported Tools - opencode](Supported-Tools#opencode).
- **Recover opencode v1 history that opencode2 took** - if opencode2 runs first on a workspace, it takes that data and opencode starts with no sessions. 0.17.0 moves the data to opencode only, so opencode2 never takes it ([coi #947](https://github.com/coipond/coi/pull/947)). If opencode2 on 0.16.0 already took it, the v1 sessions are in `~/.coi/tool-data/opencode2/<workspace-hash>/share/`: stop every container on that workspace (`coi container stop <name>`) - a session that ended with `exit` can leave its container running, and a running container keeps the old directory mounted - then copy the whole directory to `~/.coi/tool-data/opencode/<workspace-hash>/share/` (same `<workspace-hash>`) to use them with opencode again. If that target already exists, move it aside first: it may hold newer opencode sessions, and the two directories can't be merged.

# Upgrading to 0.15

0.15.0 has one breaking change, in the image: the guest `apparmor.service` is masked, so the AppArmor profiles inside the container are no longer loaded. It reaches only images built with 0.15.0 (`coi build --force`); existing images keep the old behavior until rebuilt.

```bash
coi update          # get the 0.15.0 binary
coi version         # confirm 0.15.0
coi build --force   # rebuild the image to pick up the image changes
```

## Breaking: Guest AppArmor Profiles Are Not Loaded

Docker and Playwright are unaffected. On hosts that restrict unprivileged user namespaces (Ubuntu 24.04+), a non-root user inside the container can no longer use Chrome's own sandbox (use `--no-sandbox`), rootless Podman or Buildah (use `sudo`, or Docker), or Flatpak; snaps installed in the container may fail to start. See [Image Management - AppArmor Inside the Container](Image-Management#apparmor-inside-the-container). Images built with a coi release after 0.16.0 have no snapd ([No snapd in the Image](Image-Management#no-snapd-in-the-image)).

## New in 0.15 (No Action Needed)

- **A single LAN service in allowlist mode** - a [`[[network.hosts]]`](Static-Host-Entries#a-lan-service-in-allowlist-mode) entry with a private IP and `ports` is reachable on just those ports, without `[network] allow_local_network_access` opening the whole LAN. Security monitoring no longer flags or pauses on such connections.
- **`coi container start` / `launch` / `stop` manage the firewall** - launch and start apply the network isolation, stop removes the rules. See [Container Operations](Container-Operations#startstopdelete).

# Upgrading from 0.11 to 0.12

0.12.0 is additive — no breaking changes and no config migration required. Existing configs and profiles keep working as-is; everything below is opt-in.

```bash
coi update          # get the 0.12.0 binary
coi version         # confirm 0.12.0
```

## New in 0.12 (Opt-in, No Action Needed)

- **Switch AI tools in one persistent container** — point two profiles at the same `[container] session_name` (both `persistent = true`) and each re-enters that same box under its own `[tool] name`; on first switch, when the container has none of the new tool's config files yet, coi copies the login files it finds on the host. See [Running a different AI tool in the same container](Container-Lifecycle-and-Sessions#running-a-different-ai-tool-in-the-same-container).
- **Headless "fire and forget" prompt runs** — `coi run --prompt` / `--prompt-file` / `--prompt-name` runs the agent to completion on a predefined prompt and exits with its status code; register reusable prompts in a `[prompts]` table. See [Headless Orchestration](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt).
- **Config/profile symmetry** — a `[mounts]` block works in both the flat `[[mounts]]` and nested `[[mounts.default]]` form in either top-level config or a profile (copy it between them verbatim), and `env_command_timeout` is now settable at a [profile](Profiles)'s root.
- **[`coi tool spec`](Headless-Orchestration)** — print a tool's launch command + env for an external orchestrator to run (with `--continue` / `--resume-id` / `--resume-latest`).
- **[`coi top`](Resource-Usage)** — live per-container and per-process CPU / memory / disk / network usage.
- **New tools**: [Codex CLI](Supported-Tools#codex-cli) (`[tool] name = "codex"`) and [omp (Oh My Pi)](Supported-Tools#omp-oh-my-pi) (`[tool] name = "omp"`) — both opt-in at image build via `[container.build] agents`.
- **[`~/SANDBOX_CONTEXT.json`](Sandbox-Context)** — structured JSON companion to the Markdown context (`[tool] context_json = true`).
- **Egress hardening** ([Network Isolation](Network-Isolation)): per-host `ports` on [`[[network.hosts]]`](Static-Host-Entries), per-destination `:ports` in `allowed_domains`, `[network] dns_servers`, and `[network] allowed_ports`.
- **[`[git] readonly = true`](Configuration)** — lock the container's git commit identity read-only.

## Notes

- **`[tool.*]` model/effort now reaches an external `coi container exec` and reused containers (#744).** Previously a profile's `[tool.claude] model` / `effort_level` only landed in the container's `~/.claude/settings.json` (written on fresh setup only), so an orchestrator preparing a container with `coi shell --background` and then running the tool via a separate `coi container exec`, or any reused/persistent container, silently fell back to the tool's default. The resolved tool env is now persisted as container-level Incus config on every setup. No action needed — per-workflow model selection now works.
- **`[limits.disk] tmpfs_size` now actually resizes `/tmp` (#733)** — if you set it before and saw no effect, it takes effect on 0.12 (via a systemd `tmp.mount` unit). See [Resource and Time Limits](Resource-and-Time-Limits).
- **`coi shell` now honors `[container] storage_pool` (#726)** — previously only `coi run`/`coi build` did. If you configured a pool, interactive sessions now land on it (not the Incus default); no config change needed.

# Upgrading from 0.10.1 to 0.11.0

0.11.0 has one breaking change: the `model` setting moved from the config root / `[defaults]` into a `[tool.claude]` table — and, for the first time, is actually wired. Previously `model` was a Claude-specific value stranded at the config root: it was stored, merged, and printed by `coi profile`, but never reached the launched tool. It now lives alongside its sibling `effort_level` under `[tool.claude]`, and a configured value is delivered to Claude Code as the `ANTHROPIC_MODEL` env var.

```bash
coi update          # get the 0.11.0 binary
coi version         # confirm 0.11.0
```

## Action May Be Required

### Move `model` into `[tool.claude]`

If you set `model` at the config root or under `[defaults]` (in `~/.coi/config.toml`, a project `.coi/config.toml`, or a profile's `config.toml`), move it under `[tool.claude]`:

```toml
# Before (no longer honored)
[defaults]
model = "opus"

# After
[tool.claude]
model = "opus"          # alias like "opus", or a full ID like "claude-opus-4-8"
```

The old location is no longer accepted: a profile `config.toml` with a root `model` now fails schema validation, and a global `[defaults] model` fails to load as an unknown key. The value is passed through to Claude Code verbatim as `ANTHROPIC_MODEL`.

## Notes

- The default profile no longer pins a model, so if you never set one, behavior is unchanged — Claude Code uses its own default.
- Only Claude is wired to this setting; opencode is unaffected.

# Upgrading from 0.9 to 0.10

0.10 completes a single principle: the configuration hierarchy is exactly `defaults → user config ($COI_CONFIG) → project config → profile` — nothing else. All config-shaped CLI flags and both legacy env-var config layers are gone. Through 0.17, a removed flag failed with a migration hint naming the exact replacement key; from 0.18.0 it fails as an unknown flag, so use the table below to find the replacement.

```bash
coi update          # get the 0.10 binary
coi version         # confirm 0.10.x
coi health --verbose
```

## Action May Be Required

### 1. Config-Shaped CLI Flags Were Removed

| Removed flag | Config replacement (global, per-project, or per-profile) |
|--------------|----------------------------------------------------------|
| `--image` | `[container] image = "..."` |
| `--persistent` | `[container] persistent = true` |
| `--tmux` / `--tmux=false` | `[shell.tmux] enabled = true/false` |
| `--tool <name>` | `[tool] name = "..."` (a per-tool [profile](Profiles) carries the tool's whole setup) |
| `coi build --compression` | `[container.build] compression = "..."` |
| `coi shutdown --timeout` | `[container] shutdown_timeout = <seconds>` |
| `coi profile create --image/--persistent` | edit the created profile's `config.toml` (`coi profile edit <name>`); only `--inherits` still seeds the scaffold |

Only operational flags remain: `--workspace`, `--slot`, `--resume`/`--continue`, `--profile` (plus `coi shell`'s `--debug`, `--background`, `--container`). `coi image publish --compression` stays — it is raw plumbing.

### 2. Env-var Config Overrides Were Removed Entirely

`CLAUDE_ON_INCUS_IMAGE` / `_PERSISTENT` / `_SESSIONS_DIR` / `_STORAGE_DIR` and every `COI_LIMIT_*` variable are now ignored. If any live in your shell profile or CI, move them to config keys — see the table on the [Configuration](Configuration#environment-variables) page. `$COI_CONFIG` still selects the user config file; it does not configure anything itself.

### 3. The `claude-on-incus` Name Is Fully Retired

The installer and Makefile no longer create the `claude-on-incus` symlink, and the installer removes a leftover one when upgrading. An existing old symlink still executes (it identifies as `coi`), but scripts should call `coi`.

### 4. Resume Can Now Convert a Session's Persistence

Previously `coi shell --resume` inherited the resumed session's persistence unconditionally. Now an explicitly configured `[container] persistent` wins over the session metadata; when unset, the saved mode is inherited as before. If you relied on resume preserving ephemerality despite a `persistent = true` config, remove that config for the workspace.

### 5. An Explicit `--profile` Now Beats the Workspace's Project Config

`coi run/shell --profile X` re-applies the profile's `[container]` settings after the workspace overlay, so a cloned repo's `.coi/config.toml` can no longer silently override the profile you selected. A project config that enables persistence now prints a visible note.

## New in 0.10 (Opt-in, No Action Needed)

- **`coi run` workspace script** — an executable `coi-run` at the workspace root runs in the sandbox when you type `coi run` with no command; output streams live and piped stdin works.
- **`[[credentials]]`** — copy credential files (catalog bundles like `bundle = "ollama"`, or ad-hoc host/container pairs) into containers; ad-hoc entries from untrusted project configs are gated behind `coi trust`. See [Configuration](Configuration) and [Supported Tools](Supported-Tools#tool-credentials-and-third-party-providers).
- **Built-in `hardened` profile** — one-flag safe-open for untrusted repos: `coi shell --profile hardened`. See [Profiles](Profiles).
- **`[network] use_sudo = false`** — non-sudoers mode; restricted/allowlist fail closed instead of silently downgrading. See [Network Isolation](Network-Isolation#running-without-sudo-use_sudo--false).
- **`[container] shutdown_timeout` / `ready_timeout`** — graceful-shutdown and container-readiness windows as config policy.
- **`coi list --running / --stopped / --status <state>`** — status filters over the container listing.
- **`coi health` runtime proofs** — secret masking, host-credential isolation, and metadata-endpoint blocking are now verified with real probe containers.

# Upgrading from 0.8 to 0.9

0.9 is primarily a security-hardening release. Most changes are transparent after `coi update`, but a few tighten what an untrusted project config can do — if you rely on a project `.coi/config.toml` (especially one that mounts host paths or relaxes the network), read the "Action May Be Required" items below.

```bash
coi update          # get the 0.9 binary
coi version         # confirm 0.9.x
coi health --verbose
```

> **One-line summary:** a project's own `.coi/config.toml` (which a cloned repo can ship) is now treated as untrusted. It can no longer silently mount host paths outside the workspace, forward host sockets, run host commands, or weaken network isolation. Your own `~/.coi/config.toml` (and anything pointed to by `$COI_CONFIG`) is trusted and unaffected.

## Action May Be Required

### 1. Out-of-Workspace Mounts From a Project Config Now Need `coi trust`

If a project `.coi/config.toml` (or a project-scoped profile under `./.coi/profiles/`) declares a mount whose host path resolves outside the workspace, it is now ignored at launch until you approve it:

```bash
coi trust                       # approve this workspace's out-of-workspace mounts/sockets
coi trust --profile <name>      # approve the entries a profile under ./.coi/profiles declares
coi trust --list                # see what's approved
coi untrust                     # revoke this workspace's approvals
coi untrust --profile <name>    # revoke the approval of one of its profiles
```

- Approval is pinned to a fingerprint of the approved mounts/sockets — if they change, you must re-approve.
- In-workspace mounts, and all mounts from your trusted `~/.coi/config.toml` / `$COI_CONFIG`, are never gated.
- **CI / automation:** set `COI_TRUST_ALL=1` to bypass the gate (safe — only the invoking shell can set it, not a cloned repo).
- Building a config in a temp dir? Point at it with `$COI_CONFIG` (trusted); do not aim `$COI_CONFIG` at an untrusted repo's own config.

### 2. Project Config Can No Longer Weaken Network Isolation

Security-downgrading network settings in a project `.coi/config.toml` are now refused (with a warning): `[network] mode = "open"`, `block_private_networks = false`, `block_metadata_endpoint = false`, `allow_local_network_access = true`. Move them to `~/.coi/config.toml` or `$COI_CONFIG` if you genuinely want them. Strengthening values from a project config are still honored.

### 3. Workspace `.coi/` Is Read-Only Inside the Container

`<workspace>/.coi/` is now mounted read-only (and added to default `protected_paths`), so an in-container agent cannot plant a config/profile that would apply on the next launch. Nothing legitimate writes there at runtime, but if you had tooling that did, move it out.

### 4. More git Paths Protected Read-Only

`.git/config.worktree` and `.git/info/attributes` are now in the default `protected_paths` (alongside `.git/hooks`, `.git/config`, `.husky`, `.vscode`, `.coi`) to close git filter/attribute code-execution sinks. Repos that do not write these at runtime are unaffected.

### 5. Allowlist Mode Tightened to TCP/UDP + Rate-Limited ICMP

In `network.mode = "allowlist"`, egress to an allowed host is now limited to TCP/UDP plus rate-limited ICMP echo; raw-IP / other protocols fall through to deny. HTTPS/git/npm/DNS/QUIC and `ping` still work — only unusual non-TCP/UDP egress to allowed hosts is affected. `restricted` and `open` modes are unchanged.

### 6. Stricter IPv6 / Boot-Time Network Enforcement

When coi creates a container, it sets NIC anti-spoofing and port isolation on its bridged `eth0` (`security.ipv4_filtering`, `security.mac_filtering`, `security.port_isolation`). These block IPv4 source address and MAC spoofing, and `security.port_isolation` keeps the container apart from other containers on the bridge that also have it set.

In `restricted` and `allowlist` mode:

- IPv6 egress is blocked host-side, so the container cannot re-enable it with a sysctl.
- The boot-time network block fails closed.
- The egress rules also filter traffic to the host itself, including the bridge gateway.
- When coi cannot set the keys on a new container (for example on a macvlan or unmanaged `eth0`), `coi shell` and `coi run` stop with an error. Use a bridged `eth0` or `network.mode = "open"`. For a reused persistent container, see [Upgrading to 0.18](#upgrading-to-018).

A setup notices these changes if it used IPv6 egress, container-to-container or host-gateway traffic, or egress during boot before the mode's rules are in place, or if its `eth0` cannot take the keys.

In `open` mode, coi does not need the keys: when it cannot set them on a new container, it only warns.

## New in 0.9 (Opt-in, No Action Needed)

- **`[[sockets]]`** — forward arbitrary host Unix sockets into the container (credential-broker building block). See [Configuration](Configuration); gated by `coi trust`.
- **`[defaults.env_commands]`** — mint short-lived secrets by running a host command at session start and injecting its stdout as an env var. **Trusted-scope config only.** See [Configuration](Configuration).
- **`coi trust` / `coi untrust` / `coi trust --list`** — manage approvals for out-of-workspace mounts and forwarded sockets.
- **`coi audit`** — stream the structured (JSON Lines) audit log for a session. See [Audit Log](Audit-Log).
- **pi tool support** — `coi shell --tool pi` (in 0.10+ the flag is gone: set `[tool] name = "pi"` instead). See [Supported Tools](Supported-Tools).
- **Stronger monitoring** — host-side fanotify file monitoring, Sigma + runtime-loadable exec-pattern detection (`coi update patterns`), fork-bomb / spawn-rate detection, UID-namespace isolation per container.
- **`coi profile create default`** scaffolds a documented starter config.

## Notes

- The trust store lives at `~/.coi/trust.toml` and is created on first `coi trust`. Inside a container `~/.coi` is read-only, so an agent cannot forge approvals.
- No config-file format changes are required moving from 0.8 to 0.9.

## Config File Location: `.coi.toml` → `.coi/config.toml`

In earlier versions of Coi, the project config file was `.coi.toml` at the project root. This has been replaced by `.coi/config.toml` in a directory.

**Before:**

```text
your-project/
├── .coi.toml       ← old location
└── ...
```

**After:**

```text
your-project/
├── .coi/
│   └── config.toml ← new location
└── ...
```

### Migration Steps

1. Create the `.coi/` directory in your project root:

```bash
mkdir -p .coi
```

2. Move the old config file:

```bash
mv .coi.toml .coi/config.toml
```

3. Update your `.gitignore` if needed — the directory form is typically still excluded:

```gitignore
# If you were ignoring the old file, update to the directory
.coi/
```

4. Profile directories also move: `~/.coi-profiles/` → `~/.coi/profiles/` (user-level) and `.coi-profiles/` → `.coi/profiles/` (project-level). Move your profile directories accordingly.

Coi refuses to start if it detects a `.coi.toml` at the project root (even when `.coi/config.toml` also exists), until you move the file, so you will not silently lose configuration. One owned by neither the current user nor root is skipped with a warning instead, unless `$COI_CONFIG` names it, which loads it as trusted with no warning (see [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration)).

## Mount Syntax: `[[mounts]]` vs `[[mounts.default]]`

As of v0.12 both forms are accepted everywhere: flat `[[mounts]]` and nested `[[mounts.default]]` work in `~/.coi/config.toml`, `.coi/config.toml`, and a profile's `config.toml` alike, so a block can be copied between them verbatim. Before 0.12 the main config required `[[mounts.default]]` and profiles required `[[mounts]]`; the other form was silently ignored.

**Main config:**

```toml
# .coi/config.toml
[[mounts.default]]
host = "~/.claude/skills"
container = "/home/code/.claude/skills"
readonly = true
```

**Profile config:**

```toml
# .coi/profiles/rust-dev/config.toml
[[mounts]]
host = "~/.cargo"
container = "/home/code/.cargo"
```

If extra files are not appearing in the container on a pre-0.12 version, check the mount key.

## Checking Your Current Version

```bash
coi version
```

Compare against the [releases page](https://github.com/coipond/coi/releases) to identify which migrations apply to your upgrade path.

## Boolean Config Fields Now Use Pointer Semantics

**Affected versions:** All versions before this fix was introduced.

**Symptom:** Security settings like `[network] block_private_networks`, `[monitoring] auto_pause_on_high`, or `[monitoring] auto_kill_on_critical` appeared disabled even though they were set to `true` in a lower-priority config file.

**Cause:** The multi-layer config merge (global → project → profile → CLI) used plain `bool` fields. When a higher-priority config omitted a boolean field, it defaulted to `false` and silently overwrote the `true` value from a lower-priority file.

**Fix:** 13 boolean config fields were converted to pointer types (`*bool`). Omitted fields are now `nil` (no override) rather than `false`. Update Coi and verify your security settings are applied:

```bash
coi update
coi health --json
# In the monitoring_configuration check, look at auto_pause_on_high,
# auto_kill_on_critical and the other values under details
```

No config changes needed — the fix is transparent once you update the binary.

## Claude Settings.json Deep Merge

**Symptom:** `~/.claude/settings.json` was overwritten with Coi's sandbox/bypass settings after `coi shell`. Custom settings (AWS Bedrock credentials, `env` variables, `allowedTools`) were lost.

**Fix:** Coi now performs a deep merge rather than replacing the file. Existing fields are preserved; Coi only adds the sandbox permissions it needs. If your settings were already overwritten, recreate them — going forward the merge is safe.

## Docker Compose Support: Three-Step Launch

**Symptom:** `docker compose up` failed inside containers started with `coi shell`. Docker itself worked but Compose errored out.

**Cause:** A race condition where `incus launch` started the container before Docker support flags (`security.nesting`, `security.syscalls.intercept.mknod`, `security.syscalls.intercept.setxattr`) were applied.

**Fix:** Container launch now uses a three-step sequence: `incus init` → apply flags → `incus start`. Update Coi to get this fix; no config changes needed.

## Session Save: Cross-Device Link (EXDEV) Error

**Symptom:** Session save failed with an `EXDEV` (cross-device link) error when `/tmp` and the session storage directory were on different filesystems.

**Fix:** Coi now falls back to a recursive copy when `os.Rename` fails with `EXDEV`. Update Coi to get this fix.

## UID/GID Remapping for Non-Default code_uid

**Symptom:** `I have no name!` shell prompt, or `Permission denied` errors on `/home/code` files, when `code_uid` in config was set to a value other than 1000.

**Fix:** Coi now automatically remaps the container user's UID/GID during session setup when `code_uid` differs from the image default. Update Coi. If you have an existing persistent container with broken ownership, fix manually:

```bash
incus exec <container-name> -- usermod -u <your-uid> code
incus exec <container-name> -- groupmod -g <your-uid> code
incus exec <container-name> -- chown -R <your-uid>:<your-uid> /home/code
```

## See Also

- [Configuration](Configuration) - Full configuration reference with all current options
- [Profiles](Profiles) - Profile directory structure and config reference
- [System Health Check](System-Health-Check) - Verify your environment after migrating
