# Container Lifecycle and Sessions

Understanding how containers and sessions work in Coi.

## How It Works Internally

1. Containers are always launched as non-ephemeral (persistent in Incus terms)
   - This allows saving session data even if the container is stopped from within (e.g., `sudo shutdown 0`)
   - Session data can be pulled from stopped containers, but not from deleted ones

2. **Inside the container**: `tmux` → `bash` → `<ai-tool>`
   - When the AI tool exits, you are dropped to bash
   - From bash you can: type `exit`, press `Ctrl+b d` to detach, or run `sudo shutdown 0` (not in a session without sudo; see the notes under [Quick Task](#quick-task-default-mode) and [Long-Running Project](#long-running-project-persistent-mode))

3. **On cleanup** (when you exit/detach):
   - Session data (tool config directory) is saved to `~/.coi/sessions-<tool>/`; a save that fails keeps the previous saved copy, and a save that stops early replaces it with what it pulled (see the next item)
   - coi saves the directory in one stream from a running container. When that is unavailable (for example the container is stopped), it falls back to `incus file pull`. In a running container the fallback skips FIFOs, sockets and devices, which are never session data. An entry the pull is stuck on for 15 seconds, or cannot open (a socket in a stopped container), is skipped with a warning. After 2 minutes of such waits, more than 16 entries that cannot be opened, or 30 minutes in total, the save stops. What it pulled up to then becomes the saved copy and replaces the previous one, even when that is only the empty tool config directory; only when not even that directory was pulled does the save fail and keep the previous copy. Each way has an 8 GiB limit on file content and a 500,000-entry limit. Past either, the one-stream save gives up and coi falls back to the file pull. Past 8 GiB the file pull fails and keeps nothing on the host, so the save fails and keeps the previous copy. Past 500,000 entries the file pull can stay under the limit (it counts only the entries it creates on the host), and then the save succeeds unless one of the rules above stops it; if it too passes 500,000 entries, it keeps nothing and the save fails and keeps the previous copy
   - If persistent mode is NOT enabled: the container is deleted after saving only if it was stopped (`close` / `sudo poweroff`); after `exit` or a detach it is left running (reconnect with `coi attach` after a detach, open a bash shell in the workspace with `coi attach --bash` after `exit`, stop with `coi shutdown`)
   - If the container's persistent mark (`user.coi.persistent`) cannot be read although the container could be checked (a transient Incus error; when Incus is unreachable at cleanup the item below on Incus being unreachable applies), a stopped or frozen container of a non-persistent session is kept instead of deleted, with `Warning: cannot read the persistent mark of container <name>: <reason> - keeping the container; nothing was deleted`; the session save still runs first, and a container that is still running is left running as before. With `[container] keep_on_failed_save = true` and a failed save, the kept-container report below applies instead
   - When another coi process is saving, deleting or starting the same slot-named container (`coi-<hash>-<slot>`) at session end, cleanup waits up to 60 seconds for it; if that wait expires, coi saves the session and leaves the container untouched (no stop, no delete), with `Warning: another coi is still saving, deleting or starting <name> after 1m0s: leaving the container untouched`. The other process then decides the container's fate: a start retry starts it, a cleanup or `coi clean` can delete it. This applies only while the container still exists; the save runs first and can fail as on any session end
   - If coi cannot reach Incus at cleanup, it leaves the container untouched and does not save the session data; when Incus is back, use `coi attach` or `coi shell --resume`
   - If saving the session data fails (for example the host disk is full), a stopped non-persistent container is still deleted by default unless an exception above keeps it (an unreadable persistent mark) or it is delete-protected (an expired cleanup-lock wait leaves it untouched instead), and the conversation since the last saved copy is lost; the message names why the save failed. With `[container] keep_on_failed_save = true` (config or profile), coi keeps the stopped container instead and prints how to save it later (fix the cause, then `coi shell --resume=<session-id>` with the session id it prints; the printed command can also include `--profile <name>`, see [Resource and Time Limits](Resource-and-Time-Limits#restarting-a-coi-shell-session-at-max_duration)) or remove it (`coi kill <container>` or `coi clean`; with [`[clean] stopped_older_than`](Container-Operations#clean-up) set, `coi clean` deletes it only once its last start is older than that). A kept container uses disk until it is removed.
   - If persistent mode is enabled (`[container] persistent = true` in config or profile): container is kept for reuse
   - When the session ends while the container is frozen (paused), cleanup reports it as frozen, not stopped: `Container kept (frozen) - run 'coi unfreeze <name>' to resume it` for a kept persistent container, or `Container was frozen, removing...` for an ephemeral one that is deleted. A kept frozen container stays frozen, and an ephemeral one is force-deleted (Incus force-stops it first)
   - If `coi shell` setup fails (for example at the container start) or is interrupted (Ctrl+C or `SIGTERM`) after it created or restarted the container but before setup finished, coi clears the container's [host-side immutable bits](Security-Best-Practices#host-side-immutable-protection) and undoes the start: a container this launch created is deleted (`Launch failed, removing the container...`), unless it is delete-protected (`[container] delete_protection = true`, see [Container Operations - Start/Stop/Delete](Container-Operations#startstopdelete)); a delete-protected container, or a stopped container this launch restarted, is kept; when it is running, coi stops it (`Launch failed, stopping the container (kept)...`). After a signal, the message starts with `Launch interrupted` instead. A container that was already running when `coi shell` attached to it is left as it is, unless the failure is the open or learn mode network setup (for example the metadata endpoint cannot be blocked): then coi stops it and keeps it, unless it is ephemeral (Incus deletes an ephemeral container when it stops); if the stop fails, the command ends with `failed to setup network isolation (...), and failed to stop the container: <reason>`. Session data is not saved. When that undo cannot check, delete or stop the container, it prints a `Warning:` line (`could not check container`, `Failed to delete container` or `Failed to stop container`) and the container is left: see [Troubleshooting - Leftover Container After a Failed or Interrupted Launch](Troubleshooting#leftover-container-after-a-failed-or-interrupted-launch)
   - When the check for the `code` user fails (an Incus error, or `id` not working in the container), `coi shell` and `coi run` stop with the error
   - Cleanup is protected by `sync.Once` to prevent race conditions between signal handlers and deferred cleanup

4. **Docker/Compose support**: Session containers automatically get Docker support flags (`security.nesting`, `security.syscalls.intercept.mknod/setxattr`) applied before the container starts, unless Docker support is disabled via `[container] docker = false`, `[security] reduce_kernel_surface`, `[security] passwordless_sudo = false`, or the built-in `hardened` profile. Docker and Docker Compose then work out of the box only when the image has Docker installed, as [`coi-default`](Image-Management#base-image) and images built on it do (for other images, see [Image Management - Creating Custom Images](Image-Management#creating-custom-images)).

## Effective Grants at Startup

`coi shell` prints the session's effective grants to stderr, just before `Starting session...`: by default in one block headed `Effective grants:`, with `--json` as one JSON line (see [JSON Output](#json-output---json)). Each row of the block names one kind of grant:

- **Workspace**, **Mounts** (read-only or read-write), **Protected** (the number of read-only paths, for example `12 path(s) (read-only)`; `--json` lists each path) and **Masked** (hidden paths, only when any)
- **Network** (the mode and what it lets through, for example `host services allowed (allow_host_access)`) and **Ports** (only when any are published)
- **Sockets** (host sockets attached to the container, including the SSH agent)
- **Env** (environment variables by name, never their values)
- **Tool config** and **Credentials** (files copied from the host, only when any)
- **Agent** (`runs as root` or `non-root`, Docker `available` or `unavailable`). The session runs as the `code` user when the container has one, and as root when the image has none
- **Limits** (resource limits, only when any are set)
- **Risk** (not a grant: the grants that form an exfiltration risk, only when there is one; see below)

An empty Workspace, Mounts, Protected, Sockets or Env row shows `none`. The block shows what this session was granted, not what the config asks for: mounts, protections and sockets are read back from the container's devices, so a reused container's leftover mounts and socket devices are listed, and a protected path coi refuses with a warning is not counted (see [Security Best Practices - How It Works](Security-Best-Practices#how-it-works)). The **Agent** row's Docker state is read back from the container the same way: it says `unavailable` when the container has no nesting or has the denies that `[security] reduce_kernel_surface` applies, and `available` otherwise. The row does not check the image: on an image without Docker installed it still says `available` (see [Docker/Compose support](#how-it-works-internally)). When the container's Docker state differs from what the config asks for, the row says why in parentheses, for example `Docker available (config disables it; restart the container to apply)`. If coi cannot read the container's devices, the Mounts, Protected and Masked rows fall back to what the config asks for, and the Mounts row says so; the Sockets row falls back to the sockets this session forwarded, and the Agent row's Docker state falls back to what the config asks for. `coi run` does not print this block.

coi counts three legs of an exfiltration risk: private data the agent can read, public egress, and content the agent reads that can steer it to send the data out. The third leg is not a grant: any page, issue or dependency the agent reads can carry it, so coi takes it as always present. The **Risk** row is the last row. It shows only when the session also has the other two legs:

- **Private data**, any of: the **Tool config** files (`tool config`), the **Credentials** files (`credentials`), the **Mounts** (`mounts`; the workspace is not a mount), the **Sockets** (`sockets`; including the SSH agent), and the variables whose value comes from the host through `forward_env` or from `env_commands` (`host env`). Other **Env** variables do not count.
- **Public egress**: network mode `restricted`, `open` or `learn` (`public egress (<mode>)`). `allowlist` and `none` modes have no egress leg, so they show no Risk row.

The row lists each leg with its grants (files by name, mounts and sockets by container path, variables by name), then how to remove a leg:

```text
  Risk         exfiltration: tool config (.credentials.json, .claude.json) + credentials (credentials) + public egress (restricted)
               content the agent reads can steer it to send these out; remove a leg: [network] mode = "allowlist", or grant less
```

### JSON Output: `--json`

With `--json`, `coi shell` prints the report as one JSON line on stderr in place of the text block. An orchestrator can store it as a record of what each session can reach. The line has the same sections as the text block, with `snake_case` keys. Like the text block, it lists paths and variable names, never values or file content. It reports the grants; it does not change or enforce them.

```bash
coi shell --background --json
```

For example, a session in `restricted` mode with the default network settings, the workspace mounted, `.git/hooks` protected and nothing else granted prints this (wrapped here for reading; coi prints it on one line):

```json
{
  "workspace": {"host_path": "/home/u/proj", "container_path": "/workspace", "readonly": false},
  "mounts": [],
  "devices_unread": false,
  "protected": [".git/hooks"],
  "masked": [],
  "network": {"mode": "restricted", "allowed_domains": null, "lan": "blocked", "metadata_endpoint": "blocked",
    "host_access": false, "allowed_ports": null, "dns_servers": null, "hosts": []},
  "ports": [],
  "sockets": [],
  "env": {"launch": "started", "tool": [], "from_host": [], "env_commands": [], "configured": [], "container": []},
  "tool_files": [],
  "credentials": [],
  "leftovers_unchecked": false,
  "agent": {"run_as_root": false, "docker_available": true},
  "limits": [],
  "exfiltration_risk": []
}
```

Empty and unset values:

- An empty list is `[]`, except in `network`, where an unset value can be `null`. `workspace` is `null` when the container has no workspace device, and `max_duration` is left out when no maximum is set.
- In `network`, a setting the mode does not enforce is `null`. For example: `lan`, `host_access`, `allowed_ports` and each host's `ports` in `open` mode, `allowed_domains` outside `allowlist` and `none` modes, `dns_servers` outside `restricted` mode. `allowed_ports`, `dns_servers` and a host's `ports` are also `null` when none are set.

`exfiltration_risk` lists the legs of the [Risk row](#effective-grants-at-startup) as `{"kind": ..., "items": [...]}` objects, and is `[]` when the text block shows no Risk row. The kinds are `tool_files`, `credentials`, `mounts`, `sockets`, `host_env` and `egress`. The items are the host paths of the files, the container paths of the mounts and sockets, the variable names, and the network mode for `egress`. For example, a session in `open` mode with one credentials file and one mount:

```json
"exfiltration_risk": [
  {"kind": "credentials", "items": ["/home/u/.aws/credentials"]},
  {"kind": "mounts", "items": ["/shared"]},
  {"kind": "egress", "items": ["open"]}
]
```

`devices_unread` is `true` when coi could not read the container's devices and `mounts`, `protected` and `masked` show what the config asks for; `sockets` then lists the sockets this session forwarded and `agent.docker_available` shows what the config asks for. `leftovers_unchecked` is `true` when coi could not check a reused or resumed container for files that earlier sessions copied in, so `credentials` and `tool_files` list only this launch's copies.

`agent.docker_note` carries the same text the [Agent row](#effective-grants-at-startup) shows in parentheses when the container's Docker state differs from what the config asks for, for example `config disables it; restart the container to apply`. It is left out when the state matches the config, and when `devices_unread` is `true`.

## What Gets Preserved

| Mode | Workspace Files | AI Tool Session | Container State |
|------|----------------|-----------------|-----------------|
| **Default (ephemeral)** | Always saved | Always saved | Deleted on `close`/poweroff (kept running after `exit`/detach) |
| **Persistent (`persistent = true`)** | Always saved | Always saved | Kept |

## Session vs Container Persistence

### `--resume` Flag

Restores the AI tool conversation in a fresh container:

- Use when you want to continue a conversation but do not need installed packages
- Container is recreated, only tool session data is restored
- **Stopped leftover container**: after a host reboot or a killed coi, a non-persistent session's container can be left stopped, holding the session's latest turns. Every `coi shell` launch that removes such a container, with or without `--resume`, first saves its session data into the saved session that last ran in it, of any tool:
  - When you resume that session, coi resumes from the new copy. If the save fails, or coi cannot read when the container was created, coi keeps the container and the older saved copy and stops with an error: run `--resume` again, or remove the container with `coi kill <container>` to resume from the older copy
  - On any other launch, a failed save prints a warning and is written to the [session log](Session-Logs); coi removes the container and goes on with the launch. The conversation since that session's last saved copy is lost
  - When the session that ran in the container saved nothing (its setup failed) or was resumed on another slot since, coi removes the container unsaved. If an older saved session ran in a container of the same name, coi prints a line saying so, also written to the session log. coi also removes the container unsaved, with that line, when it cannot read when the container was created, unless you resume the session that last ran in it
- **Profile auto-restore**: The profile used when the session was originally created is automatically restored - no need to pass `--profile` again. Two sources win over the restored profile: an explicit `--profile` on resume, and the profile saved for a container alias when you resume through `coi shell <alias>`. See the [profile precedence table](Profiles#selecting-the-profile-a-bare-coi-uses-defaults-profile). One exception: when the restored profile came from `--profile` or a container alias and selects a different tool than your config does, pass it again on the resume (with `--profile`, or through the same alias). Without it, `coi shell --resume=<id>` fails with `session '<id>' not found`, and a bare `coi shell --resume` sees only the configured tool's sessions.
- **Two forms**: `coi shell --resume` alone resumes the latest saved session of the workspace; `coi shell --resume=<id>` resumes the session `<id>` (`coi list --all` lists the saved session IDs, see [Container Operations](Container-Operations)). `--continue` is an alias of `--resume` and takes the same two forms.
- **`--resume` and `--continue` together**: a session ID wins over a flag without one, in either order, so `coi shell --resume=<id> --continue` resumes `<id>`. When both flags name different IDs, `--resume` wins. coi prints a warning on stderr naming the session it resumes and the flag it ignores, for example `Warning: resuming session <id> from --resume; ignoring bare --continue`; the same ID in both flags prints none. If the session does not exist, coi fails with `session '<id>' not found` and prints no warning.
- **Workspace-scoped**: Only finds sessions from the current workspace directory (security feature) — unless `session_name` is set: named sessions find their saved sessions by NAME from any workspace location (see [Named Sessions](#named-sessions-session_name))

**Restart at `max_duration`**: with `[limits.runtime] restart_on_max_duration = true`, a `coi shell` still running in your terminal when `max_duration` stops its container resumes the session on the same slot. For Claude and Codex, coi starts a new session on that slot instead when it finds no conversation in the session's saved data. A persistent container is started again; an ephemeral one is replaced by a new container. A session you detached from, `coi attach`, `coi shell --background` and `coi run` are not restarted. See [Resource and Time Limits](Resource-and-Time-Limits#restarting-a-coi-shell-session-at-max_duration).

### Persistent Mode (`[container] persistent = true`)

Keeps the entire container with all modifications:

- Use when you have installed tools, built artifacts, or modified the environment
- `coi attach` reconnects to the same container with everything intact, but only while it runs and its tmux session is alive; after `exit` that session is gone, so use `coi attach --bash` for a bash shell in the workspace; once the container is stopped (for example by `close`), start it again with `coi shell`
- Set it in the project's `./.coi/config.toml`, your user config, or a profile — there is no CLI flag
- On `--resume`, an explicitly configured `persistent` wins over the resumed session's saved mode, so config can convert a session's persistence; when unset, the saved mode is inherited
- A stopped persistent container gets the current `[limits]` when `coi shell` or `coi run` starts it again; a running one keeps its limits (see [When Limits Apply](Resource-and-Time-Limits#when-limits-apply))
- With `[tool] memory = "fresh"`, each new `coi shell` session in the reused container starts without the tool's earlier conversation history and memory; installed packages, files and settings stay. coi removes the tool's memory files in the container (claude and codex; for goose only its memory extension's memories, goose's sessions stay; for a declared tool, its `memory_paths`); the saved sessions on the host are kept. `coi run` keeps the tool's memory. `--resume` brings back the resumed session's memory, as far as its saved session holds it. When the tool has memory files and the resumed session's saved copy holds none of them (or one of them cannot be read), coi removes and restores nothing and keeps the memory already in the container; the launch continues. coi prints `Warning: No saved memory found for session <id>; keeping the memory already in the container`. The saved copy holds none when, for example, it has no tool config directory (coi was killed, the host rebooted, or Incus was unreachable before the memory was ever saved), or its tool config directory holds only settings or is empty. The same keeping happens when the memory in the container belongs to the resumed session and is newer than its saved copy (for example coi was killed before it saved again): restoring the older saved copy would drop the turns since, so coi keeps the container's memory and prints `Warning: The container holds memory newer than the saved copy of session <id>; keeping the memory already in the container`. When coi cannot compare the two, it keeps the container's memory too and prints `Warning: Could not compare the container's memory with the saved copy of session <id>; keeping the memory already in the container`. Memory that belongs to another session is still replaced by the saved copy. A session still running in the container is attached to as it is, and so is a container named with `--container`. When a new session removed the memory, the built-in sandbox context tells the agent so; with a custom `context_file` from trusted-scope config the agent is not told (see [Sandbox Context File](Sandbox-Context)).

### `coi persist`

Converts one or more ephemeral containers to persistent mode:

```bash
# Convert a specific container to persistent (keeps it on exit)
coi persist <container-name>

# Convert all containers (with confirmation)
coi persist --all

# Skip the confirmation
coi persist --all --force    # or -f
```

coi asks for confirmation with `--all` and when you name more than one container; `-f`/`--force` skips it.

The change applies to a session that is still running in the container: `close` or `sudo poweroff` in it keeps the container (stopped), and the saved session keeps persistent mode for `--resume`. With no `[container] persistent` in config, the next `coi shell` (also with `--slot` or `--resume`) or `coi run` restarts the persisted container instead of replacing it; an explicit `persistent = false` wins. When the mark cannot be read, `coi shell --slot N`, `coi shell --resume` and `coi run --slot N` stop with `cannot read the persistent mark of container <name>: <reason>` before anything is deleted, and exit `3` when Incus becomes unreachable after the launch's initial Incus check; the mark is read only when `[container] persistent` is not set and the launch is not already persistent. At the end of a non-persistent `coi run`, an unreadable mark makes coi stop the container instead of deleting it, with a warning: the container is kept only if `coi persist` marked it (Incus deletes a container that was never persisted when it stops); if the stop fails, the warning says the container may still be running and names `coi container stop <name>`.

After `coi persist`, `coi list` shows the container as `(persistent)` (see [List Containers](Container-Operations#list-containers)).

This is useful when you started an ephemeral session but later decide you want to keep the container (e.g., after installing tools or setting up the environment).

## SSH Agent Forwarding

Forward your host's SSH agent into the container so git-over-SSH works without copying private keys:

```toml
# ~/.coi/config.toml
[ssh]
forward_agent = true
```

The host's `SSH_AUTH_SOCK` is bridged into the container at `/tmp/ssh-agent.sock` via an Incus proxy device. Coi automatically sets `SSH_AUTH_SOCK` inside the container and includes retry logic to handle an Incus race condition where proxy devices on freshly-launched containers may not create the listen socket immediately.

**Key points:**

- Disabled by default (opt-in for security)
- Trusted-scope only: `forward_agent = true` is ignored (with a warning) in a project config or project profile; set it in `~/.coi/config.toml`, a profile under `~/.coi/profiles/` or `$(dirname $COI_CONFIG)/profiles/`, or the `COI_CONFIG` file
- Gracefully skips if no SSH agent is running on the host
- Works with both ephemeral and persistent containers
- When a session reuses a container (a persistent one, one named with `--container`, or a running one resumed with `--resume`, also while another session runs in it), coi removes the SSH agent's proxy device (`ssh-agent`) and each `[[sockets]]` proxy device that the config does not ask for
- A `[[sockets]]` entry that coi ignores as untrusted (from a project config or project profile without `coi trust` or `COI_TRUST_ALL=1`, see [Configuration](Configuration#what-you-can-set-in-coiconfigtoml)) counts as not asked for
- A proxy device the config asks for is kept when unchanged, replaced when changed, and removed when its host socket is missing, not accessible, or not a Unix socket
- If coi cannot list the container's devices or remove one, it prints a warning and the device stays attached

## Environment Variable Forwarding

Selectively forward host environment variables into the container by name:

```toml
# ~/.coi/config.toml
[defaults]
forward_env = ["ANTHROPIC_API_KEY", "GITHUB_TOKEN", "AWS_ACCESS_KEY_ID"]

# Static environment variables (always set)
[defaults.environment]
RUST_BACKTRACE = "1"
NODE_ENV = "development"
```

**Key points:**

- Values are read from the host at session start - never stored in config files
- Trusted-scope only: `forward_env` is ignored (with a warning) in a project config or project profile; set it in `~/.coi/config.toml`, a profile under `~/.coi/profiles/` or `$(dirname $COI_CONFIG)/profiles/`, or the `COI_CONFIG` file
- In the tmux session of `coi shell`, forwarded variables are passed via `tmux new-session -e` and `tmux set-environment`. Coi writes these tmux commands to temporary files in the container that only the user the AI tool runs as can read (mode 0600), runs them from those files and then removes them, so no forwarded value appears in the command line of any process in the container, tmux included. The values propagate to new tmux windows/panes. `coi run` and `coi shell` without tmux start no tmux session and use neither these tmux commands nor the temporary files
- No forwarded value goes on the host `incus` command line either: `coi run` and `coi shell` without tmux pass the variables to the container in a file in its `/tmp` that only the user the AI tool runs as can read (mode 0600), deleted before the command starts
- Missing variables produce a warning but do not fail the session
- Config values from different levels are merged (deduplicated)
- Profile-level `environment` vars are also applied

## Stopping Containers

### From Inside the Container

- `exit` in bash → exits bash but keeps container running (use for temporary shell exit)
- `Ctrl+b d` → detaches from tmux, container stays running
- `close` or `sudo poweroff` → stops container, session is saved, then container is deleted (or kept in persistent mode). Coi tells `exit` from `close` immediately on leaving the session; if the image's `close` and `poweroff` commands do not mark the shutdown request, it needs a short extra check (~1.5 s). The `close` command is a safe alias for `poweroff` that only exists inside Coi containers, preventing accidental host shutdowns if typed outside the container.

**Note:** In a session without sudo (`[security] passwordless_sudo = false`), `close` and `poweroff` print `no sudo in this session; exit the tool or run 'coi shutdown' on the host` and exit with status 1. If they fail with a sudo error instead, the image was built without this check: rebuild it with `coi build --force` to get the check and the fast exit detection (see [Old Image After Coi Update](Image-Management#old-image-after-coi-update), and [Base Image](Image-Management#base-image) for profile images). A persistent container keeps its image until it is recreated (see [Running a Different AI Tool in the Same Container](#running-a-different-ai-tool-in-the-same-container)), and `coi shutdown` deletes it: see the note under [Long-Running Project](#long-running-project-persistent-mode). A delete-protected container is kept until `coi container unprotect` (see [Container Operations - Start/Stop/Delete](Container-Operations#startstopdelete)); a protection key set through an Incus profile must be removed from that profile.

When `coi shell` in persistent mode reuses its container, running or stopped, or `coi run` in persistent mode restarts it, coi compares the image the container was created from with the image its alias names now. When the alias was rebuilt since (for example with `coi build --force`), coi warns:

```text
Warning: container <name> runs an older build of image <alias> (the image was rebuilt after the container was created); to use the new image, run 'coi shutdown <name>', then start again to recreate it
```

There is no warning for a container entered with `--container`, for a session with `[container] persistent = false` (even when it resumes, with `--resume`, a running container marked persistent), for a container without `user.coi.image` (the Incus config key in which coi records the alias when it creates the container), or when the alias no longer exists. `coi list` marks every container whose alias was rebuilt, also those that get no warning (see [List Containers](Container-Operations#list-containers)). To recreate the container, see [Running a Different AI Tool in the Same Container](#running-a-different-ai-tool-in-the-same-container).

### From Outside (Host)

- `coi shutdown <name>` → graceful stop, then delete (60s grace window by default); a delete-protected container is stopped and kept unless it is ephemeral; see [Shut Down Containers](Container-Operations#shut-down-containers)
- The grace window is config, not a flag: `[container] shutdown_timeout = 30`
- `coi shutdown --all` → graceful stop all containers (with confirmation)
- `coi shutdown --all --force` → graceful stop all without confirmation
- `coi close` → accepted alias for `coi shutdown`, identical flags and all (e.g. `coi close --all`). It echoes the in-container `close` verb: for the usual ephemeral container the two match (both end with the container gone), but for a persistent container they differ — the in-container `close` keeps it (stopped, reused next session) whereas `coi shutdown`/`coi close` deletes it (a delete-protected one is kept until `coi container unprotect`; a protection key set through an Incus profile must be removed from that profile). Shells will not tab-suggest `close`, since completion covers command names only, not aliases.
- `coi kill <name>` → force stop and delete immediately; a delete-protected container is stopped and kept unless it is ephemeral
- `coi kill --all` → force stop and delete all containers (with confirmation); a delete-protected container is stopped and kept unless it is ephemeral
- `coi kill --all --force` → force stop all without confirmation
- `coi freeze` → freeze (pause) a running container; see [Freeze Containers](Container-Operations#freeze-containers)
- `coi unfreeze` → unfreeze a paused container (e.g., after security monitor auto-pause)


## Slot System

A slot is a numbered container instance within one session identity — a workspace, or a named session ([Named Sessions](#named-sessions-session_name)). Slots let you run multiple independent AI sessions in parallel, each with its own isolated home directory, installed packages, and conversation history.

### Container Naming

Coi derives a short hash from your workspace path (or from `[container] session_name`, when set) and uses it in the container name:

```text
coi-abc12345-1    # first slot
coi-abc12345-2    # second slot
coi-abc12345-3    # third slot
```

Without `session_name`, the same workspace path always gets the same hash; a path through a symlink is a different path and gets a different hash. One workspace launched with and without `session_name` gets two hashes and so two separate containers. coi applies `session_name` from trusted scope only (see [Named Sessions](#named-sessions-session_name)).

### Slot Allocation

Slots are allocated automatically when you run `coi shell`:

- coi restarts a stopped container when `[container] persistent` allows it:
  - `persistent = true`: the stopped container on the lowest slot
  - `persistent` not set: the stopped container on the lowest slot that is marked persistent (by [`coi persist`](#coi-persist) or a persistent launch)
  - `persistent = false`: no container is restarted
- Otherwise coi creates the lowest slot with no container (running or stopped) for the session identity: slot 1 when the session identity has no container, slot 2 when slot 1 has one, slot 3 when slots 1 and 2 have one

By default slots are allocated automatically — each `coi shell` in a new terminal picks the next available number. You can also pin a specific slot with `--slot N` (`0` means auto-allocate). coi uses slot N unless its container is running, also when N is above 10. If it is running, coi takes the next slot up to 10 that has no container (running or stopped), else the lowest such slot from 1, and prints `Slot N is occupied, using slot M instead`. It fails only when all 10 slots have a container (`all 10 slots are in use`). Automatic allocation also stays within slots 1–10. [Port publishing](Port-Publishing#how-allocation-works) works only on slots 1–10.

Launches of one session identity share a launch lock: started at the same moment (`coi shell` or `coi run`, e.g. from a script), they take turns picking a slot until each one's container is up, so every launch gets its own container. A launch that has to wait prints `Waiting for another coi launch of this workspace to pick its slot...`; Ctrl-C cancels the wait. The lock is keyed on the identity — the launch's `[container] session_name`, when it has one, else its workspace path ([Container Naming](#container-naming)) — so two workspaces with the same name wait on each other, and one workspace launched with and without a name does not ([Named Sessions](#named-sessions-session_name)). The [container prefix](Container-Operations#running-coi-next-to-other-incus-containers) is part of the lock too, so launches under different `COI_CONTAINER_PREFIX` values never wait on each other ([Environment Variables](Configuration#environment-variables)).

When a container start fails on its network device, `coi shell`, `coi run`, `coi container start` and `coi container launch` make up to 5 start attempts over about two minutes, waiting 10, 20, 30 and 40 seconds between them and logging each one. When the cause is specifically that the bridge's address pool has no free address — a stopped container holds its address until it is deleted, and stale leases expire only with time — each wait is also preceded by saving and deleting stopped `coi-*` containers, because deleting them is what frees their addresses. The candidates are the stopped `coi shell` and `coi run` containers that are not persistent, in any workspace. A container launched without `[container] persistent` is not persistent, except with `[container] delete_protection = true`, on the resume of a session saved as persistent, or when the launch restarts a container marked persistent (see [Persistent Mode](#persistent-mode-container-persistent--true)). coi keeps a container that is persistent (also one marked with `coi persist`), one with no `user.coi.persistent` key (for example from `coi container launch`), a non-persistent container protected with `coi container protect` (Incus refuses the delete and coi prints a warning), one whose session save fails or whose creation time cannot be read, and one whose launch or cleanup is in progress. A candidate is deleted at once when no saved session belongs to it or it was created after its session's last save; otherwise coi saves its session first and deletes it only when the save succeeds. If every attempt fails with no free address, the command exits `6` (see [Exit Codes](Container-Operations#exit-codes)); any other network-device failure ends with Incus's own error and exits `1`.

### What Is Isolated Per Slot

Each slot gets its own:

- Home directory (`/home/code`)
- Installed packages and system state
- Running processes
- AI tool conversation history

Slots launched from the same workspace share the same workspace mount — they read and write the same project files.

### Aliases and Slots

When a container alias is configured, every slot's container keeps its normal `coi-<hash>-<slot>` name; the alias (with an optional `-N` slot suffix) is just a way to address it:

```bash
# Config: alias = "myproject"
coi shell    # → coi-<hash>-1 (addressable as myproject-1)
coi shell    # → coi-<hash>-2 (addressable as myproject-2)
coi shell    # → coi-<hash>-3 (addressable as myproject-3)

# Attach by alias
coi attach myproject      # the one running slot; with several running, fails and lists them
coi attach myproject-1    # slot 1
coi attach myproject-2    # slot 2
```

An alias name may itself end in `-N` (for example `app-2`). coi tries the whole argument as an alias first: `<alias>-N` addresses slot N of `<alias>` only when no alias has the whole name. What counts as "an alias has the whole name" depends on the command:

- Commands that address a running container (`coi attach`, `coi kill` and the like) check the aliases of running containers and `~/.coi/aliases.json`. If `aliases.json` exists but cannot be read or parsed, they never read `-N` as a slot: the whole argument is the alias.
- `coi shell <alias>` checks `~/.coi/aliases.json` and the `[container] alias` in the current directory's `.coi/config.toml`. If `aliases.json` exists but cannot be read or parsed, `coi shell` fails. A current-directory `.coi` owned by neither the current user nor root is not read, so its alias is not used (see [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration)).

Slots start at 1, so `-0` is never a slot suffix: `app-0` is always read as a whole alias name.

### Managing Multiple Slots

```bash
coi list              # shows all slots with their names and status
coi list --running    # only slots whose container is Running (also --stopped,
                      # or --status <any Incus state>)
coi shutdown --all    # gracefully shut down all running slots
coi kill myproject-2  # force-stop a specific slot by alias
coi attach --slot 2   # attach to slot 2 of the current workspace
```

`coi attach` with neither a name nor `--slot` looks only at running Coi containers: those whose name starts with the [container prefix](Container-Operations#running-coi-next-to-other-incus-containers), `coi-` by default. With exactly one running, it attaches to it. With none, it prints `No active sessions`; with several, it lists them.

Give `coi attach` either one container name or a positive `--slot`, not both: `coi attach <name> --slot N` exits `2`, and so does a negative `--slot`. If `tmux attach` fails in the container, `coi attach` prints `No tmux session found in container.` and exits `1`; if the container still runs, it also suggests `coi attach <name> --bash`.

`coi attach` sets only `TERM`, for the `tmux attach` it runs in the container, and that value stays on the host `incus` command line.

## Example Workflows

### Quick Task (Default Mode)

```bash
coi shell                    # Start session with default AI tool
# ... work with AI assistant ...
sudo poweroff                # Shutdown container → session saved, container deleted
coi shell --resume           # Continue conversation in fresh container
```

**Note:** `exit` in bash keeps the container running - use `sudo poweroff` or `sudo shutdown 0` to properly end the session. Both require sudo but no password. With `[security] passwordless_sudo = false` (as in the built-in [`hardened` profile](Profiles#built-in-hardened-profile-safe-open-for-untrusted-repos)) there is no sudo: exit the tool and run `coi shutdown` on the host instead.

### Long-Running Project (Persistent Mode)

```toml
# ./.coi/config.toml
[container]
persistent = true
```

```bash
coi shell                    # Start persistent session (per config above)
# ... install tools, build things ...
# Press Ctrl+b d to detach
coi attach                   # Reconnect to same container with all tools
coi attach --bash            # Or open a bash shell in the workspace instead of the tmux session
sudo poweroff                # When done, shutdown and save
coi shell --resume           # Resume with all installed tools intact
```

**Note:** In a session without sudo (`[security] passwordless_sudo = false`), `sudo poweroff` does not work, and `coi shutdown` deletes the persistent container (a delete-protected one is kept until `coi container unprotect`; a protection key set through an Incus profile must be removed from that profile). Leave the session with `exit` or `Ctrl+b d` instead: the session is saved and the container keeps running. Then stop it on the host with `coi container stop <name>` (see [Start/Stop/Delete](Container-Operations#startstopdelete)); the stopped container is kept for the next session.

### Parallel Sessions (Multi-Slot)

```bash
# Terminal 1: Start first session (auto-allocates slot 1)
coi shell
# ... working on feature A ...
# Press Ctrl+b d to detach (container stays running)

# Terminal 2: Start second session (auto-allocates slot 2)
coi shell
# ... working on feature B in parallel ...

# Both sessions share the same workspace but have isolated:
# - Home directories (~/slot1_file won't appear in slot 2)
# - Installed packages
# - Running processes
# - AI tool conversation history

# List both running sessions
coi list
#   coi-abc12345-1 (ephemeral)
#   coi-abc12345-2 (ephemeral)

# When done, shutdown all sessions
coi shutdown --all
```

### Container Aliases

Assign human-friendly names to your containers for easy management from any directory:

```toml
# .coi/config.toml
[container]
alias = "myproject"
```

```bash
coi shell myproject              # Launch session using alias (from any directory)
coi attach myproject             # Attach when only one slot is running
coi kill myproject --force       # Kill the one running slot; with several running, fails and lists them
coi kill myproject-2 --force     # Kill slot 2 by alias
coi attach myproject-2           # Attach to slot 2 by alias
```

Aliases are registered in `~/.coi/aliases.json` on first use and stored as `user.coi.alias` metadata on each container. `coi list` shows aliases next to container names. When `[container] alias` names an alias that `~/.coi/aliases.json` registers to another workspace, `coi shell` fails with `alias conflict: ...` before it creates a container. Without `$HOME`, `aliases.json` lives in coi's per-user runtime directory instead of `~/.coi` (see [Configuration - Without `$HOME`](Configuration#without-home)). When that directory is refused, the registry cannot load: `coi shell <alias>` fails with `failed to load alias registry: failed to locate alias registry: <reason>`, `coi run` prints `Warning: Failed to load alias registry: failed to locate alias registry: <reason>` and continues without registering the alias, and `coi shell` with `[container] alias` skips the conflict check and the registration without a message. Commands that address a running container (`coi attach`, `coi kill` and the like) still resolve a plain alias from the container's `user.coi.alias` metadata, but they never read an `alias-N` argument as a slot: `coi kill myproject-2` fails with `container or alias "myproject-2" not found — no running container matches`.

`coi shell <alias>` always uses the alias's workspace. If `-w` names another directory, coi ignores it and prints `Warning: alias '<alias>' uses workspace <dir>; ignoring -w <dir>` on stderr. The comparison follows symlinks: a `-w` naming the alias's workspace through a symlink or bind mount prints no warning.

An alias can also keep a saved profile in `~/.coi/aliases.json`. `coi shell --profile <name>` saves `<name>` for the alias, and a later `coi shell <alias>` without `--profile` uses it. `coi run` keeps the saved profile. A profile that came only from `[defaults] profile` is not saved into the alias, so a change of the default reaches every alias without a saved profile. The exception is the resume of a saved session with no `profile_from_default` record in its session metadata, without `--profile` and for an alias with no saved profile: it still saves the session's profile. See [Selecting the Profile a Bare `coi` Uses](Profiles#selecting-the-profile-a-bare-coi-uses-defaults-profile) for the precedence and how to reset an alias entry that such a resume saved from `[defaults] profile`.

## Named Sessions (`session_name`)

By default a session's identity — its container name, slot and port allocation, and the saved-session store `--resume`/`--continue` searches — is keyed on a hash of the workspace's absolute path. Setting `[container] session_name` (max 64 characters: letters, digits, `.`, `_` or `-`, starting with a letter or digit; typically in a profile, paired with `persistent = true`) keys all of that on the name instead, so the same session continues from any workspace location: a moved checkout, or several checkouts sharing one session.

```toml
# ~/.coi/profiles/myproj/config.toml
[container]
persistent = true
session_name = "myproj"
```

Notes:

- On reuse from a new location the workspace mount is reconciled automatically (the container's workspace device is remounted from the current path before protections are re-applied). A running named session still mounting a different checkout is refused — stop it first.
- The name is honored from trusted scope only (`~/.coi` / `COI_CONFIG`, and profiles under them): it selects which persistent container and saved state a launch attaches to, so a cloned repo's `.coi` cannot attach itself to your session.
- Launching a named session onto a new slot while it already has a container on another slot creates a fork (a fresh container without the session's state). A `coi shell` launch warns loudly when its requested slot is running and it moves to another slot, and a `coi shell` or `coi run` launch warns when it auto-allocates a new slot: for a running container it names the slot to attach to (`coi attach --slot N`) or to stop first; for a stopped one it suggests reusing it with `--slot N` or `--resume`, or — with an explicit `[container] persistent = false`, where both can delete the stopped container as a leftover (a delete-protected one is kept) — restarting it with `coi shell --container <name>`. A launch that names a container with `--container` attaches to it and prints no fork warning.
- Adopting a name over an existing path-keyed workspace starts a fresh container lineage but carries the saved conversation history forward.
- If the name-carrying profile is selected via `--profile` or an alias (rather than `[defaults] profile`), repeat that flag on operational commands (`coi attach`/`monitor`/`snapshot`, and `coi freeze` without a container name) so they resolve the same identity.
- `coi logs` and `coi audit` never apply the `[defaults] profile`: without a container name (and without `COI_CONTAINER`; for `coi audit`, also without `--file`) they find the container through the `session_name` of the config they loaded, so they need `--profile <name>` even when the name comes from `[defaults] profile`.
- An explicit `coi shell --container <name>` bypasses both the running-workspace refusal and the workspace remount: naming a container means "enter it as it is", with its existing mounts.

### Running a Different AI Tool in the Same Container

Because a named session's identity is the `session_name` alone — not the workspace path or the tool — two profiles that share one `session_name` (with `persistent = true`) resolve to the same container. Each profile sets its own `[tool] name`, so you can re-enter one persistent box under a different assistant while keeping its code, installed packages, and running services:

```toml
# ~/.coi/profiles/box-claude/config.toml
[container]
persistent = true
session_name = "box"

[tool]
name = "claude"
```

```toml
# ~/.coi/profiles/box-codex/config.toml
[container]
persistent = true
session_name = "box"

[tool]
name = "codex"
```

```bash
coi shell --profile box-claude   # creates/enters "box", running Claude Code
# ... install tools, build things, then exit (the container is kept) ...
coi shell --profile box-codex    # re-enters the SAME box, now running Codex
```

There is no `--tool` flag — the tool is chosen entirely by which profile you launch. Both profiles must set the same `session_name` with `persistent = true`, and both must live in trusted scope (see the trusted-scope note above).

**Both tools must be in the container at launch.** The usual way is to list them in [`[container.build] agents`](Configuration#full-config-reference) before the box is first created (codex, as in the example above, is opt-in at build time). A persistent container keeps the image it was created from, so it gets a tool added to `agents` later only when it is recreated: run `coi build --force`, then delete the container with `coi shutdown <name>` (for a delete-protected container, `coi container unprotect <name>` first — `coi list` shows the name; a protection key set through an Incus profile must be removed from that profile; see [From Outside (Host)](#from-outside-host)); the next launch creates it again from the new image. The new container does not keep the packages and services of the old one; workspace files and the AI tool session are kept (see [What Gets Preserved](#what-gets-preserved)). The other way is a [`[tool] pre_launch`](Supported-Tools#running-commands-before-the-tool-and-wrapping-it) command that installs the tool. If the selected tool is not in the container, coi says so at launch; see [Tool Not Installed](Supported-Tools#tool-not-installed).

**Credentials are seeded on first switch (#708).** When a newly-selected tool runs in a reused container that has none of its config files yet, coi copies that tool's host config and credential files into it. The tool is logged in only when the host has a login for it in one of those files and that login works in the container. It is not when:

- the host has no login for the tool, or keeps it in the OS keyring — [Codex](Supported-Tools#codex-cli), [goose](Supported-Tools#goose), [Claude Code on macOS](macOS-Setup-Guide#claude-auth-on-macos-keychain);
- the login is in a file outside the tool's copied list — `opencode auth login` writes `~/.local/share/opencode/auth.json`, which coi does not copy (an API key in `opencode.json` is copied);
- the copied store is encrypted and its key stays on the host — [omp](Supported-Tools#omp-oh-my-pi)'s `agent.db`.

Those pages give the fixes. Once the container has any of the tool's config files, a plain `coi shell` copies none of its host config or credential files; a host login added later reaches the container through `coi shell --resume`, which needs a saved session of that tool. An API key passed with [`forward_env`](#environment-variable-forwarding) does not depend on seeding. coi does not re-copy the original tool's config, and seeding never touches conversation history — history is per-tool, so with `[tool] memory = "keep"` (default) each assistant keeps its own transcripts across switches; `[tool] memory = "fresh"` removes the tool's memory files in the container (see [Persistent Mode](#persistent-mode-container-persistent--true)).

Limitations (by design):

- Two profiles sharing a `session_name` share one container regardless of their images — nothing registers a name's "owner".
- `[[mount]]` sources that lived under a moved workspace keep their old host paths (use absolute, workspace-independent mount paths with named sessions).
- With `[paths] preserve_workspace_path`, or in a linked git worktree Coi can resolve, the in-container path changes across checkouts, so cwd-keyed tool history (e.g. Claude's per-project store) does not follow; the default `/workspace` mount keeps history continuous.

## See Also

- [Container Operations](Container-Operations) - Commands for managing running containers
- [Snapshot Management](Snapshot-Management) - Checkpointing and restoring container state
- [Tmux Automation](Tmux-Automation) - Interacting with AI sessions programmatically
- [File Transfer](File-Transfer) - Moving files between host and container
- [Configuration](Configuration) - Persistence, ephemeral mode, and slot settings
