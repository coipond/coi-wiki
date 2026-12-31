# Session Logs

Coi records operational messages from each shell session to log files on the host. The `coi logs` command reads those files, making it easy to review what happened in a session or to tail output in real time. `coi logs` needs the container to exist; once it is deleted, read the files directly (see [Log File Locations](#log-file-locations)). For whether a container is kept after its session ends, see [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions).

> **Note:** Session logs contain Coi's own setup and housekeeping messages — things like "Setting up claude config…" or network-refresh notices. They are distinct from the audit log of policy decisions and security events, which is written to `~/.coi/audit/<container>.<YYYY-MM-DD>.jsonl` (one file per UTC day) and accessed via [`coi audit`](Audit-Log).

## Log File Locations

| File | Contents |
|------|----------|
| `~/.coi/logs/<container>.stdout.log` | Informational messages (setup steps, status updates) |
| `~/.coi/logs/<container>.stderr.log` | Warnings and errors |

Both files are appended to across resume cycles, so a single container name accumulates logs from all of its sessions.

## Usage

```bash
# Print logs for the container associated with the current workspace
coi logs

# Print logs for a specific container
coi logs coi-abc123-1

# Tail logs in real time (both files, Ctrl+C to stop)
coi logs coi-abc123-1 --follow
coi logs coi-abc123-1 -f
```

### Auto-Detection

`coi logs` resolves the container in this order: the container name or [alias](Container-Lifecycle-and-Sessions#aliases-and-slots) you pass, then the `COI_CONTAINER` environment variable, then the current workspace (`--workspace`/`-w`, default `.`). Unlike `coi monitor`, `coi logs` does not apply the `[defaults] profile`, so when the workspace lookup needs a `session_name` from that profile, pass `--profile <name>` (see [Named Sessions](Container-Lifecycle-and-Sessions#named-sessions-session_name)). An alias resolves only to a running container, so a stopped container is addressed by its name, by the workspace lookup, or through `COI_CONTAINER`. If more than one container belongs to the workspace, the command fails and lists them; pass the container name explicitly.

If the name you pass is a `coi-...` container name Incus no longer lists (for example a deleted container), `coi logs` fails with `container '<name>' not found`; read its logs from the files directly (see [Log File Locations](#log-file-locations)). A name that is not a `coi-...` container name and does not resolve to a running container fails with `container or alias "<alias>" not found` (`<alias>` is the name without a slot suffix). With no name, no `COI_CONTAINER` and no container for the workspace, it fails with `no Coi containers found for current workspace - pass container name as argument`.

### Output Format

Stdout log lines are printed as-is. Stderr log lines are prefixed with `[ERR]` so they are visually distinct even when both streams are interleaved:

```text
2026/05/22 10:15:01 [setup] Setting up claude config...
2026/05/22 10:15:01 [setup] Container setup complete!
[ERR] 2026/05/22 10:15:03 [network] allowlist refresh failed: dial tcp: lookup example.com: no such host
```

### Follow Mode

With `--follow`, `coi logs` seeks to the end of both log files and polls for new content every 200 ms until you press Ctrl+C. If a log file does not exist yet (e.g. the session is still starting), `coi logs --follow` retries until it appears.

```bash
# In one terminal: start a session
coi shell

# In another terminal: watch its logs live
coi logs --follow
```

## What Goes Into Session Logs

All background subsystem output is routed to the session log files:

| Subsystem | Where it goes |
|-----------|--------------|
| Network manager (allowlist IP refresh, TTL resolution) | `<container>.stdout.log` (info) / `<container>.stderr.log` (warnings, e.g. a failed refresh) |
| Resource/time limit notifications | `<container>.stdout.log` |
| Security monitoring errors (`OnError` callbacks) | `<container>.stderr.log` |
| Security threat detections (`OnThreat` callbacks) | `<container>.stdout.log` |

## See Also

- [Audit Log](Audit-Log) — policy decision and threat-event audit logs and `coi audit`
- [Security Monitoring](Security-Monitoring) — the detection engine behind those events
- [Network Isolation](Network-Isolation) — allowlist mode and the refresh background task
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) — session resume and cleanup
