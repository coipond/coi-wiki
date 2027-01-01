# Resource and Time Limits

Control container resource consumption and runtime with configurable limits. All limits are set via config files or profiles.

## Configuration

Add to your `~/.coi/config.toml`:

```toml
[limits.cpu]
count = "2"              # CPU cores: "2", "0-3", "0,1,3" or "" (unlimited)
allowance = "50%"        # CPU weight "50%" (default; "100%" = Incus default) or time slice "25ms/100ms"
priority = 0             # CPU priority: 1-10 (higher = more priority); 0 = unset (Incus default 10)

[limits.memory]
limit = "2GiB"           # Memory: "512MiB", "2GiB", "50%"; default "80%", "100%" (unlimited)
enforce = "soft"         # Enforcement: "hard" or "soft"
swap = "true"            # Swap: "true", "false", or size like "1GiB"

[limits.disk]
read = "10MiB"           # Read rate in bytes/sec: "10MiB", "1000iops" or "" (unlimited)
write = "5MiB"           # Write rate in bytes/sec: "5MiB", "1000iops" or "" (unlimited)
max = ""                 # Combined I/O limit (overrides read/write)
priority = 0             # Disk priority: 1-10; 0 = unset (Incus default)
size = ""                # Rootfs quota: "" (unlimited) or "20GiB" (needs a btrfs/zfs/lvm pool)
tmpfs_size = ""          # /tmp size: "" (disk-backed, unlimited) or "4GiB" (RAM-backed, opt-in)
tmp_max_age = "7d"       # Remove /tmp files unused this long ("12h", "30d"); "0" = off
tmp_max_size = "4GiB"    # Above this, remove the least recently used /tmp files; "0" = off

[limits.runtime]
max_duration = "2h"      # Max runtime: "2h", "30m", "1h30m" or "" (unlimited)
max_processes = 10000    # Max processes: default 10000, 0 (unlimited)
auto_stop = true         # Auto-stop when max_duration reached
stop_graceful = true     # Graceful (true) vs force (false) stop
restart_on_max_duration = false  # Restart a coi shell still open in your terminal after a max_duration stop
stop_idle_wait = "0"     # Hold a coi shell's max_duration stop until no input for this long: "30s", "2m"; "0" = stop at once
stop_idle_max_wait = "15m"       # Longest stop_idle_wait holds that stop after max_duration is reached
```

All limits are configured via config files or [profiles](Profiles). There are no CLI flags for resource limits.


## What Limits Actually Do

### CPU Limits

`count` sets how many CPU cores the container can use. `"2"` means two cores total; `"0-3"` pins to specific cores; `"0,1,3"` uses three non-contiguous cores.

`allowance` sets the container's share of CPU time. A percentage is a relative CPU weight, not a cap: `"100%"` is the Incus default weight, and the default `"50%"` is half of it. While the host is idle, the container may use all the CPUs `count` gives it (every CPU when `count` is unset). The weight decides the split only while the container and host processes both want more CPU than is free: the container then gets CPU time in proportion to its weight. With the default `"50%"` and `priority` unset, the container gets half the CPU time of host processes at the default weight. `"25ms/100ms"` is a CFS quota: 25ms of CPU time per 100ms period. An empty value keeps the value of the layer below (see [Precedence](#precedence)), so it does not remove the default; for the Incus default weight, set `"100%"`.

`priority` (1-10) is a relative weight used when multiple containers compete for CPU. Higher values win more CPU time under contention. `0` (unset) leaves the Incus default of 10, the maximum, so setting a lower value deprioritizes this container relative to others.

### Memory Limits

`limit` caps memory use (e.g., `"2GiB"`). The default is `"80%"` of host memory; `"100%"` means unlimited. An empty value keeps the value of the layer below, so it does not lift the default. How strictly the limit holds depends on `enforce`:

- With `enforce = "hard"`: the container can never exceed the limit; the kernel OOM-kills the process that pushed it over. The container keeps running but the killed process is gone.
- With `enforce = "soft"` (default): above `limit` the container is throttled and its memory is reclaimed; it is not killed.

`swap` controls whether the container's processes can use swap space:

- `"true"`: the container inherits the host's swap configuration (processes can swap to disk)
- `"false"`: swap is disabled for the container; when memory runs out, the OOM killer fires immediately with no swap buffer
- A size like `"1GiB"`: sets an explicit swap limit, additive to `limit` (total virtual memory = limit + swap size)

