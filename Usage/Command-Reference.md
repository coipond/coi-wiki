# Command Reference

The commands `coi --help` lists and their subcommands, and what each does. Options, examples and advice are on the pages linked from the table; `coi <command> --help` prints a command's own flags.

| Command | What it does | Details |
|---------|--------------|---------|
| `coi shell` | Start an interactive AI coding session. Running `coi` with no arguments does the same. | [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) |
| `coi run` | Run a command, the workspace run script, or a headless agent prompt in a sandboxed container. | [Container Operations](Container-Operations#running-sessions-non-interactively-coi-run); prompt mode: [Headless Orchestration](Headless-Orchestration) |
| `coi attach` | Attach to a running AI coding session. | [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) |
| `coi list` | List active Coi containers. `--all` also shows saved sessions. | [Container Operations](Container-Operations#list-containers) |
| `coi info` | Show detailed information about a saved session. | [Container Operations](Container-Operations#session-info) |
| `coi build` | Build the Incus image for AI coding sessions. | [Image Management](Image-Management) |
| `coi image list` | List images. The default text output reports only `coi-default`; `--all` adds every local image and `--prefix` lists aliases with a prefix. | [Image Management](Image-Management#list-images) |
| `coi image publish` | Publish a container as an image and delete the container afterwards. A running container is stopped first. An ephemeral container is deleted by that stop, so nothing is published; a delete-protected one that is not ephemeral is kept and the command ends with an error, though the image is created. | [Image Management](Image-Management#publish-containers-as-images) |
| `coi image delete` | Delete an image by alias. | [Image Management](Image-Management#delete-images) |
| `coi image exists` | Check if an image exists. | [Image Management](Image-Management#check-image-existence) |
| `coi image info` | Show detailed image information: the `incus image info` output for an alias. | [Image Management](Image-Management#show-image-details) |
| `coi image cleanup` | Delete old image versions, keeping only the N most recent. | [Image Management](Image-Management#clean-up-old-versions) |
| `coi container launch` | Launch a new container from an image. | [Container Operations](Container-Operations#launch-containers) |
| `coi container start` | Start a stopped container. | [Container Operations](Container-Operations#startstopdelete) |
| `coi container stop` | Stop a running container. | [Container Operations](Container-Operations#startstopdelete) |
| `coi container delete` | Delete a container. | [Container Operations](Container-Operations#startstopdelete) |
| `coi container protect` | Protect a container from deletion. | [Container Operations](Container-Operations#startstopdelete) |
| `coi container unprotect` | Remove delete protection from a container. | [Container Operations](Container-Operations#startstopdelete) |
| `coi container exec` | Execute a command in a container. | [Container Operations](Container-Operations#execute-commands) |
| `coi container exists` | Check if a container exists. | [Container Operations](Container-Operations#check-status) |
| `coi container running` | Check if a container is running. | [Container Operations](Container-Operations#check-status) |
| `coi container mount` | Add a disk device to a container. | [Container Operations](Container-Operations#mount-directories) |
| `coi container list` | List all containers as raw `incus list` output. `coi list` is the view with session info. | [Container Operations](Container-Operations#list-containers-1) |
| `coi container info` | Show detailed container information: the `incus info` output. | [Container Operations](Container-Operations) |
| `coi file push` | Push a file or directory into a container. | [File Transfer](File-Transfer#push-files-to-container) |
| `coi file pull` | Pull a file or directory from a container. | [File Transfer](File-Transfer#pull-files-from-container) |
| `coi kill` | Force stop and delete containers immediately. A persistent container is deleted too; a delete-protected one that is not ephemeral is stopped and kept. | [Container Operations](Container-Operations#kill-containers) |
| `coi shutdown` | Gracefully stop and delete containers. A persistent container is deleted too; a delete-protected one that is not ephemeral is stopped and kept. `coi close` is an alias. | [Container Operations](Container-Operations#shut-down-containers) |
| `coi freeze` | Freeze (pause) a running container. | [Container Operations](Container-Operations#freeze-containers) |
| `coi unfreeze` | Unfreeze a frozen (paused) container. With no name it unfreezes every frozen Coi container. | [Security Monitoring](Security-Monitoring#unfreezing-paused-containers) |
| `coi clean` | Clean up containers, sessions and orphaned resources. By default it deletes only stopped containers that are neither persistent nor delete-protected, and prunes old audit logs and stale lock files. | [Container Operations](Container-Operations#clean-up) |
| `coi df` | Show disk usage of Coi containers, images and saved sessions. | [Container Operations](Container-Operations#disk-usage) |
| `coi persist` | Convert ephemeral sessions to persistent. | [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions#coi-persist) |
| `coi snapshot create` | Create a container snapshot. | [Snapshot Management](Snapshot-Management#create-snapshots) |
| `coi snapshot list` | List container snapshots. | [Snapshot Management](Snapshot-Management#list-snapshots) |
| `coi snapshot restore` | Restore a container from a snapshot. | [Snapshot Management](Snapshot-Management#restore-from-snapshot) |
| `coi snapshot delete` | Delete a container snapshot. | [Snapshot Management](Snapshot-Management#delete-snapshots) |
| `coi snapshot info` | Show snapshot details. | [Snapshot Management](Snapshot-Management#show-snapshot-details) |
| `coi hosts add` | Add a host entry to a running container. | [Static Host Entries](Static-Host-Entries#adding-entries-at-runtime-coi-hosts) |
| `coi hosts list` | List a running container's Coi-managed host entries. | [Static Host Entries](Static-Host-Entries#adding-entries-at-runtime-coi-hosts) |
| `coi hosts remove` | Remove host entries from a running container. | [Static Host Entries](Static-Host-Entries#adding-entries-at-runtime-coi-hosts) |
| `coi tmux send` | Send a command to a tmux session. | [Tmux Automation](Tmux-Automation#send-commands) |
| `coi tmux capture` | Capture output from a tmux session. | [Tmux Automation](Tmux-Automation#capture-output) |
| `coi tmux list` | List active tmux sessions. | [Tmux Automation](Tmux-Automation#list-sessions) |
| `coi tool spec` | Print a tool's launch command and environment for an external orchestrator to run. | [Headless Orchestration](Headless-Orchestration#coi-tool-spec--launch-spec-for-an-external-orchestrator) |
| `coi profile list` | List available profiles. | [Profiles](Profiles#list-profiles) |
| `coi profile info` | Show detailed information about a profile. | [Profiles](Profiles#show-profile-details) |
| `coi profile create` | Create a new profile. | [Profiles](Profiles#create-a-profile) |
| `coi profile edit` | Edit a profile's `config.toml` in your editor. | [Profiles](Profiles#edit-a-profile) |
| `coi profile delete` | Delete a profile. | [Profiles](Profiles#delete-a-profile) |
| `coi schema profile` | Print the JSON Schema for profile `config.toml` files. | [Profiles](Profiles#json-schema) |
| `coi validate profile` | Validate a profile `config.toml` against the Coi JSON Schema. | [Profiles](Profiles) |
| `coi trust` | Approve the out-of-workspace mounts, forwarded sockets, credential and port entries and `allowed_domains` that a workspace's `.coi/config.toml` declares; a profile under its `.coi/profiles` needs `--profile`. | [Configuration](Configuration#what-you-can-set-in-coiconfigtoml) |
| `coi untrust` | Revoke a trust approval previously granted with `coi trust`; a profile's approval needs the same `--profile`. | [Configuration](Configuration#what-you-can-set-in-coiconfigtoml) |
| `coi monitor` | Show security monitoring for a container: one snapshot by default, `--watch N` repeats it. | [Audit Log](Audit-Log) |
| `coi audit` | Read a session's audit records: policy decisions and threat events. By default it reads the host-side log; `--follow` streams live events. | [Audit Log](Audit-Log) |
| `coi logs` | Show session logs for a container. | [Session Logs](Session-Logs) |
| `coi top` | Show per-container (or per-process) CPU, memory and IO usage. | [Resource Usage](Resource-Usage) |
| `coi health` | Check system health and dependencies. | [System Health Check](System-Health-Check) |
| `coi update` | Update Coi and its detection databases. With no subcommand it updates the binary and both databases. | [Updating Coi](Updating-Coi) |
| `coi update core` | Update Coi to the latest release. | [Updating Coi](Updating-Coi#updating-the-binary-coi-update-core) |
| `coi update patterns` | Clone or update the GTFOBins and Sigma detection databases. | [Updating Coi](Updating-Coi#updating-the-detection-databases-coi-update-patterns) |
| `coi completion` | Print the tab-completion script for `bash`, `zsh`, `fish` or `powershell`. | [Container Operations](Container-Operations#shell-completion) |
| `coi version` | Print version information. | [Container Operations](Container-Operations#version) |
| `coi help` | Show help for a command. | — |
