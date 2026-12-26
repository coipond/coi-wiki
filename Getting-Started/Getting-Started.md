# Getting Started

Coi wraps your AI coding tool in an Incus system container with network controls and opt-in security monitoring. Your SSH keys and host environment variables (except `TERM`) stay out unless you pass them in. Setup takes about 10 minutes the first time — after that, starting a session is a single command from any project directory.

## Prerequisites

- **Linux** (Ubuntu, Fedora, Arch, and others) — native Incus support
- **macOS** — requires [Colima](https://github.com/abiosoft/colima) or [Lima](https://github.com/lima-vm/lima) to provide a Linux VM; Coi manages this transparently
- **Windows** — not natively supported; use WSL2 with a Linux distribution inside

Platform-specific setup (Incus installation, nftables/passwordless sudo, group membership) is covered in the setup guides:

- [Linux Setup Guide](Linux-Setup-Guide)
- [macOS Setup Guide](macOS-Setup-Guide)

Complete those steps first, then return here.

## Step 1: Install Coi

Run the install script from the [Coi repository](https://github.com/coipond/coi):

```bash
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash
```

On a Mac, use the one-command installer `install-macos.sh` instead ([One-Command Install](macOS-Setup-Guide#one-command-install-install-macossh)); it sets up its own Lima VM. If you set up a Colima or OrbStack VM by hand, run the command above inside that VM instead.

This installs the `coi` binary. It does not set up shell completions; see [Shell Completion](Container-Operations#shell-completion). Verify it worked:

```bash
coi --version
```

### Verify a Downloaded Release

Every asset of a [release](https://github.com/coipond/coi/releases), `checksums.txt` included, has a GitHub build provenance attestation. It proves the file was built from the coi repository by its release workflow, which a checksum from the same release page cannot. To check a binary you downloaded by hand (`coi-linux-amd64` or `coi-linux-arm64`), use the [GitHub CLI](https://cli.github.com/), logged in with `gh auth login`. Run it before you install the binary:

```bash
gh attestation verify coi-linux-amd64 --repo coipond/coi --signer-workflow coipond/coi/.github/workflows/release.yml
```

To check `checksums.txt`, download it from the same release first (replace `<version>` with the release tag, e.g. `v0.19.0`):

```bash
wget https://github.com/coipond/coi/releases/download/<version>/checksums.txt
gh attestation verify checksums.txt --repo coipond/coi --signer-workflow coipond/coi/.github/workflows/release.yml
```

The command exits non-zero when the file has no valid attestation from that workflow.

## Step 2: Build the Container Image

Coi needs a base container image before it can start sessions. This is a one-time step that downloads and configures the Ubuntu base image with your AI tool and Coi's monitoring components.

> **Note: Activate the `incus-admin` group first**
> `coi build` needs the `incus-admin` group active in your session. If `install.sh` (or you) added you to it during setup, this session does not have it yet and `coi build` says so. Run `newgrp incus-admin` in this shell, or start a fresh login session — on a Linux host, log out and back in (a new terminal window is not enough). In a Lima or Colima VM, use `newgrp` or restart the VM: Lima reuses one SSH connection, so a re-login does not activate the group (the Mac one-command installer restarts its VM for you). Coi can also run the build under `sudo` with the group active, but only when you are already a member and passwordless `sudo` runs your commands.

```bash
coi build
```

This takes 5-10 minutes depending on your connection. You only need to run it again after a Coi update that changes the image, or when you want to rebuild with a new Ubuntu base.

> **Note: Which AI tools are in the image**
> The image installs Claude Code, opencode2, and pi. To use Codex CLI, omp, goose, or opencode (v1), list them in `[container.build] agents` before you build; setting `agents` replaces that default set (for example `agents = ["claude", "codex"]`). See [Supported Tools](Supported-Tools).

> **Note: Interactive Build Prompt**
> If you run `coi shell` before building, Coi detects the missing image and offers to build it interactively. You can answer yes and skip this step entirely.

## Step 3: Start Your First Session

Navigate to a project directory and start a session:

```bash
cd ~/your-project
coi shell
```

Coi creates an isolated container, mounts your project at `/workspace` inside it, starts tmux, and launches your AI tool. You are now inside the container with your AI assistant ready to use.

Coi runs Claude Code by default. If your Claude Code login is stored in files on the host, Coi copies it into a new container; otherwise Claude Code shows its login screen on first run. On macOS the login lives in the Keychain, which the VM cannot read, so expect that login screen there (see [Claude Auth on macOS](macOS-Setup-Guide#claude-auth-on-macos-keychain)). To use another tool, set `[tool] name` in your config — see [Supported Tools](Supported-Tools) for the list and each tool's login.

The first session for a given project takes a few seconds to start. If startup takes tens of seconds instead, run `coi health` — a warning on the storage pool means it is slow (the `dir` driver or an LVM pool without a thin pool) or nearly full (<5GB free or >80% used). Recreate a slow pool with a copy-on-write driver (zfs/btrfs; re-running `install.sh` sets one up when it can). By default each session starts a fresh container; see [Persistent Sessions](#persistent-sessions) to reuse one.

## Step 4: Do Some Work

Inside the container, everything works as you would expect. Your AI tool can read and modify files in `/workspace` (your project), run shell commands, install packages, and use the internet. What it cannot do by default:

- Access your SSH keys or home directory on the host
- Reach other machines on your local network
- Modify git hooks, `.vscode/`, or other supply-chain-sensitive paths

Two defaults surprise first-time users:

- **Protected branches.** By default, git hooks in the container refuse commits on, and pushes to, `main` or `master`, so the agent works on a feature branch instead. The hooks guard against accidents, not a determined workaround: they skip the first commit of a new repository, and a repository that sets its own hooks path (`core.hooksPath`, e.g. husky) has no guard. Only your own config changes the list — a cloned repository cannot. See [Configuration → Protected Branches](Configuration#protected-branches).
- **Permission prompts are bypassed.** Coi starts Claude Code, opencode, opencode2, Codex CLI, and goose so they run commands without asking. Set `[tool] permission_mode = "interactive"` to stop the bypass and turn each tool's own permission prompts back on (pi and omp ignore this). See [Supported Tools → Permission Mode](Supported-Tools#permission-mode).

When you are done, end the session cleanly from inside the container:

```bash
close        # or: sudo poweroff
```

> **Note: Use `close` Not `exit`**
> Typing `exit` in the bash prompt exits the shell but leaves the container running. Use `close` (a Coi-provided alias for `poweroff`) to properly end the session, save state, and clean up the container.

Coi saves your AI tool's conversation history to `~/.coi/sessions-<tool>/` on the host, then deletes the container.

## Step 5: Resume Where You Left Off

To pick up where you left off:

```bash
coi shell --resume
```

This restores your AI tool's conversation history in a fresh container. The container itself is new (clean system state), but your conversation context is intact.

## Parallel Sessions

You can run multiple sessions against the same project simultaneously - each gets its own isolated container with a separate home directory and process space:

```bash
# Terminal 1
coi shell    # slot 1 — working on feature A

# Terminal 2
coi shell    # slot 2 — working on feature B in parallel
```

List all running sessions:

```bash
coi list
```

## Persistent Sessions

By default, containers are deleted when a session ends. If you install packages or build artifacts that you want to keep, enable persistence in config (there is no `--persistent` flag — persistence is a per-project or per-profile setting):

```toml
# ./.coi/config.toml (or a profile's config.toml)
[container]
persistent = true
```

```bash
coi shell                 # container now survives exit
coi attach                # reconnect to the one running session
```

`coi attach` reconnects to your one running session; with several running, name the container (`coi attach <name>`). It reattaches to the container's tmux session; if that has ended — for example after `exit` — `coi attach --bash` opens a plain shell instead. Once the container is stopped (for example by `close`), run `coi shell` to start it again. See [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions).

## What to Read Next

Once you have a session working, the most useful next steps are:

- [Supported Tools](Supported-Tools) - Pick your AI tool, log it in, and set its permission mode
- [Configuration](Configuration) - Customize network mode, resource limits, environment variable forwarding, and mounts
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - Understand ephemeral vs. persistent sessions, slots, SSH agent forwarding, and aliases
- [Network Isolation](Network-Isolation) - Choose the right network mode for your threat model
- [Security Best Practices](Security-Best-Practices) - Recommended settings for working with untrusted codebases
- [Architecture and Security Model](Architecture-and-Security-Model) - Understand what Coi protects against and where its limits are

## See Also

- [Linux Setup Guide](Linux-Setup-Guide) - Platform prerequisites for Linux
- [macOS Setup Guide](macOS-Setup-Guide) - Platform prerequisites for macOS via Colima/Lima
- [Configuration](Configuration) - Full configuration reference
- [Troubleshooting](Troubleshooting) - If something does not work as expected