Disabling swap (`"false"`) is useful for latency-sensitive workloads where you would rather a process be killed than allow it to degrade performance by swapping.

### Disk I/O Limits

`read` and `write` throttle I/O throughput. Size values set a bytes-per-second ceiling and are written without a `/s` suffix — `"10MiB"` means 10 MiB per second; `"10MiB/s"` is rejected by validation. `"1000iops"` sets an operations-per-second ceiling. SI units use lowercase k (`"100kB"`), IEC units uppercase K (`"100KiB"`). These are enforced by Linux cgroup blkio and apply to block device I/O (not tmpfs, which is memory-backed).

**Do not set a very low read rate**: disk limits apply to the container's root disk while it boots, so a pathological ceiling like `read = "100kB"` can starve startup past the readiness window and fail the session with "container failed to become ready" — the error names the active `[limits.disk]` values when this happens. If a slow host legitimately needs a longer boot window, raise `[container] ready_timeout` (seconds, default 30) rather than removing the limit.

### Disk Size Quota

`size` caps the container's entire root filesystem — a hard quota on how much disk the container can consume, applied to the Incus root disk device (`size=`). A value like `"20GiB"` bounds everything under `/`, including a disk-backed `/tmp`, `/home`, build artifacts, and Docker layers.

Because Incus only enforces a root-disk quota on quota-capable storage pools — btrfs, zfs, or lvm — coi checks the container's pool driver up front and refuses to launch with a clear error if `size` is set on a pool that can't enforce it (notably the `dir` driver, which silently ignores the quota). This is deliberate: a quota you believe is active but isn't is worse than none. If you hit this, either create a btrfs/zfs/lvm storage pool (`incus storage create …`) and point coi at it via `[container] storage_pool`, or remove `size`.

**`size` is the recommended way to keep `/tmp` from exhausting the container** — because `/tmp` is disk-backed by default, bounding the rootfs bounds `/tmp` too, with no RAM cost and no behavior change.

### `/tmp` Sizing (`tmpfs_size`)

`tmpfs_size` is an opt-in knob that makes `/tmp` a RAM-backed tmpfs of the given size. An empty value (default) leaves `/tmp` on the container's root filesystem — disk-backed, effectively unlimited (or bounded by `size` above). A value like `"4GiB"` mounts a RAM-backed tmpfs of that size at `/tmp` (via a systemd `tmp.mount` unit, so it also survives container reboots).

