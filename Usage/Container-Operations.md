# Container Operations

## Container Management

### List Containers

```bash
# List all containers and sessions
coi list --all

# Filter by container status
coi list --running            # only Running containers
coi list --stopped            # only Stopped containers
coi list --status frozen      # general form; accepts every Incus instance
                              # state: running, stopped, frozen, error,
                              # starting, stopping, freezing, thawed,
                              # aborting, ready
# The three filter flags are mutually exclusive. Filters narrow the
# active-containers section only; saved sessions shown by --all are unaffected.

# Machine-readable JSON output (for programmatic use)
coi list --format=json
coi list --all --format=json
coi list --running --format=json   # filters compose with JSON output
coi list --json                    # shorthand for --format json (see below)

# Output shows container mode:
#   coi-abc12345-1 (ephemeral)   - will be deleted on exit
#   coi-abc12345-2 (persistent)  - will be kept for reuse
#   coi-abc12345-3 (persistent, delete-protected) - kept even by coi kill, coi shutdown and coi clean
```

`coi list` reads each container's mode and workspace from its Incus config keys `user.coi.persistent` and `user.coi.workspace`. `coi shell` and `coi run` set both keys; `coi shell --container` and `coi persist` set only `user.coi.persistent`. `coi shell`, `coi run` and `coi container launch` set `user.coi.managed` when they create a container; `coi container launch` sets no `user.coi.workspace`. For a container that lacks `user.coi.persistent`, unless it has `user.coi.managed` and no `user.coi.workspace`, `coi list` instead reads the saved sessions of every tool, the configured tool's first, in `~/.coi/sessions-<tool>/`. It stops at the first tool's directory that has a saved session for the container, and from that directory it takes the most recently saved one: the configured tool's saved session wins even when another tool's is newer. A `coi container launch` container entered with `coi shell --container` shows no workspace in `coi list`: the directory `coi shell` ran in is not mounted there. `coi top` uses the same saved-session lookup for the workspace of a running container that lacks both `user.coi.workspace` and `user.coi.managed`. `coi list` reads why coi last stopped or froze a container from `user.coi.state_reason` and `user.coi.state_reason_at` (see [Stop and Freeze Reason](#stop-and-freeze-reason)).

`coi list` also reads `user.coi.image`, the image alias coi records when it creates a container, and `volatile.base_image`, the fingerprint of the image the container was created from. When the alias names another image than `volatile.base_image` (for example after `coi build --force`), the text output adds this line (under `Image:` when that line is shown):

```text
    Image outdated: <alias> was rebuilt since creation (coi shutdown <name>, then start again to recreate)
```

