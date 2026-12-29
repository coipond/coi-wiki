# Best Practices

Recommended patterns for getting the most out of Coi safely and efficiently, drawn from common workflows and operational experience.

## Choosing a Session Mode

### Ephemeral vs. Persistent

| Use case | Recommended mode |
|----------|-----------------|
| Code review, refactoring, writing tests | Ephemeral (default) |
| Installing language runtimes or build tools | Persistent (`[container] persistent = true`) |
| One session shared by several checkouts, or a workspace you plan to move | Persistent + `[container] session_name` ([Named Sessions](Container-Lifecycle-and-Sessions#named-sessions-session_name)) |
| Long-running overnight tasks | Persistent |
| Untrusted or unfamiliar codebase | Ephemeral — malicious container state is discarded on exit |
| Parallel feature work | Ephemeral multi-slot (each slot isolated, same workspace) |

**Default to ephemeral.** Ephemeral sessions are cleaner: any tool the AI installs, any temp file it creates, any system state it modifies is gone when the session ends. The conversation history and your workspace files are always preserved regardless of mode.

Switch to persistent only when you have invested setup time in the container (installing compiled tools, building caches) that would be expensive to repeat.

### Snapshots vs. Resume

Use `coi snapshot create` when:

- You are about to let the AI make sweeping changes to the container's own state (installed tools, build caches) and want a rollback point
- You want to branch container state — try two different approaches from the same starting state
- You have spent significant time building up container state (compiled deps, mise installs) and do not want to lose it

Use `coi shell --resume` when:

- You want to continue an interrupted conversation
- The container state does not matter — only the AI context does

Snapshots persist the full container disk state — not the workspace, which is a host directory mounted into the container. `--resume` restores only the AI tool's conversation history in a fresh container.

## Network Mode Selection

Match the network mode to your threat model:

| Project type | Recommended mode | Rationale |
|-------------|-----------------|-----------|
| Your own trusted project | `restricted` (default) | Internet for packages; no internal network access |
| Third-party or unfamiliar repo | `allowlist` | Constrain egress to only the services the project needs |
| Internal tooling that needs local services | `restricted` + `allow_local_network_access = true` | Only if you genuinely need cross-machine access |
| Fully offline work or testing | `none` | No outbound network beyond the gateway's DHCP and ping, and DNS is blocked (needs nftables plus passwordless sudo for `nft`, see [None Mode](Network-Isolation#none-mode)). `allowed_domains` and `[[network.hosts]]` are ignored, so an AI tool cannot reach its provider's API over the network: for such a session use `allowlist` instead |

When in doubt, start with `restricted`. If package managers fail, add the required registries to an allowlist config rather than switching to open.

## Security Monitoring

- **Enable monitoring for any project you did not write** — Set `[monitoring] enabled = true` in your global `~/.coi/config.toml` so it applies everywhere: a project's own `.coi/config.toml` or project profile cannot turn it off or weaken it. Weaker values go in your own config or a profile under `~/.coi/profiles/`.
- **Review the audit log after suspicious sessions** — `coi audit <container-name>` before deleting the container. Once the container is gone, the audit log is the only record — and a day file is deleted once its whole day is older than `[monitoring] audit_log_retention_days` (default 30 days), so copy the log or raise the setting to keep them longer (`0` keeps everything).
- **Tune thresholds for large codebases** — Projects with many large files (ML datasets, compiled artifacts) may trigger the default read thresholds (50MB in one poll interval, or 10MB/s) legitimately. Increase `file_read_threshold_mb` and `file_read_rate_mb_per_sec` to reduce false positives. The start-up burst of a `coi shell` or `coi run --prompt` that starts the container's monitor is not a reason to raise them: the monitor does not check it until one poll interval stays under the thresholds, at most 30 seconds (see [Filesystem Threats](Security-Monitoring#filesystem-threats)).
- **Do not disable `auto_pause_on_high`** — A paused container is recoverable (`coi unfreeze`). A killed process is not. Leave auto-pause enabled and investigate before resuming.

## Long-Running and Overnight Tasks

- Use persistent mode (`[container] persistent = true` in your project config or profile) so the container survives if the session disconnects
- Use `coi attach` to reconnect to a running session from a different terminal
- Set a `max_duration` limit in your profile to prevent runaway tasks from consuming resources indefinitely:

```toml
[limits.runtime]
max_duration = "8h"
```

- Check `coi list` on return to see whether the container is still running or was paused or killed by the [security monitor](Security-Monitoring#automated-response)

## Team and Shared Environments

- **Check in profile configs** — `.coi/profiles/` belongs in your repo alongside your code. New team members get a working environment without manual setup, apart from a custom image: a profile that sets one needs its own `[container.build]` `script` or `commands`, and each member builds that image locally (see [Image Management - Team Images](Image-Management#team-images)).
- **Use pinned image versions** — Reference `coi-myproject-v1.2` not `coi-myproject` in shared profiles. Mutable image names cause drift between team members' environments.
- **Document profiles in the README** — List available profiles and their intended use (e.g., "use `--profile research` for untrusted dependencies"). Contributors should not have to read `config.toml` to understand the workflow.
- **Set resource limits in shared profiles** — Prevent runaway AI sessions from monopolising memory or I/O bandwidth on shared machines:

```toml
[limits.memory]
limit = "8GiB"

[limits.disk]
read = "50MiB"   # max read rate (bytes/sec)
write = "50MiB"  # max write rate (bytes/sec)
```

The `[limits.disk]` settings (`read`, `write`, `max`) are I/O rate limits (bytes per second), not storage caps — they keep one container from starving others of disk bandwidth, but they do not bound how much disk space a session can consume. To cap disk space, use `size` (whole-container rootfs quota, e.g. `size = "20GiB"`; needs a btrfs/zfs/lvm pool and is rejected on a `dir` pool), or `tmpfs_size`, which limits a RAM-backed `/tmp` only.

## AI-Generated Code

- **Commit with hooks disabled** — AI-generated changes may break git hooks or trigger unexpected linters. Review and commit manually:

```bash
git -c core.hooksPath=/dev/null commit --no-verify -m "ai: your message"
```

- **Review before committing** — `git diff` is your friend. Coi limits what the AI can do outside your workspace, but it cannot review code quality.
- **Use `allowlist` mode for commit-triggering workflows** — If your git hooks push to external services, allowlist mode limits which services they can reach.

## Storage and Cleanup

- Run `coi df` to see how much disk space Coi containers, images and saved sessions use, and how much of it `coi clean` can reclaim
- Run `coi clean` periodically to remove stopped containers that were not cleanly deleted
- Run `coi clean --orphans` if you notice nftables rule accumulation (especially if Docker is also running on the host). Only when it finds stopped containers that are neither persistent nor delete-protected does it first ask to delete them; answering `N` ends the command before the cleanup, so the orphaned rules stay (see [Clean Up](Container-Operations#clean-up))
- Run `coi image cleanup myproject- --keep 3` to prune old custom image versions
- Check storage pool health with `coi health` — it reports each pool's free space and driver (when known); [System Health Check](System-Health-Check) lists the warning and failure thresholds. A `dir` pool is flagged because every launch re-unpacks the full image (~5-6s per unpacked GB); an LVM pool without a thin pool pays the same per-launch cost with a full logical-volume copy. Recreate a `dir` pool with a copy-on-write driver (zfs/btrfs; re-running `install.sh` sets one up when it can); for an LVM pool, recreate it with a copy-on-write driver or, for the `lvm` driver, with the Incus pool option `lvm.use_thinpool` enabled. On such pools image size is a per-session cost, so lean images pay off twice

## See Also

- [Configuration](Configuration) - Full configuration reference
- [Security Best Practices](Security-Best-Practices) - Security-specific recommendations
- [Network Isolation](Network-Isolation) - Network mode configuration
- [Profiles](Profiles) - Reusable configuration bundles for different workloads
- [Snapshot Management](Snapshot-Management) - When and how to use snapshots
