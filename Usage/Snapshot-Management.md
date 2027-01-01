# Snapshot Management

Snapshots capture the state of a container at a point in time. Use them to checkpoint before a risky operation, roll back to a known-good state, or branch into experimental work from the same starting point.

The workspace is a host directory mounted into the container, not part of its disk. A snapshot does not hold workspace files, and restoring one does not revert them; use git for those. The same holds for every other host directory mounted into the container (extra mounts, some tools' session storage).

Stateless snapshots (default) capture the filesystem — installed packages, configuration changes, and any state written to the container's disk. They are fast and sufficient for most use cases.

Stateful snapshots (`--stateful`) additionally capture process memory, allowing you to restore a running session exactly mid-execution. Stateful snapshots are slower to create and require the container to be running at snapshot time; stateless snapshots can be taken from a stopped or running container. Creating one also needs two things that coi does not set up: `migration.stateful=true` in the container's Incus configuration (a value from an Incus profile counts), and the `criu` binary on the host. So on a container as coi creates it, with no Incus profile setting that key, `coi snapshot create --stateful` fails with `Stateful snapshots require that the instance has migration.stateful be set to true`. Restoring a snapshot that holds process state needs `criu` on the host as well.

> **Note: Restore Requires a Stopped Container**
> Before restoring any snapshot, stop the container with `coi container stop <name>`. Restoring into a running container is not supported.

## Commands

### Create Snapshots

```bash
# Auto-named snapshot (snap-YYYYMMDD-HHMMSS)
coi snapshot create

# Named snapshot
coi snapshot create checkpoint-1

# Include process memory state
coi snapshot create --stateful live

# Specific container
coi snapshot create -c coi-abc-1 backup
```

### List Snapshots

```bash
# Current workspace container
coi snapshot list

# Specific container
coi snapshot list -c coi-abc-1

# All Coi containers
coi snapshot list --all

# JSON output
coi snapshot list --format json
coi snapshot list --json         # shorthand for --format json
```

`coi snapshot list --all` tries every Coi container even when one fails: each failure is named on stderr (also in JSON mode) and the command exits `3` when any Incus call failed. When the container listing itself succeeds and finds Coi containers, `list --all --format json` stdout stays valid JSON: it holds only the containers whose snapshots were listed. With no Coi containers at all the command prints `No Coi containers found` on stderr, leaves stdout empty and exits `0`.

### Restore From Snapshot

**Note:** Requires container to be stopped first (`coi container stop <name>`)

```bash
# Restore with confirmation
coi snapshot restore checkpoint-1

# Skip confirmation
coi snapshot restore checkpoint-1 -f

# Restore with process state
coi snapshot restore checkpoint-1 --stateful
```

> **Warning: A Restore Rewinds the Persistent Mark and Delete Protection**
> A restore also puts the container's Incus configuration back to what it was when the snapshot was taken, and coi keeps the persistent mark and the delete protection in that configuration. A `coi persist` or `coi container protect` you ran after the snapshot is therefore undone, without a warning from the restore; one you ran before the snapshot survives it. The restored container can then be deleted with its snapshots: `coi clean` deletes a stopped container that is neither persistent nor delete-protected (after a confirmation unless `--force`), and `coi shell --slot N` deletes it as a leftover of the previous session when `[container] persistent` is not `true`. Run `coi persist <name>` or `coi container protect <name>` again right after the restore, before the next start or `coi clean`: both take the container name and work on a stopped container.

### Delete Snapshots

```bash
# Delete specific snapshot
coi snapshot delete checkpoint-1

# Delete all (with confirmation)
coi snapshot delete --all

# Delete all without confirmation
coi snapshot delete --all -f
```

`coi snapshot delete --all` deletes all snapshots of one container (the current workspace's, or the one named with `-c`). A failed delete does not stop the others: each failure is named on stderr and the command exits `3` when any snapshot delete failed.

### Show Snapshot Details

```bash
# Text output
coi snapshot info checkpoint-1

# JSON output
coi snapshot info checkpoint-1 --format json
```

## Container Resolution

When you do not specify a container, Coi resolves it in this order:

1. Uses `--container` flag if provided
2. Falls back to `COI_CONTAINER` environment variable
3. Auto-resolves from current workspace if exactly one container exists
4. Error if multiple containers found (use `--container` to specify)

`-c`/`--container` takes a container name or an [alias](Container-Lifecycle-and-Sessions#aliases-and-slots). An alias resolves only to a running container, so a stopped one must be given by name; since `coi snapshot restore` needs a stopped container, `-c` there takes the container name. With several running containers on one alias, add the slot suffix `<alias>-N`. `COI_CONTAINER` takes a container name only, not an alias.

## Safety Features

- **Restore requires stopped container** - Run `coi container stop <name>` first
- **Destructive operations require confirmation** - Skip with `--force` flag
- **Container state capture** - Snapshots include container state and in-container session data; host-mounted paths (the workspace, extra mounts, the session storage of opencode, opencode2 and goose, and the `[[data_dirs]]` mounts of [declared tools](Adding-New-Tools#declaring-a-tool)) are not captured
- **Stateful snapshots** - Include process memory for live state preservation

## Use Cases

- **Checkpointing** - Save state before risky operations
- **Rollback** - Restore to previous working state
- **Branching experiments** - Try different approaches from same starting point
- **Backup** - Preserve container state before major changes

## Best Practices

1. **Snapshot before risky operations** - Create a checkpoint before operations that change the container's own state, such as installing toolchains or running migrations against an in-container database

2. **Prefer stateless unless you need exact process state** - Stateless snapshots are significantly faster and smaller; use `--stateful` only when you need to resume a specific mid-execution process state

3. **Use descriptive names** - Auto-named snapshots (`snap-20260526-143022`) are hard to distinguish; prefer names like `before-db-migration` or `clean-deps`

4. **Clean up regularly** - Snapshots consume Incus storage pool space. Use `coi snapshot delete <name>` or `coi snapshot delete --all` to prevent accumulation

5. **Snapshots are not a substitute for git** - Snapshots do not capture workspace files. For code changes, commit to git; use snapshots for environment state (installed tools, build caches)

## See Also

- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - Session save, resume, and slot management
- [Container Operations](Container-Operations) - Related container management commands
- [Configuration](Configuration) - Persistence mode