The JSON output sets `image_outdated` to `true` for that container (`false` for the others). A container without `user.coi.image` or `volatile.base_image`, or whose alias no longer exists, is never marked. `coi shell` and `coi run` warn about a marked container only when they reuse it in persistent mode without `--container`: see [From Inside the Container](Container-Lifecycle-and-Sessions#from-inside-the-container).

The JSON output also has `delete_protected`: `true` for a delete-protected container, `false` for the others (see [Start/Stop/Delete](#startstopdelete)).

Each `active_containers` entry also has `uuid`: the instance's Incus `volatile.uuid`, which tells apart instances of the same name in different Incus projects, or one recreated under the same name. The field is left out when Incus reports no UUID, and `uuid` appears only in JSON output.

With `--all`, the JSON output also has a `saved_sessions` array with the saved sessions of the configured tool (in `~/.coi/sessions-<tool>/`), when it has at least one. Each entry has `id`, `saved_at` and `workspace`, and these keys, which `coi shell` writes to the session's `metadata.json` when the session starts:

- `coi_version`: the coi version that ran the session.
- `tool`: the name of the AI tool, for example `claude`.
- `image_alias`: the image alias the container was created from (`user.coi.image`).
- `image_fingerprint`: the fingerprint of the image the container was created from (`volatile.base_image`).

Each of the four keys is left out when it is empty, for example when the session has no readable `metadata.json`, when its metadata has no such key, or when coi cannot read the container's `user.coi.image` or `volatile.base_image`. The AI tool's own version is not recorded.

### Stop and Freeze Reason

When the security monitor pauses a container, the runtime limit stops it, `coi freeze` freezes it, `coi container stop` stops a coi container, or `coi shutdown` stops any container, coi records the reason in `user.coi.state_reason` and the time (UTC, RFC 3339) in `user.coi.state_reason_at`. Other stops record nothing. `coi list` shows both on a `Reason:` line under the container, only when a reason is set:

```text
    Reason: max_duration (2026-11-28T03:00:00Z)
```

`coi list --json` has them as `state_reason` and `state_reason_at`, an empty string when no reason is set. The reasons are:

- `monitor:<threat title>`: the security monitor paused the container (see [Security Monitoring - Unfreezing Paused Containers](Security-Monitoring#unfreezing-paused-containers)).
- `max_duration`: the runtime limit stopped it (see [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop)).
- `user`: `coi freeze` froze it, `coi container stop` stopped it, or `coi shutdown` stopped it and kept it (a delete-protected container) or could not delete it.

`coi unfreeze`, a `coi container start` that leaves a coi container running, and a `coi shell` or `coi run` session that reuses the container clear both keys. When `coi container start` stops the container again because its network isolation cannot be applied, the reason stays. An ephemeral container is deleted when it stops, so no reason is left on it. If coi cannot record or clear the reason, it logs a warning; the pause or stop still holds.

### JSON Output: `--json`

Every command that offers `--format text|json` also accepts `--json` as a
convenience alias for `--format json`. `--format` is the canonical selector; when both
are given, `--json` wins over `--format text`.

```bash
coi list --json
coi health --json
coi image list --json
coi container list --json
coi df --json
coi snapshot list --json
coi snapshot info <snap> --json
coi profile list --json
coi validate profile <path> --json
coi tmux list --json
coi version --json
```

> **Exception:** `coi container exec` has its own `--format json|raw` (a different
> choice — how to frame the captured output, not text-vs-json), so it does not
> take `--json`.

### Kill Containers

```bash
# Kill specific container (stop and delete)
coi kill <container-name>

# Kill multiple containers
coi kill <container1> <container2>

# Kill all containers (with confirmation)
coi kill --all

# Kill all without confirmation
coi kill --all --force
```

- `coi kill` does not take `--slot`: it exits `2` before any container is touched. To kill a slot, name it as `<alias>-<N>` (see [Aliases and Slots](Container-Lifecycle-and-Sessions#aliases-and-slots)) or use the container name.
- `--all` takes no container names: `coi kill --all <name>` exits `2` before any container is touched.
- An alias, or `<alias>-<N>`, that does not match exactly one running container makes `coi kill` exit `1` before it kills anything.
- When some of the named containers cannot be killed (the container does not exist, or its delete fails), the others are still killed. Then `coi kill` exits `1` with `failed to kill X of Y container(s): <names>`.
- A delete-protected container that is not ephemeral is stopped and kept, not deleted: `coi kill` prints `stopped, kept (delete-protected)` and counts it as killed. When the stop itself fails, it prints `Warning: <name> is delete-protected and was not stopped: it is still running` on stderr and counts it as not killed (see [Start/Stop/Delete](#startstopdelete)).
- A name given twice, or an alias and its container name, is killed once.
- With `--all`, a container deleted while `coi kill --all` runs is not an error. `coi kill --all` fails only when nothing was killed.

### Shut Down Containers

`coi shutdown` (alias `coi close`) stops a container gracefully, force-kills it after the grace window (`[container] shutdown_timeout`, 60 seconds by default), then deletes it, even a persistent one. A delete-protected container that is not ephemeral is stopped and kept instead of deleted (see [Start/Stop/Delete](#startstopdelete)). See [From Outside (Host)](Container-Lifecycle-and-Sessions#from-outside-host).

```bash
# Shut down specific container (graceful stop, then delete)
coi shutdown <container-name>

# Shut down multiple containers
coi shutdown <container1> <container2>

# Shut down all containers (with confirmation)
coi shutdown --all

# Shut down all without confirmation
coi shutdown --all --force
```

- `coi shutdown` does not take `--slot`: it exits `2` before any container is touched. To shut down a slot, name it as `<alias>-<N>` (see [Aliases and Slots](Container-Lifecycle-and-Sessions#aliases-and-slots)) or use the container name.
- `--all` takes no container names: `coi shutdown --all <name>` exits `2` before any container is touched.
- An alias, or `<alias>-<N>`, that does not match exactly one running container makes `coi shutdown` exit `1` before it shuts down anything.
- When some of the named containers cannot be shut down (the container does not exist, coi cannot check whether it exists, or its delete fails), the others are still shut down. Then `coi shutdown` exits `1` with `failed to shut down X of Y container(s): <names>`. A container that coi stopped but did not delete — a delete-protected one, or one whose delete failed — keeps the stop reason `user` (see [Stop and Freeze Reason](#stop-and-freeze-reason)).
- A delete-protected container that is not ephemeral is stopped and kept, not deleted: `coi shutdown` prints `stopped, kept (delete-protected)` and counts it as shut down. When the stop itself fails, it prints `Warning: <name> is delete-protected and was not stopped: it is still running` on stderr and counts it as not shut down (see [Start/Stop/Delete](#startstopdelete)).
- A name given twice, or an alias and its container name, is shut down once.
- With `--all`, a container that cannot be shut down is not an error. `coi shutdown --all` fails only when nothing was shut down.

### Freeze Containers

`coi freeze` freezes a running Coi container: its processes stop at once and keep their memory state. `coi unfreeze` resumes it (see [Security Monitoring - Unfreezing Paused Containers](Security-Monitoring#unfreezing-paused-containers)).

```bash
# Freeze a specific container
coi freeze <container-name>

# Freeze a container by alias
coi freeze <alias>

# Freeze this workspace's running container
coi freeze

# Freeze slot 2 of this workspace
coi freeze --slot 2
```

- Without a container name, `coi freeze` freezes the running container of the current workspace: the one of `--slot`, or the only running one. Without `--slot`, when the workspace has more than one running container, it lists them and exits `2`; pick one with `--slot` or a container name. When the workspace has no running container, it exits `4`.
- `<alias>-<N>` names slot `N` of an alias (see [Aliases and Slots](Container-Lifecycle-and-Sessions#aliases-and-slots)). An alias, or `<alias>-<N>`, that does not match exactly one running container makes `coi freeze` exit `1`.
- A container name together with `--slot`, or more than one argument, exits `2`. A name with the container prefix, or a `--slot`, that names no existing container exits `4`. A name without the prefix that matches no container and no alias exits `1`.
- `coi freeze` refuses a container whose name does not start with the container prefix (see [Running Coi Next to Other Incus Containers](#running-coi-next-to-other-incus-containers)), a container that is already frozen and a container that is not running.
- It records the reason `user`, so `coi list` shows `Reason: user` (see [Stop and Freeze Reason](#stop-and-freeze-reason)). If coi cannot record the reason, it warns; the freeze still holds.

### Clean Up

```bash
# Clean up stopped containers, except persistent and delete-protected ones
# (orphans/pools/sessions need their own flags or --all)
coi clean

# Also delete stopped persistent containers that are not delete-protected
# (with --pools: also those in unreferenced pools)
coi clean --include-persistent

# Delete saved session data of the configured tool (no containers)
coi clean --sessions

# Clean all: stopped containers, saved sessions, orphans, and the stopped Coi
# containers in pools no loaded profile references; persistent and
# delete-protected containers are kept
coi clean --all    # or -a

# Skip confirmation
coi clean --force

# Delete the stopped Coi containers in pools no loaded profile references,
# except persistent and delete-protected ones; asks first unless --force.
# The pools themselves are kept
coi clean --pools

# First asks to delete stopped containers when it finds any to delete, then
# cleans orphaned veths that Coi recorded and stale nft/iptables rules
coi clean --orphans

# Dry run to see what would be cleaned
coi clean --orphans --dry-run
```

Every `coi clean` except `coi clean --sessions` without `--all` starts with a stopped-container step:

- It lists the stopped Coi containers it will delete and asks `Delete these containers? [y/N]`. Persistent containers are kept unless `--include-persistent` is given, delete-protected ones always, and with `[clean] stopped_older_than` only containers last used longer ago than the setting are deleted.
- The question comes only when there is something to delete; `--force` skips it.
- Any answer but `y` or `Y` — or no input, as in cron — ends the command there with exit code `0`, before the sessions, orphan and pools steps.
- The orphan step then asks its own question, `Clean up orphaned resources? [y/N]`, only when it finds orphans. A cron job therefore deletes containers or orphans only with `--force`, which deletes the listed stopped containers without asking.
- With `--dry-run` no question comes and nothing is deleted: `coi clean --orphans --dry-run` lists the stopped containers and the orphans a real run would remove.
- No flag cleans only orphans: `coi clean --sessions --orphans` skips the container step but deletes the configured tool's saved sessions, after asking `Delete all session data? [y/N]` unless `--force`.

`coi clean`, `--pools` and `--all` keep persistent containers (stopped is their normal idle state) and print how many they kept, for example `Kept 2 stopped persistent container(s); add --include-persistent to delete them.` Add `--include-persistent` to delete them too; the lists of containers to delete mark them `(persistent)`. A container that only its saved session marks as persistent gets the `user.coi.persistent` key from `coi clean` (not with `--dry-run`), so it stays persistent after `coi clean --sessions` deletes that session.

A delete-protected container is never deleted by `coi clean`, `--pools` or `--all`, not even with `--include-persistent`: no clean flag overrides protection. coi prints `Kept <n> delete-protected container(s); to delete them: coi container unprotect <name>, then run coi clean again.` (see [Start/Stop/Delete](#startstopdelete)).

The pools step deletes only stopped containers in unreferenced pools. A running or frozen container there is kept and counted (`Kept <n> running or frozen container(s) in unreferenced pools; coi clean never deletes them.`); one in any other state gets its own line (`Kept <n> container(s) in another state (<states>) in unreferenced pools; coi clean deletes only stopped containers.`).

`coi clean` also prunes the monitoring audit logs in `~/.coi/audit`: day files whose whole day is older than `[monitoring] audit_log_retention_days` (default 30, `0` keeps everything) are deleted, and aged entries are pruned out of a legacy single-file log; when any are, `coi clean` prints `Pruned <n> audit log entries older than <d> day(s)`. The pruning runs with every invocation except `--sessions` without `--all`, and it is skipped when you answer `N` at the `Delete these containers? [y/N]` prompt. It skips a log whose monitor daemon is still running (its lock is held), a log whose container's session supervisor lock (`~/.coi/run/<container>.supervisor.lock`) is held, the log of any listed container that is not stopped, and a legacy log written in the last 10 minutes (a `-nft` log: the last 7 days). A temp file left by a killed legacy prune (`.<log>.prune-*`) is swept once it is older than 1 hour — while pruning is on, not in a dry run. With `--dry-run` the pruning only counts what would go and prints `Would prune <n> audit log entries older than <d> day(s)` when the count is above zero: no log is rewritten, no prune temp is swept, and no lock file is created. See [Audit Log](Audit-Log#retention-and-pruning).

`coi clean` also removes stale lock files in `~/.coi/locks`: launch locks (`<prefix><hash>.lock`, one per session identity — see [Container Naming](Container-Lifecycle-and-Sessions#container-naming)) and cleanup locks (`<container>.cleanup.lock`, one per container) whose containers no longer exist in any Incus project (the check is not limited to the `[incus] project` or the container prefix). A lock held by a launch or cleanup in progress is kept. Without pruning, a host that starts a new container per session grows one lock file per session forever. The pruning runs with every invocation except `--sessions` without `--all`, and it is skipped when you answer `N` at the `Delete these containers? [y/N]` prompt. When it removes any, `coi clean` prints `Removed <n> stale lock file(s)`. With `--dry-run` it only counts what would go and prints `Would remove <n> stale lock file(s)`: nothing is removed, no lock file is created, and the count includes the locks of the stopped containers the same real run would delete.

To keep recently used stopped containers, set `[clean] stopped_older_than` in `~/.coi/config.toml` or a profile:

```toml
[clean]
stopped_older_than = "7d"    # a Go duration ("36h") or whole days ("7d")
```

- `coi clean` then deletes only the stopped containers whose Incus `last_used_at` is older than the value. Incus sets `last_used_at` when a container starts, not when it stops, so the age counts from the last start, or from the creation of a container that never started.
- The pools step of `--pools` and `--all` ignores the setting: it deletes a stopped container in an unreferenced pool however recently used; persistent ones are kept unless `--include-persistent` is given, delete-protected ones always.
- A profile's value applies with `--profile`, else from the [`[defaults] profile`](Profiles#selecting-the-profile-a-bare-coi-uses-defaults-profile), of which `coi clean` takes only the `[clean]` section.
- The setting is trusted-scope only: in a project's `.coi/config.toml` or `.coi/profiles` coi ignores it and prints a `WARNING`.
- An invalid value makes `coi clean` fail, except `coi clean --sessions`, which does not read it. From the config or the `[defaults] profile` it is a config error, exit code `5`; from a profile given with `--profile`, exit code `1`.
- `coi clean` does not delete a frozen container as a stopped one.

### Disk Usage

```bash
# Disk space of Coi containers, images and saved sessions, and what coi clean can reclaim
coi df

# Also list each container, image and saved session
coi df --verbose    # or -v

# JSON output
coi df --json
```

`coi df` counts the containers in every state whose name starts with the container prefix (see [Running Coi Next to Other Incus Containers](#running-coi-next-to-other-incus-containers)), the images named `coi-*`, and the saved sessions of the configured tool. Its table has one row each for containers, images and sessions, with the columns `TYPE`, `COUNT`, `SIZE`, `RECLAIMABLE` and `RECLAIM WITH`.

- **Reclaimable:** what `coi clean` removes. For containers, these are the stopped ones that are not persistent or delete-protected, and not frozen ones (`coi clean`). With `[clean] stopped_older_than` set, only the stopped containers last used longer ago than that count (see [Clean Up](#clean-up)). For sessions, these are all saved sessions (`coi clean --sessions`). `coi clean` does not remove images: remove old image versions with `coi image cleanup`.
- **Unknown size:** a container whose storage pool reports no usage (for example a `dir` pool without quotas), or a saved session whose size cannot be read, shows the size `unknown`, never `0`. A row's `SIZE` and `RECLAIMABLE` values add `(+N unknown)` for such resources, and show `unknown` when no size in them is known.
- **Verbose output:** `--verbose` adds a table with one row per resource: `TYPE`, `NAME`, `STATUS`, `SIZE` and `RECLAIMABLE`. A persistent container shows `(persistent)` after its status.
- **JSON output:** `--json` (or `--format json`) prints a `summary` array with the keys `type`, `count`, `size_bytes`, `unknown`, `reclaimable_count`, `reclaimable_bytes`, `reclaimable_unknown` and `reclaim_command` (left out for images). With `--verbose` it also prints a `resources` array with the keys `type`, `name`, `status` (containers only), `persistent` (only when `true`), `size_bytes` (`null` when unknown) and `reclaimable`.
- **Invalid setting:** an invalid `[clean] stopped_older_than` makes `coi df` fail with the same exit code as `coi clean`.

### Session Info

```bash
# Show details of the most recently saved session of the configured tool, from any workspace
coi info

# Show details of a specific saved session
coi info <session-id>
```

`coi info` shows detailed information about a saved session, not a container — pass a session ID (see `coi list --all`), or omit it to show the most recently saved session of the configured tool, from any workspace.

### Version

```bash
# Show Coi version
coi version
```

### Shell Completion

`coi completion <shell>` prints a tab-completion script for `bash`, `zsh`, `fish` or `powershell`. It is the standard completion command of the cobra CLI library, and it needs no Incus.

```bash
# Load completions in the current shell session
source <(coi completion bash)                              # bash (needs the bash-completion package)
source <(coi completion zsh)                               # zsh
coi completion fish | source                               # fish
coi completion powershell | Out-String | Invoke-Expression # powershell

# Load completions for every new session (Linux; run once, then start a new shell)
coi completion bash > /etc/bash_completion.d/coi
coi completion zsh > "${fpath[1]}/_coi"
coi completion fish > ~/.config/fish/completions/coi.fish
```

Add `--no-descriptions` to leave out the command descriptions. `coi completion <shell> --help` shows the macOS paths, the zsh `compinit` setup, and how to add the powershell script to your profile.


## Running Sessions Non-Interactively (`coi run`)

`coi run` starts a Coi session container like `coi shell`, but is designed for non-interactive use — CI pipelines, scripts, and automated workflows where there is no TTY.

```bash
# Run a command non-interactively inside a Coi container
coi run [flags] [--] [command] [args...]

# Examples
coi run                 # run the workspace's coi-run script
coi run -- npm test
coi run -- pytest tests/
coi run -- bash -c "pip install -r requirements.txt && python validate.py"
```

Put Coi's flags before the command: everything after the command's name goes to the command, flags included. `coi run ls -la` passes `-la` to `ls`, and `coi run -w dir make` sets Coi's workspace (`coi run make -w dir` passes `-w dir` to `make`). The `--` before the command is optional.

With no command, `coi run` runs the executable `coi-run` at the workspace root inside the container, straight from the workspace mount. The script's shebang picks the interpreter (`#!/usr/bin/env bash`, Ruby, Python, ...). Coi checks the script on the host before it starts a container, and exits with code `1` when `coi-run` is missing, is not executable (fix: `chmod +x coi-run`), is a directory, or is a symlink that is dangling or resolves outside the workspace. With `--prompt`, `--prompt-file` or `--prompt-name`, `coi run` runs the AI agent on the prompt instead and does not look for `coi-run` (see [Fire-and-Forget Prompt Runs](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt)).

Key differences from `coi shell`:

- **No image-build prompt without a TTY** - When run from an interactive terminal, a missing image triggers the same build-it-now prompt as `coi shell`; when stdin is not a terminal (CI, pipes), the error is returned immediately instead
- **No tmux** - The command runs directly without a tmux session wrapper
- **Suitable for piped input** - Works correctly when stdin is not a terminal
- **Same isolation and network modes** - Uses the same container isolation and network modes as `coi shell`
- **Credential handling differs** - A plain `coi run` (a command or the `coi-run` script) copies no AI tool config or login files, `[tool] skills`, tool env or context files into the container — a `[[credentials]]` bundle naming the tool's own files is still copied; a prompt run (`--prompt`, `--prompt-file`, `--prompt-name`) seeds all of them on every run, also into a reused container. `coi run` copies `[[credentials]]` on every run, also into a reused container, and stops with `failed to set up credentials: ...` when the destination directories cannot be created; `coi shell` copies them when it creates the container or on `--resume` and only warns in that case. In both commands a missing host file is skipped and a failed file copy is a warning (see [Credential Handling](Architecture-and-Security-Model#credential-handling))

All operational session flags are supported except `--resume` and `--continue`: `coi run` does not resume a tool session, and with either flag it exits with code `2`. To resume a tool session, use `coi shell --resume` or `coi shell --continue` (see [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions)). Image and persistence come from config or the selected profile:

```bash
coi run --profile rust-dev -- cargo test    # profile carries image/persistence/limits
coi run --slot 2 -- npm install
coi run -- ./build.sh                       # [container] image/persistent from config
```

With `[container] persistent = true`, `coi run` reuses its stopped container on the next run (installed packages and caches survive between runs).

> **Note: Build the Image First in CI**
> Without an interactive terminal (CI, scripts, piped input), `coi run` cannot prompt to build a missing image and fails immediately. Run `coi build` before using `coi run` in CI environments.

`coi run` exits with the command's exit code, or `124` when `[limits.runtime] max_duration` stopped the container (see [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop)); Coi's own failures use the codes in [Exit Codes](#exit-codes).

## Advanced Container Operations

Low-level container commands for advanced use cases and automation.

### List Containers

```bash
# List all containers in text format (default)
coi container list

# List all containers in JSON format (for programmatic use)
coi container list --format=json

# Example JSON output structure:
# [
#   {
#     "name": "my-container",
#     "status": "Running",
#     "created_at": "2026-02-09T10:30:00Z",
#     "config": {...},
#     "state": {...}
#   }
# ]
```

**Use Cases:**

- **Automation** - Query container state in scripts
- **Monitoring** - Check container status programmatically
- **Integration** - Parse container info in other tools
- **Admin checks** - Verify running containers exist

**Note:** For a higher-level view with session info and workspace details, use `coi list` instead. The `coi container list` command provides raw Incus container data without session enrichment.

### Launch Containers

```bash
# Launch a new container
coi container launch coi-default my-container

# Launch ephemeral container (auto-delete on stop)
coi container launch coi-default my-container --ephemeral

# Launch on a specific Incus storage pool (default: the default pool)
coi container launch coi-default my-container --storage fastpool
coi container launch coi-default my-container -s fastpool
```

`-s, --storage` names the Incus storage pool for the new container; empty means the default pool. Coi checks that the pool exists before it creates anything and fails with a `storage pool "<name>" does not exist` error that shows how to create it.

**Note:** Coi uses a three-step launch sequence (`incus init` → configure → `incus start`) to ensure Docker support flags and other configuration are applied before the container starts. When Docker support is on (the default) and the image has Docker installed (`coi-default` and images built on it), this guarantees Docker and Docker Compose work correctly inside session containers. `[container] docker = false`, `[security] reduce_kernel_surface` (or `reduce_kernel_surface_strict`), `[security] passwordless_sudo = false` and the built-in `hardened` profile turn Docker support off, and coi does not set the flags (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)).

### Start/Stop/Delete

```bash
# Start container
coi container start my-container

# Stop container
coi container stop my-container

# Force stop
coi container stop my-container --force

# Delete container
coi container delete my-container

# Force delete
coi container delete my-container --force

# Protect a container from deletion, or remove the protection
coi container protect my-container
coi container unprotect my-container
```

**Delete protection:** `coi container protect <name>` marks a container delete-protected (it prints `Delete protection enabled on <name>: coi kill, shutdown, clean and container delete now keep it`) and `coi container unprotect <name>` clears the container's own protection keys (`Delete protection removed from <name>: coi kill, shutdown, clean and container delete can remove it again`). Each takes one container name and exits `4` with `container <name> does not exist` when no container has that name. A delete-protected container that is not ephemeral is kept by every delete path:

- `coi container delete` refuses it, also with `--force`, with `container <name> is delete-protected ([container] delete_protection); not deleted. To delete it: coi container unprotect <name>, then run the command again.` The same refusal ends a `coi run` or a session start that would remove a stopped protected container, and a session cleanup that would delete one after an in-container stop.
- `coi kill` and `coi shutdown` stop it and keep it; `coi clean` skips it even with `--include-persistent` (see [Kill Containers](#kill-containers), [Shut Down Containers](#shut-down-containers) and [Clean Up](#clean-up)).
- `incus delete` fails on it too: protection is Incus' own `security.protection.delete` key, read from the container's expanded config, so a key set through an Incus profile counts as well. `coi container unprotect` clears only the container's own keys: a key set through an Incus profile must be removed from that profile.

Incus deletes an ephemeral container on stop regardless of the key, so protection keeps only a container that is not ephemeral: `coi run` without persistent and `coi container launch --ephemeral` create ephemeral containers. One exception: `coi image publish` clears the ephemeral property before its stop, so publishing a protected ephemeral container keeps it (see [Image Management - Publish Containers as Images](Image-Management#publish-containers-as-images)). `[container] delete_protection = true` marks the containers `coi shell` and `coi run` launch delete-protected, new and reused (see [Profiles](Profiles)). Config changes never remove protection: a launch without the setting keeps an existing protected container protected and prints `Note: <name> is delete-protected; config changes never remove it. To delete it: coi container unprotect <name>`. `coi container protect` on a container not marked persistent first warns that protection is meant for persistent containers and suggests `coi persist <name>` first; when the mark cannot be read, it prints `Warning: cannot read the persistent mark of container <name>: <reason>; protection is applied without a persistence check` in place of that note and still protects the container.

**Network isolation follows the container:** `coi container launch` and `coi container start` apply the configured network mode's firewall rules, and in restricted, allowlist and none mode the boot block too, as `coi shell` does (see [nftables Setup](nftables-Setup#key-points)). In restricted, allowlist and none mode, if they cannot be applied the command fails and coi stops the container; in open and learn modes, with `[network] block_metadata_endpoint = true` (the default), it fails and stops when the cloud metadata block cannot be enforced (see [Open Mode](Network-Isolation#open-mode)). In allowlist mode the resolved addresses are pinned at start, since no coi process stays behind to refresh them. `coi container stop` removes the container's rules after stopping it, and the next `coi shell`, `coi run` or `coi container start` re-applies them, so a persistent container keeps its isolation. Containers outside coi's naming scheme are left alone.

**NIC anti-spoofing on `eth0`:** `coi container launch` sets the three `eth0` keys `security.ipv4_filtering`, `security.mac_filtering` and `security.port_isolation` on a coi container before its first boot, in every network mode. The keys block IPv4 source address and MAC spoofing, and `security.port_isolation` keeps the container apart from other containers on the bridge that also have it set.

- In `restricted`, `allowlist` and `none` mode, the launch fails before the first boot when coi cannot set the keys (for example on a macvlan or unmanaged `eth0`). The error starts with `failed to launch container: NIC anti-spoofing (eth0 security.ipv4_filtering, security.mac_filtering, security.port_isolation) could not be applied in <mode> mode` and ends with `use a bridged eth0 or network mode open: <error>`.
- In `open` and `learn` mode, coi prints `Warning: NIC security hardening not applied: <error>` and starts the container.

`coi container start` checks the keys of a coi container in `restricted`, `allowlist` and `none` mode only:

- Stopped container: coi sets missing keys before the start and then prints `Applied NIC anti-spoofing and port isolation to eth0 (missing on this container)`. When coi cannot set them, the start fails with the error above, without the `failed to launch container: ` prefix. The start also fails when coi cannot read the container's status.
- Frozen or running container: coi does not change its `eth0` (setting `security.port_isolation` re-plugs a live `eth0`, and Incus turns a start of a frozen container into an unfreeze). When the keys are missing, the start fails with `network mode <mode>: container <name> has no NIC anti-spoofing on eth0 (<keys> not set), so a second source IP bypasses the egress rules; stop it (coi container stop <name>) and start it again so coi sets them`. When coi cannot read the container's `eth0` (for example when it has no `eth0` device), the start fails with `network mode <mode>: could not check the NIC anti-spoofing of container <name>: <error>`.

Neither command changes the keys of a container outside coi's naming scheme.

`coi container stop` records the stop reason `user` on a coi container, and a `coi container start` that leaves a coi container running clears it (see [Stop and Freeze Reason](#stop-and-freeze-reason)).

`coi container start` refuses to start a container whose `[[mounts]]` source now resolves to a different directory than when `coi shell` or `coi run` created the container (see [Configuration - Mounting Additional Files](Configuration#mounting-additional-files)). The error names the device and ends with `point the path back, or remove the device (incus config device remove <container> <device>)`.

When a start fails on the container's network device (`Failed to start device "eth0"`), `coi container start` and `coi container launch` retry the start (see [Container Lifecycle and Sessions - Slot Allocation](Container-Lifecycle-and-Sessions#slot-allocation), [Exit Codes](#exit-codes) and [Troubleshooting - Start Fails on the Container's Network Device](Troubleshooting#start-fails-on-the-containers-network-device)).

Ctrl+C while `coi container start` waits for a coi container to get an address stops the container, even one that was already running before the command. This holds in `restricted`, `allowlist` and `none` mode and in `open` or `learn` mode with `block_metadata_endpoint = true` (the default). Starting a frozen coi container resumes it, and Ctrl+C does not stop it after that, so it stays running; on a container whose name is outside coi's naming scheme, `coi container start` does not wait for an address, so Ctrl+C there leaves it running too.

### Execute Commands

```bash
# Execute command in container
coi container exec my-container -- ls -la /workspace

# With user, environment, and working directory
coi container exec my-container --user 1000 --env FOO=bar --cwd /workspace -- npm test

# Pass a variable by name: coi takes its own value of GITHUB_TOKEN, so the
# secret stays off the command line
coi container exec my-container --env GITHUB_TOKEN -- git push

# With a group ID other than the user ID
coi container exec my-container --user 1000 --group 100 -- id

# Allocate a PTY for interactive sessions (shells, tmux, etc.)
coi container exec my-container -t -- bash
coi container exec my-container --tty -- bash

# Interactive tmux session with PTY
coi container exec my-container -t -- tmux attach

# Capture output in JSON format
coi container exec my-container --capture -- echo "hello"

# Capture output in raw format (for scripting)
coi container exec my-container --capture --format=raw -- pwd
```

`--group` sets the group ID and takes effect only together with `--user`; without `--user` it is ignored. With `--user` and no `--group`, the group ID is the same as the user ID.

`--env` sets a variable for the command. `--env KEY=VALUE` sets it directly. A bare `--env NAME` passes coi's own value of `NAME` and is skipped when coi's environment does not have it, so the caller keeps a secret off coi's command line. The values do not go on the host `incus` command line. A name that is not a shell name (letters, digits and `_`, not starting with a digit) stops the command with `invalid environment variable name`; a bare name that is unset is skipped before its name is checked. In `raw` format that text is not shown: coi exits `1` with empty stdout and stderr. An exec with variables needs `sh` in the image.

**Captured Output (`--capture`)**

With `--capture`, `--format` selects the output: `json` (the default) or `raw`. `--format` without `--capture`, or any other value, exits `2`.

In `json` format, coi prints one JSON object:

```bash
coi container exec my-container --capture -- sh -c 'echo hello; echo oops >&2; exit 3'
```

```json
{
  "error": "exit status 3: oops",
  "exit_code": 3,
  "stderr": "oops\n",
  "stdout": "hello\n"
}
```

- `stdout` - the command's standard output, not trimmed; when `[exec] max_output` cuts it, the kept head and tail with an omission marker between them
- `stderr` - the command's standard error, not trimmed, also when the command succeeds; cut the same way as `stdout` when `[exec] max_output` cuts it
- `exit_code` - the command's exit code: `0` on success, `1` when coi cannot read the exit code, `124` when `[exec] timeout` stopped the command
- `error` - empty when the command succeeds. When it fails: `exit status N`, followed by `: ` and its standard error (trimmed) if it wrote any - the same text as `stderr`, so cut when `[exec] max_output` cut that stream. When coi cannot read the exit code: coi's error message. When `[exec] timeout` stopped the command: `command timed out after <timeout>`, where `<timeout>` is the timeout in Go's normalized form (`5m` shows as `5m0s`)
- `timed_out` - present only when `[exec] timeout` is set: `true` when the timeout stopped the command, `false` when the command ended in time
- `stdout_truncated`, `stderr_truncated` - present only when `[exec] max_output` is above `0`: whether each stream was cut
- `stdout_total_bytes`, `stderr_total_bytes` - present only when `[exec] max_output` is above `0`: the total bytes each stream wrote, cut or not

In `json` format coi itself exits `0` even when the command fails, so scripts read `exit_code`. In `raw` format coi prints only the command's standard output and exits with the command's exit code. `[exec] max_output` changes only the printed output, not that exit code; only `[exec] timeout` changes it, to `124` (see **Time and Output Limits (`[exec]`)** below).

coi cannot read the exit code when Incus reports none. In `json` format `exit_code` is then `1`. In `raw` format a missing `incus` binary exits `3` (Incus is not available), and any other such failure (for example the incus client killed by a signal) exits `1`.

In `raw` format a container that does not exist exits `4`. A raw exit `1` with empty output can come from the command itself, from coi (for example for a bad `--env` name, where the command does not run), or from Incus for a container that is not running with an incus client older than 7.8. A command that exits non-zero keeps its exit code, also when its standard error contains text that looks like an Incus error. With the Incus 7.8+ client, a raw exec that fails on a stopped or frozen container exits `255`, the client's own code. A failed check whether the container exists is one more cause of exit `1`, when that check fails with an error coi does not recognize (for example `Project not found`). These codes are the exec rows of [Exit Codes](#exit-codes).

**PTY Allocation (`-t, --tty`)**

The `-t` or `--tty` flag allocates a pseudo-terminal (PTY) for the command execution. This is essential for:

- **Interactive shells** - Running bash, zsh, or other shells interactively
- **Tmux sessions** - Attaching to or creating tmux sessions
- **Terminal applications** - Any application that requires terminal capabilities (vim, nano, htop, etc.)
- **Programs checking for TTY** - Applications that behave differently when stdin is a terminal

**Important Notes:**

- The `--tty` and `--capture` flags are mutually exclusive (cannot be used together)
- PTY allocation requires stdin/stdout/stderr to be connected to the terminal
- Without `-t`, the command runs in non-interactive mode (stdin is not a terminal)

**Example Use Cases:**

```bash
# Start an interactive shell
coi container exec my-container -t -- bash

# Run a command that requires TTY
coi container exec my-container -t -- python -c "import sys; print(sys.stdin.isatty())"
# Output: True

# Without -t, stdin is not a TTY
coi container exec my-container -- python -c "import sys; print(sys.stdin.isatty())"
# Output: False

# Attach to tmux session in container
coi container exec my-container -t -- tmux attach -t session-name

# Run vim editor
coi container exec my-container -t -- vim /workspace/file.txt
```

A plain `coi container exec` (without `--capture`, with or without `-t`) exits with the command's own code, like `--capture --format=raw`, except when `[exec] timeout` stops a non-`-t` exec: then it exits `124` (see **Time and Output Limits (`[exec]`)** below). A failing exec that exits `1` or `255` on a container that exists keeps that code - a stopped container exits `255` with the Incus 7.8+ client and `1` with an older one; a container that does not exist exits `4`, and an exec fails with `3` when Incus does not answer. A command can itself exit `3`, `4` or `255`, so those codes alone do not prove an Incus failure.

**Time and Output Limits (`[exec]`)**

The `[exec]` settings bound `coi container exec`: `timeout` limits how long a command runs, `max_output` caps how much of its captured output coi keeps. Both are **trusted-scope config only**: coi reads them from `~/.coi/config.toml`, the file `$COI_CONFIG` names, or a profile given with `--profile`, and ignores each key set in a project `.coi/config.toml` or project profile with a `WARNING` naming the file (an explicit `max_output = 0` too). `coi container exec` does not apply the `[defaults] profile`, so `[exec]` in that profile has no effect without `--profile`. See [Configuration](Configuration#full-config-reference) and [Profiles](Profiles).

`timeout` is a Go duration (`"30s"`, `"5m"`, `"1h30m"`); `"0s"`, a negative value and `"7d"` are invalid. Unset (the default) means no time limit. It bounds a plain exec and a `--capture` exec, but not a `-t`/`--tty` exec: that one is never timed out. On expiry the command's process group in the container gets SIGTERM, and whatever is left of it 5 s later gets SIGKILL; a process that left the group (for example with `setsid`, or a daemon) survives. When `timeout` is set, coi runs each non-`-t` command under `timeout`, `sh`, `pgrep` and an `env` that supports `--default-signal` inside the container, so the image needs them: the default coi image has them (it ships uutils coreutils, whose `env` supports the flag), but `coi container launch` accepts any image. On an image without them the timeout does not work as described: an `env` that lacks `--default-signal` (BusyBox on Alpine, for example) rejects the option and the command does not run, and without `pgrep` (Debian slim images) the SIGKILL escalation cannot find the group, so any process of the group that ignores SIGTERM - the command included - survives. When a timeout stops the command:

- A plain exec and `--capture --format=raw` exit `124` and print `Command stopped: [exec] timeout reached`. In `raw` format coi first prints the stdout captured before the stop.
- `--capture` json: coi itself still exits `0`; the JSON reports `"exit_code": 124`, `"timed_out": true` and `"error": "command timed out after <timeout>"` (the timeout in Go's normalized form, e.g. `5m0s` for `5m`), with the output produced before the stop.

A command that ends on its own keeps its own exit code, so a `124` can also be the command's own; in JSON, `timed_out` tells the two apart. See [Exit Codes](#exit-codes).

`max_output` is the bytes coi keeps per stream and applies only with `--capture`. It is an integer, `0` or more; unset (the default) or `0` keeps everything. Above the limit coi keeps the head and the tail, the head taking the extra byte when the limit is odd, with a `[... N bytes omitted ...]` line between them; output of exactly the limit is not cut. When `max_output` is above `0` the JSON adds `stdout_truncated`, `stderr_truncated`, `stdout_total_bytes` and `stderr_total_bytes` (the totals count every byte the command wrote). For example `max_output = 10` over the 26 letters `a` to `z` gives `"stdout": "abcde\n[... 16 bytes omitted ...]\nvwxyz"`, `stdout_truncated` true and `stdout_total_bytes` 26. In `raw` format the marker is in the printed stdout, and a cut stdout also prints `coi: stdout truncated to 10 of 26 bytes ([exec] max_output)` on stderr.

An explicit `max_output = 0` in a later trusted layer or a child profile lifts a limit from an earlier one. `timeout` has no such value: a later layer can change it but not remove it. An invalid value from a config file makes `coi container exec` fail with exit `5`; from a `--profile` profile an invalid `timeout` string exits `1` and a negative `max_output` exits `5`. `coi profile info` prints the `[exec]` section when a profile of your own sets either key (a project profile's keys are dropped on load).

### Check Status

```bash
# Check if container exists
coi container exists my-container

# Check if container is running
coi container running my-container
```

`coi container exists` and `coi container running` exit `0` for yes, `1` for no and `3` when the check itself fails (see [Exit Codes](#exit-codes)).

### Container Info

```bash
# Show detailed information about a container
coi container info my-container
```

`coi container info <name>` prints what `incus info` reports for that container. For a saved session rather than a container, use [`coi info`](#session-info).

### Mount Directories

```bash
# Mount directory into container
coi container mount my-container workspace /home/user/project /workspace --shift

# Mount read-only
coi container mount my-container data /path/to/data /data --shift --readonly
```

Extra mounts are configured via config file:

```toml
# ~/.coi/config.toml
[[mounts.default]]
host = "/path/to/data"
container = "/data"

[[mounts.default]]
host = "/path/to/config"
container = "/config"
readonly = true
```

**UID/GID Remapping:** When the `code_uid` config differs from the image default (1000), Coi automatically remaps the container user's UID/GID and re-owns home directory files. This prevents "Permission denied" errors and `I have no name!` shell prompts.

### Manage `/etc/hosts` at Runtime (`coi hosts`)

`coi hosts add|list|remove <container> …` manages static host entries in a running container's `/etc/hosts`, applying firewall reachability that matches the container's network mode. The entries are cleared at the next session setup or go with a deleted container; the firewall hole is also removed when the container's network rules are torn down.

```bash
coi hosts add my-container 10.0.0.5 db.internal   # add an IP → hostname(s) mapping
coi hosts list my-container                        # list coi-managed entries
coi hosts remove my-container db.internal          # remove by hostname
```

For entries that should be present on every launch, declare them in `[[network.hosts]]` config instead — see [Static Host Entries](Static-Host-Entries) for the full reference and the per-mode reachability rules.

## Running Coi Next to Other Incus Containers

- **Container names:** `coi list`, `coi df`, `coi kill --all`, `coi shutdown --all`, `coi clean`, `coi clean --pools`, `coi attach`, `coi tmux list`, `coi snapshot list`, `coi freeze` and `coi unfreeze` act only on containers whose name starts with the container prefix: `coi-` by default, or the value of `COI_CONTAINER_PREFIX` (see [Environment Variables](Configuration#environment-variables)). The prefix must be at the start of the name, so `web-coi-db` is not a Coi container. Do not start the names of your other containers with the prefix: `coi kill --all`, for example, would delete them.
- **Profiles, networks and storage pools:** The `coi` commands do not change them. `install.sh` does: on a host with no managed network and no storage pool it runs `incus admin init --auto`, and when it creates its `zfs-pool` (or `btrfs-pool`) it sets the root disk of the `default` profile to that pool.
- **Firewall:** Coi's network-isolation rules are in its own `ip coi`, `netdev coi` and `bridge coi` nftables tables and match only Coi containers, by their IP or by their host-side veth (see [nftables Setup](nftables-Setup#key-points)). The `coi-bridge-forward` ACCEPT rules that Coi can add to the host's FORWARD chain apply to all traffic of the network they are added for (the default Incus profile's bridge, or the network a Coi container's `eth0` is attached to), including your other containers on it (see [Bridge Forwarding Rules at Launch](nftables-Setup#bridge-forwarding-rules-at-launch)).
- **`coi clean --orphans`:** Its orphan step removes a host-side veth only when Coi recorded it in `~/.coi/veths`, it has no master bridge and no Incus instance uses it (the command first offers to delete stopped containers when it finds any to delete — see [Clean Up](#clean-up)). Coi records a container's host veth when it starts the container and sets up its network. The host-side veth of every Incus instance in every project is kept, including the veths of routed and p2p NICs, which have no bridge. `coi health` counts the same veths as orphaned.
- **Veths Coi did not record:** `coi clean --orphans` keeps them. These include veths of other tools (CNI plugins, manual `ip link` pairs), veths recorded in another user's `~/.coi`, and veths of `open` mode containers on a host without nft. To remove a leftover one, see [Troubleshooting → Leftover Veth Interfaces Not Removed](Troubleshooting#leftover-veth-interfaces-not-removed).

## Exit Codes

Scripts (CI, cron) can test Coi's exit code:

| Code | Meaning | Returned by |
|------|---------|-------------|
| `0` | Success | |
| `1` | Unclassified failure | Any command, for an error that has no code of its own |
| `2` | Bad flags, arguments or format | Command checks, for example an invalid `--format` or `--slot`, `coi kill --slot`, `coi attach` with both a container name and a positive `--slot`, `coi kill --all` with container names, `coi shutdown --slot`, `coi shutdown --all` with container names, `coi freeze` with both a container name and `--slot`, or conflicting `coi run --prompt` options. Also a wrong number of positional arguments: an extra one (for example `coi build x`, `coi list foo` or `coi version x`), or no container name and no `--all` for `coi kill`, `coi shutdown` or `coi persist`. An unknown command (`coi nosuch`) and an unknown flag, long or shorthand, on any command exit `2`. A command group such as `coi container` given an argument that names no subcommand (`coi container foo`) prints `unknown command "foo" for "coi container"` and exits `2`; given no argument (`coi container`) it prints its help and exits `0`. A flag value the flag parser rejects — the wrong type (`coi shell --slot abc`) or missing (`coi shell --slot`) — exits `1`. |
| `3` | Incus is not installed, not reachable, or a check against it failed | `coi shell`, `coi run`, `coi build`, `coi image list` and `coi df`, which check Incus first. `coi shell` and `coi run` also exit `3` when the launch cannot read a container's persistent mark because Incus is unreachable at that read; another read failure has no code of its own and exits `1` (see [Container Lifecycle and Sessions - coi persist](Container-Lifecycle-and-Sessions#coi-persist)). Other commands can exit `3` when an Incus call fails because Incus is missing or its daemon does not answer: `coi image publish`, `coi image delete`, `coi image cleanup` and `coi image info` do, and so does `coi container launch` when the container fails to start. `coi container exists`, `coi container running` and `coi image exists` exit `3` when their check fails for any reason, not only Incus being missing or unreachable. `coi container stop`, `delete`, `mount`, `list`, `info` and `exec`, `coi file push` and `pull`, and `coi snapshot create`, `list`, `restore` and `delete` exit `3` when an Incus call fails because Incus is missing, its daemon does not answer, or the user may not open its socket (another refused call, for example `coi container mount` with a source that does not exist, exits `1`); `coi snapshot list --all` and `coi snapshot delete --all` exit `3` when any Incus call failed, after trying every container or snapshot (see [Snapshot Management - List Snapshots](Snapshot-Management#list-snapshots)). For `coi container exec`, a plain exec or `--capture --format=raw` exits `3`; `--capture --format=json` exits `0` and reports the failure in the JSON. See [Incus Is Not Available](Troubleshooting#incus-is-not-available). |
| `4` | The targeted container does not exist | `coi shell --container <name>` when that container does not exist, `coi freeze <name>` when no container has that name and the name starts with the container prefix, `coi container protect <name>` or `coi container unprotect <name>` when no container has that name, and `coi image publish` of a container that does not exist. Other commands can exit `4` when Incus reports `instance not found`, `coi container launch` included when the container fails to start because it is not found. `coi container stop`, `delete`, `mount`, `info` and `exec`, `coi file push` and `pull`, and the snapshot commands exit `4` when the container they target does not exist (for the snapshot commands this means a container name with the prefix or `COI_CONTAINER`; an alias matching no running container still exits `1`; for exec, see [Execute Commands](#execute-commands)). |
| `5` | The configuration could not be loaded, parsed or validated | Every command that loads the configuration. When the configuration does not load, `coi health` without `--profile` runs with the default config instead, while `coi health --profile <name>` exits `1` with `profile '<name>' not found` for any `<name>` (even `default` or `hardened`). `coi validate` and `coi schema` do not load it. |
| `6` | The container's Incus network had no free address for it | `coi shell`, `coi run` (a fresh container and the restart of a persistent one), `coi container start` and `coi container launch`, when all 5 start attempts fail on the container's network device and the last one finds no free address. The error reports `incus network address pool exhausted after 5 start attempts: ...` and coi tries to log the network's DHCP leases. Before each wait, coi saves and deletes certain stopped `coi-*` containers to free their addresses (see [Slot Allocation](Container-Lifecycle-and-Sessions#slot-allocation)). When the last attempt fails on the network device for another cause, coi ends with Incus's own error and exits `1`. |
| `7` | A started container never got an IPv4 address, despite a DHCP renewal and one restart | `coi shell`, `coi run`, `coi container start` and `coi container launch`: after 10 s without an address coi asks the container's eth0 for a new lease, waits on to 30 s, then restarts the container once - only when that command started it; one that was already running is never restarted - and waits again. When the address still never arrives, coi logs the guest's eth0 state and the network's DHCP leases and exits `7`. For `coi container start` and `coi container launch` this holds only for a container whose name starts with the container prefix: any other name is not waited on. `coi hosts add` exits `7` when the container has no address. In `open` or `learn` mode with `block_metadata_endpoint = false` no wait is needed. |
| `124` | A runtime limit stopped the container or command | `coi run`, when `[limits.runtime] max_duration` stopped the container, whatever the command returned. With `--prompt`, `--prompt-file` or `--prompt-name`, also when coi fails while it prepares the agent after the limit is reached. See [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop). `coi container exec`, when `[exec] timeout` stopped the command: a plain exec and `--capture --format=raw` exit `124`, and `--capture` json reports it in `exit_code` (see [Execute Commands](#execute-commands)). |

`coi run` exits with the command's exit code (with `--prompt`, `--prompt-file` or `--prompt-name`, the agent's) unless `max_duration` stopped the container, so a `2`-`7` or `124` from `coi run` can also come from the command. `coi container exec` exit codes: see [Execute Commands](#execute-commands). A flag or config error (for example `--tty` with `--capture`) exits with the matching code from the table above (2, 5 or 1) and prints the error on stderr, in both formats. A bad `--env` name is checked when coi prepares the command: `json` exits `0` with the `invalid environment variable name` text in `error`, `raw` exits `1` with no output. `coi container exists`, `coi container running` and `coi image exists` exit `1` for "no" and `3` when the check itself fails (for example when Incus is not reachable), so a failed check is not reported as `1`. `coi validate profile` exits `1` for an invalid profile, and `coi attach` exits `1` when `tmux attach` fails in the container. `coi health` uses its own codes: see [System Health Check](System-Health-Check#exit-codes).

## Use Cases

- **Automation** - Script container operations for CI/CD
- **Debugging** - Direct container access for troubleshooting
- **Custom workflows** - Build specialized container workflows
- **Testing** - Create test environments programmatically

## See Also

- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How containers start, stop, and resume
- [Tmux Automation](Tmux-Automation) - Automating session interaction
- [File Transfer](File-Transfer) - Transferring files to and from containers
- [Snapshot Management](Snapshot-Management) - Saving and restoring container state
