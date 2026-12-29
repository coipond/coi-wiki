# FAQ: Setup and Operation

Common questions about platform support, configuration, and day-to-day use.

## Can I Run Coi on Windows?

Not directly. Incus is Linux-only. However, you can:

1. **WSL2 (Windows Subsystem for Linux)** - Install a Linux distribution in WSL2, then install Incus and Coi inside WSL2
2. **VM** - Run a Linux VM (Ubuntu, Debian, etc.) and install Coi there

Windows support via WSL2 is experimental and not officially tested. Linux or macOS (via Colima/Lima/OrbStack) are the recommended platforms.

## Why Does Coi Need a VM (Colima/Lima/OrbStack) on macOS? Can I Use Incus Directly?

Incus requires a Linux kernel - LXC (Linux Containers) is a Linux kernel feature. On macOS, a Linux VM is needed to run Incus.

- **On Linux**: Coi uses Incus directly. No Colima, no VM layer.
- **On macOS**: [Colima](https://github.com/abiosoft/colima), [Lima](https://github.com/lima-vm/lima), or [OrbStack](https://orbstack.dev) provides a lightweight Linux VM where Incus runs. Coi handles each VM's UID-mapping quirks automatically (including OrbStack's FUSE-backed macOS share, which gets a `raw.idmap` mapping instead of idmapped mounts). The rare host folder Coi mounts that still cannot do idmapped mounts needs `[incus] disable_shift` (see [Manual Override](macOS-Setup-Guide#manual-override)).

If you are on Linux, there is no Colima involved. See the [macOS Setup Guide](macOS-Setup-Guide) for macOS-specific instructions.

## Is This Really Simpler Than Just Running Claude Code Directly?

**First-time setup:** `coi build` (one time, 5-10 minutes), then `coi shell` - that is it.

**After setup:** `cd your-project && coi shell` - same simplicity as running Claude Code directly, but with:

- ✅ Automatic file ownership (no permission issues)
- ✅ Host credential isolation (your SSH keys stay out unless you pass them in)
- ✅ Session save/resume (continue later)
- ✅ Parallel sessions (multiple workspaces/slots)
- ✅ Clean environment (no host pollution)

The complexity is hidden. You get security and isolation with the same simple workflow.

## What Is Incus? (Is It the Same as tmux?)

**No, Incus is not tmux.** They are completely different tools.

**Incus** - Linux container and VM manager (like Docker, but for system containers):

- Manages containers with full operating systems inside
- Provides isolation, networking, storage, etc.
- Coi uses Incus to create isolated environments

**tmux** - Terminal multiplexer for managing shell sessions:

- Lets you detach/reattach terminal sessions
- Coi uses tmux inside containers to manage AI tool sessions

**In Coi:** Incus creates the container, tmux runs inside it to manage your session with the AI tool.

## Can I Preserve the Workspace Path Inside the Container?

**Yes.** By default, your project is mounted at `/workspace` inside the container. A linked git worktree is the exception: Coi mounts it at its host path, without `preserve_workspace_path`, when it can resolve the worktree's git dirs and the workspace is not under a system directory; a worktree Coi cannot resolve (it warns) stays at `/workspace`, and a resolvable one under a system directory fails to launch. If you need the container workspace to use the same absolute path as on your host (useful for tools that store session data relative to the workspace directory), enable `preserve_workspace_path`:

```toml
# .coi/config.toml or ~/.coi/config.toml
[paths]
preserve_workspace_path = true
```

With this enabled, if your project is at `/home/user/projects/my-app`, it is mounted at the same path inside the container.

## Can I Use Docker and Docker Compose Inside Coi?

**Yes, with `coi-default` (the image [`coi build`](Image-Management#base-image) builds) and images built on it.** Coi automatically enables Docker support flags (`security.nesting`, `security.syscalls.intercept.mknod`, `security.syscalls.intercept.setxattr`) on session containers. Docker and Docker Compose then work out of the box without any additional configuration, and Docker commands work without `sudo`: the container's `code` user is added to the `docker` group, and the Docker socket is configured with the correct group ownership. `[container] docker = false`, `[security] reduce_kernel_surface`, `[security] passwordless_sudo = false` and the built-in `hardened` profile turn Docker support off.

In images built by `coi build`, Docker starts on demand: `docker.service` and `containerd.service` are disabled and `docker.socket` stays enabled, so the first `docker` command starts dockerd. As a result, Docker containers with `--restart always` or `unless-stopped` do not come back when a persistent coi container restarts, and containerd is not running for `ctr` or `nerdctl`, until a `docker` command starts the daemons; run `sudo systemctl enable docker.service containerd.service` in a persistent container to start them at every boot. A fresh `coi build` builds this setup in; an image built without it needs `coi build --force` and a container created from the new image.

The image's `/etc/docker/daemon.json` sets the socket group and Docker's bridge addresses (`bip` 172.30.0.1/24, pool 172.31.0.0/16); when Docker support is on for the container and the image's `daemon.json` does not set `bip`, coi replaces the file during session setup with one holding only the socket group and those addresses, so other settings in it are lost. `coi shell --container <name>` attaches without touching the file.

With any other image, Docker, Docker Compose and access without `sudo` depend on what its own build installs and configures (see [Image Management - Creating Custom Images](Image-Management#creating-custom-images)).

If Docker commands fail, verify that:

1. None of the settings above turns Docker support off
2. Your image has Docker installed: `coi-default` built with the latest `coi build`, an image built on it, or an image whose own build installs Docker
3. You are using `coi shell` (not raw `incus exec`)

## How Do I Add Extra Context Files (Agents, Rules, Configs) Into My Container?

Use `[[mounts.default]]` in your config to mount host directories into the container. The key rule is: mount subdirectories, not the parent config directory (e.g., mount `~/.claude/commands`, not `~/.claude`).

For skills, use [`[tool] skills`](Configuration#installing-skills-skills) instead of a mount: it works for every built-in tool, and coi skips the install when a mount overlaps the tool's skills directory.

See the [Configuration - Mounting Additional Files](Configuration#mounting-additional-files) section for full examples, common patterns (Claude commands/plugins/hooks, opencode agents), and security guidance.

## Why Run an AI Agent Locally Instead of in the Cloud?

AI coding agents are most effective when they can:

- Access your actual project files and directory structure
- Run your test suite and build tools
- Interact with local services (databases, APIs)
- Use your project's Docker Compose setup
- Work with low latency and no network dependency

Running in the cloud adds latency, requires syncing files, and complicates access to local development services. Coi's approach is: run locally but contained - you get the convenience of local execution with the safety of isolation and [security monitoring](Security-Monitoring).

## Can I Use Coi With Local/Self-Hosted AI Models?

Coi supports multiple AI coding tools through its extensible tool interface. Built-in tools:

- **Claude Code** (default) - Anthropic's CLI agent
- **opencode** - open-source AI coding agent (v1, opt-in at image build)
- **opencode2** - OpenCode v2
- **pi** - open-source AI coding agent
- **codex** - OpenAI's Codex CLI (opt-in at image build)
- **omp** - Oh My Pi (opt-in at image build)
- **goose** - open-source coding agent (opt-in at image build)

See [Supported Tools](Supported-Tools) for the full list and configuration details.

Adding support for other tools (including those backed by local models like Ollama) is possible: [declare a tool](Adding-New-Tools#declaring-a-tool) in a `tool.toml` file, or implement the `Tool` interface in Go. If you would like to see a specific tool supported, [open an issue](https://github.com/coipond/coi/issues).

## More Questions?

[Join the Coi community on Slack](https://slack.karafka.io) for live discussion and support.

## See Also

- [Getting Started](Getting-Started) - Step-by-step setup and first session walkthrough
- [Configuration](Configuration) - Full configuration reference
- [Supported Tools](Supported-Tools) - AI tool options and configuration
- [FAQ](FAQ) - Return to the FAQ index