coi does not convert `/tmp` to tmpfs on its own — set `tmpfs_size` only if you specifically want a fast RAM-backed `/tmp` and understand it draws from container memory. Large build operations can fill a RAM-backed `/tmp` and cause tool freezes; see [Troubleshooting - Agent Freezes Completely Mid-Task](Troubleshooting#agent-freezes-completely-mid-task). To bound `/tmp` without moving it to RAM, prefer `size`.

Both `size` and `tmpfs_size` apply identically whether the container is launched via `coi shell` or `coi run`.

### `/tmp` Cleanup (`tmp_max_age`, `tmp_max_size`)

Two limits remove old files from `/tmp`:

- `tmp_max_age` (default `"7d"`) removes files in `/tmp` not used for that long. The value is a whole number and one unit (`s`, `m`, `min`, `h`, `d`, `w`), e.g. `"12h"` or `"30d"`.
- `tmp_max_size` (default `"4GiB"`, checked every 15 minutes) removes the least recently used files once `/tmp` holds more than that, until it holds under half of it. Files used in the last hour are kept.

`"0"` turns a limit off. Both can be set in a [profile](Profiles) and are applied at each session start; an invalid value gives a warning (`Failed to set /tmp cleanup limits`). The age limit is checked daily. To check your image, run `systemctl status coi-tmp-cleanup.timer` in the container. If the unit is not found, the image has no size limit and checks the age limit every 15 minutes; rebuild it with `coi build --force` to get both as described here. A persistent container keeps the image it was created from: after the rebuild, run `coi shutdown <container>` (for a delete-protected container, `coi container unprotect <container>` first — `coi list` shows the name; a protection key set through an Incus profile must be removed from that profile) and start a new session to recreate it from the new image (see [Running a Different AI Tool in the Same Container](Container-Lifecycle-and-Sessions#running-a-different-ai-tool-in-the-same-container) for what is kept and lost). The [sandbox context](Sandbox-Context) names each limit that is not `"0"`, so the agent keeps files it needs later out of `/tmp`. With a RAM-backed `/tmp` smaller than `tmp_max_size`, the tmpfs fills up first.

### Runtime Limits

`max_duration` stops the container after the specified time has elapsed since session start (for a session that [`restart_on_max_duration`](#restarting-a-coi-shell-session-at-max_duration) starts again, since the restart). Combine with `auto_stop = true` (the default) to get automatic cleanup. `stop_graceful = true` sends SIGTERM and waits for a clean exit; `stop_graceful = false` force-kills immediately. A `coi shell` with a positive `stop_idle_wait` holds this stop while you are using it, up to `stop_idle_max_wait` — see [Holding the Stop for an Idle Session](#holding-the-stop-for-an-idle-session).

`max_processes` caps the total number of processes (threads included) the container can spawn. Useful for preventing runaway process trees. The default is `10000`; `0` means unlimited. An explicit `max_processes = 0` in a higher trusted layer (see [Precedence](#precedence)) lifts a limit set in a lower one, for example `0` in `$COI_CONFIG` over `500` in `~/.coi/config.toml`, or in a trusted child profile over its parent. A project config or project profile cannot raise or lift the limit: a `max_processes` above the limit in force, a `0` over a limit, or a negative value is ignored with a warning; a lower value still applies. A layer that does not set `max_processes` keeps the lower layer's value. `coi profile info` shows an explicit `max_processes = 0`.

## Profile-Specific Limits

Define limits per profile (each profile is a directory under `profiles/` with its own `config.toml`):

```toml
# .coi/profiles/limited/config.toml
[container]
image = "coi-default"
persistent = false

[limits.cpu]
count = "2"
allowance = "50%"

[limits.memory]
limit = "2GiB"

[limits.runtime]
max_duration = "2h"
auto_stop = true
```

Use with: `coi shell --profile limited`

## Time Limits and Auto-Stop

When `max_duration` is set and `auto_stop = true`:

- Container automatically stops after the specified duration (a `coi shell` with a positive `stop_idle_wait` holds this stop while you are using it, up to `stop_idle_max_wait` — see [Holding the Stop for an Idle Session](#holding-the-stop-for-an-idle-session))
- Graceful stop preserves session data
- Force stop (`stop_graceful = false`) terminates immediately
- Useful for preventing runaway sessions or managing costs

After the stop, coi records the stop reason `max_duration` on a container that is not ephemeral (an ephemeral one is deleted on the stop), and a `coi shell` or `coi run` session that reuses the container clears it (see [Container Operations - Stop and Freeze Reason](Container-Operations#stop-and-freeze-reason)).

`coi run` prints on stderr (its stdout is unchanged):

- when the run starts: `[limits] Container will auto-stop after <duration>`, or with `auto_stop = false`: `[limits] Runtime limit is <duration>; auto_stop is disabled, the container will not be stopped`;
- when the limit is reached: `[limits] Runtime limit reached (<duration>), stopping container gracefully...` (or `forcefully`), then `[limits] Container stopped due to runtime limit` once the container is stopped. If the stop fails, coi prints an error line instead, for example `[limits] Container still running after stop attempts; runtime limit may not be enforced`. With `auto_stop = false`: `[limits] Runtime limit reached (<duration>) but auto_stop is disabled`, and the container keeps running.

When the limit stopped the container, `coi run` prints `Command stopped: max_duration reached` instead of `Command exited with code <N>` or `Command completed successfully` (with `--prompt`, `--prompt-file` or `--prompt-name`: `Agent stopped: max_duration reached` instead of `Agent exited with code <N>` or `Prompt run completed successfully`), and exits with code `124`, as `timeout(1)` does. The code is `124` whatever the command returned, also when the command exits `0` on the stop signal. With `auto_stop = false`, or when the stop fails, `coi run` exits with the command's exit code (see [Container Operations - Exit Codes](Container-Operations#exit-codes)).

Example:
```toml
# Auto-stop after 2 hours
[limits.runtime]
max_duration = "2h"
auto_stop = true
```

### Holding the Stop for an Idle Session

`stop_idle_wait` holds the `max_duration` stop of a `coi shell` until the tool's tmux session has had no user input (keys or mouse) for that long, so a session you are actively using is not stopped the moment the limit is reached. Only input counts, not output. `stop_idle_max_wait` caps the hold: the stop happens at the latest that long after `max_duration` was reached, even if you keep working. When the hold ends, the normal stop runs (`stop_graceful` applies).

This applies only to `coi shell`, never `coi run`, and only when `max_duration` is reached with `auto_stop = true` (with `auto_stop = false` there is no stop to hold). Both values are Go durations (e.g. `"30s"`, `"2m"`); `stop_idle_wait` defaults to `"0"` and `stop_idle_max_wait` to `"15m"`. A `stop_idle_wait` of `"0"` or empty stops at once, and a session nobody is attached to — or one with no tmux session — counts as idle, so it stops at once. A higher config layer that sets a non-empty value replaces the lower layer's, except that a longer wait from a project config or project profile is ignored (see [Precedence](#precedence)).

The hold is enforced by the session supervisor. If that supervisor cannot start, `coi shell` prints `Warning: could not start the session supervisor (<error>); monitoring and the runtime limit stop when this command exits` and the runtime limit falls back to a monitor with no idle wait, so the container stops at `max_duration` at once. If a supervisor is already running for the container, it keeps the `stop_idle_wait` and `stop_idle_max_wait` it started with: a new `coi shell` does not change them.

An attached client sees this in the tmux status line for 15 seconds:

```text
coi: max_duration reached - the container stops after <wait> without input (at the latest in <max>)
```

The supervisor records it in the session log (not your terminal): `[limits] Runtime limit reached (<duration>); stopping after <wait> without input, at the latest in <max>`, then `[limits] No input for <wait>` once the session has been idle long enough, or `[limits] Session still in use after <max>, stopping anyway` when `stop_idle_max_wait` passes first. If coi cannot read the session's activity it logs `[limits] Could not read session activity: <error>` and checks again until `stop_idle_max_wait`. With `restart_on_max_duration = true`, the restart follows this stop.

An invalid value fails the session start, but only when `max_duration` is set: `invalid stop_idle_wait "<v>" (examples: '30s', '2m'; '0' = off)` (`stop_idle_wait` must be `0` or greater) or `invalid stop_idle_max_wait "<v>" (a positive duration, e.g. '15m')` (`stop_idle_max_wait` must be greater than `0`).

### Restarting a `coi shell` Session at `max_duration`

With `restart_on_max_duration = true` (default `false`), a `coi shell` still running in your terminal when `max_duration` stops its container starts the session again: coi runs itself again with the same arguments plus `--resume=<id> --slot=<slot>`. For Claude and Codex, coi can start a new session on the same slot instead of resuming (see below). A persistent container is started again; an ephemeral one is replaced by a new container on the same slot (see [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions#--resume-flag)). The stop ends every process and connection left in the container, and the limit counts again from the new start. It needs `auto_stop = true`. A project config or project profile cannot switch it on where it is off (see [Precedence](#precedence)). It does not apply to a session you detached from, to `coi attach`, to `coi shell --background` or to `coi run`.

A session stopped before its first message has no conversation to resume. For Claude and Codex, when the session's tool config directory was saved and holds no conversation, coi starts a new session on the same slot instead of resuming. For Claude, coi looks for the conversation in Claude's own project folder named after the path the workspace is mounted at inside the container — `/workspace` by default, or the host path with [`[paths] preserve_workspace_path`](FAQ-Setup-and-Operation#can-i-preserve-the-workspace-path-inside-the-container), or in a linked git worktree Coi can resolve. A conversation Claude saved under a different mount path (because `preserve_workspace_path` changed between runs) is not found, so coi starts a new session even when the session has a conversation. In every other case — another tool, or no saved tool config directory — coi restarts with `--resume=<id>` as above.

coi first waits up to 30 seconds for the supervisor of the stopped container to exit, then prints on stderr `max_duration reached: restarting session <id> (restart_on_max_duration)` — or, when it starts a new session, `max_duration reached: starting a new session (restart_on_max_duration; session <id> has no conversation to resume)` — and restarts. If the supervisor does not exit, coi prints no such line and fails with `max_duration restart: the supervisor of <container> did not exit; start the session again with: <command>`. `<command>` is `coi shell --resume=<id>`. It includes `--profile <name>` when the `coi shell` run that printed the error got its profile from `--profile` or a container alias, not from the saved session.

## Precedence

Limits are applied with this precedence (highest to lowest):
1. Profile limits (if `--profile` specified)
2. `$COI_CONFIG` file (if set)
3. Project config (`[limits]` section)
4. User config (`~/.coi/config.toml`, `[limits]` section)
5. Built-in defaults (embedded `profiles/default/config.toml`), for example `[limits.cpu] allowance = "50%"`, `[limits.memory] limit = "80%"` with `enforce = "soft"`, `[limits.runtime] max_processes = 10000`

A project config may only tighten `[limits.runtime]`: a `max_duration` longer than the value coi has merged before it reads the project file, an `auto_stop = false` where that value is `true` or unset, a longer `stop_idle_wait` or `stop_idle_max_wait`, a `max_processes` above the limit in force (a `0` over a limit, or a negative value), and a `restart_on_max_duration = true` where that value is off, are ignored with a warning. A project profile is judged the same way, one inheritance step at a time: each value against what it lands on. Before that file coi has merged the built-in defaults and `~/.coi/config.toml`; for a `-w <dir>` or alias workspace config, also the config of the directory coi started in, `$COI_CONFIG`, and an explicit `--profile` — an alias's saved profile and a `[defaults] profile` apply after it (see [What You Can Set In `.coi/config.toml`](Configuration#what-you-can-set-in-coiconfigtoml)).

With `-w <dir>` or an alias launch from another directory, an explicit `--profile` is re-applied after that workspace's project config, so item 1 still holds for `[limits.runtime]` — except for the built-in `default` profile and a profile that inherits from it, and except that a project profile (under the current directory's `.coi/profiles/`) can only tighten it with the values it sets itself (a value it inherits from `hardened` or a profile of your own wins like any profile). For the other `[limits]` sections that project config wins (see [Configuration Hierarchy](Configuration#configuration-hierarchy)).

## When Limits Apply

coi applies `[limits]` when it creates a container. A [persistent](Container-Lifecycle-and-Sessions#persistent-mode-container-persistent--true) container also gets the current limits, built-in defaults included, each time `coi shell` or `coi run` starts it again after it was stopped:

- Before the start, coi sets the Incus config key of each field in the table below to the current config value, and removes the key when the value is now empty or `0`. It logs the keys it changed: `Applied resource limit changes from the current config: <keys>`.
- After the start, a changed `tmpfs_size` remounts `/tmp` with the new size. A removed `tmpfs_size` removes the RAM-backed tmpfs, so `/tmp` is disk-backed again. If the new size is smaller than what `/tmp` holds, the remount fails with a warning (`Failed to set /tmp size`); the next start of the container mounts the new size.
- `coi container start <name>` and `coi shell --container <name>` use the container as it is and do not change its limits.

| Config field | Incus key (as named in coi's messages) |
|--------------|----------------------------------------|
| `[limits.cpu] count` | `limits.cpu` |
| `[limits.cpu] allowance` | `limits.cpu.allowance` |
| `[limits.cpu] priority` | `limits.cpu.priority` |
| `[limits.memory] limit` | `limits.memory` |
| `[limits.memory] enforce` | `limits.memory.enforce` |
| `[limits.memory] swap` | `limits.memory.swap` |
| `[limits.runtime] max_processes` | `limits.processes` |
| `[limits.disk] read` | `root.limits.read` (root disk device key `limits.read`) |
| `[limits.disk] write` | `root.limits.write` (root disk device key `limits.write`) |
| `[limits.disk] max` | `root.limits.max` (root disk device key `limits.max`) |
| `[limits.disk] priority` | `root.limits.disk.priority` (root disk device key `limits.disk.priority`) |
| `[limits.disk] size` | `root.size` (root disk device key `size`) |

A container that is already running is not changed, because another session may use it. When `coi shell` reuses a running container, coi prints a warning that names the limits that differ, for example:

```text
Warning: this running container has different resource limits than the current config (limits.memory); stop it (coi container stop <container>) and launch again to apply them
```

For a container entered with `coi shell --container <name>`, coi prints no such warning: it uses the container as it is.

**A value set by hand is replaced.** A value set with `incus config set` (or `incus config device set` on the root disk) on a key coi manages is replaced or removed at the next start of a stopped persistent container. To keep a value, set it in `[limits]` in a config file or a [profile](Profiles). coi leaves keys it does not manage alone. `max_duration` is not an Incus key, so it is not affected.

## Examples

**Limit resources for expensive operations:**
```toml
# .coi/config.toml
[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "30m"
```

**Prevent runaway processes:**
```toml
[limits.runtime]
max_processes = 100
max_duration = "1h"

[limits.memory]
limit = "2GiB"
```

**Development profile with limits:**
```toml
# .coi/profiles/dev/config.toml
[container]
image = "coi-default"
persistent = true

[limits.cpu]
count = "2"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

## See Also

- [Configuration](Configuration) - Full configuration reference including all limit options
- [Profiles](Profiles) - Per-profile resource limits
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How limits interact with session lifecycle
