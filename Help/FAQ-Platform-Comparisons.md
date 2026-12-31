# FAQ: Platform Comparisons

Common questions about how Coi compares to other isolation and containerization approaches.

## Why Not Just Use Docker With a Volume?

A Docker container with a volume mount gives you filesystem isolation - but that is only one layer of defense, and not the most important one for AI agents.

| Capability | Docker + Volume | Coi |
|------------|----------------|-----|
| **Filesystem isolation** | Yes | Yes |
| **Credential isolation** | Manual (you decide what to mount) | Partly (by default, only the AI tool's own credentials are copied in, if they exist on the host (a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet); the AI tool and every process it starts can read them) |
| **Reverse shell detection** | No | Optional (real-time process monitoring; off by default, needs `[monitoring] enabled`) |
| **Data exfiltration detection** | No | Optional (filesystem I/O monitoring, plus nftables network logging with `[monitoring.nft] enabled`; off by default, needs `[monitoring] enabled`) |
| **Network filtering** | Basic (`--network none` or full access) | Granular (restricted/allowlist/none/open/learn modes) |
| **C2 port detection** | No | Optional (nftables logs connections to known C2 ports, does not block them; off by default, needs `[monitoring] enabled` and `[monitoring.nft] enabled`) |
| **Cloud metadata protection** | No | Yes (169.254.169.254 blocked) |
| **Supply-chain attack prevention** | No | Yes (`.git/hooks`, `.vscode`, `.husky` read-only) |
| **Automated threat response** | No | Optional (pause on HIGH if `auto_pause_on_high`, kill on CRITICAL if `auto_kill_on_critical` (pause a container the check sees as persistent, see [Automated Response](Security-Monitoring#automated-response)); both settings default to on; monitoring is off by default, needs `[monitoring] enabled`) |
| **Audit logging** | No | Optional (JSONL forensic logs written by the monitors; off by default, needs `[monitoring] enabled`) |
| **Session resume** | No | Yes (conversation history + credentials restored) |
| **File permission handling** | Manual UID mapping | Automatic UID mapping (idmapped mounts, raw.idmap, or the VM's own mapping on a Colima/Lima guest with matching UIDs, auto-selected) |
| **Docker-in-Docker** | Requires `--privileged` | Works unprivileged (systemd + nesting) |

Docker gives you a box. Coi gives you a box with [security monitoring](Security-Monitoring) - real-time kernel-level threat detection, automated response, and forensic audit logging. It is off by default (`[monitoring] enabled`).

Additionally, Docker application containers run a single process without an init system. Coi uses Incus system containers with full systemd, which means Docker, systemd services, and other system-level tools work natively inside the container without privileged mode.

## How Is Coi Different From Docker Sandboxes?

Docker Sandboxes runs each agent in a microVM. The `sbx` CLI runs on macOS, Windows and Linux, and it needs neither Docker Desktop nor Docker Engine. On Linux it supports Ubuntu 24.04 or later on 64-bit x86 or Arm, and local sandboxes need KVM with your user in the `kvm` group; Docker does not support Ubuntu derivatives such as Linux Mint or Pop!_OS ([install guide](https://docs.docker.com/sandboxes-cli/install/)). Coi is built specifically for Linux using Incus system containers:

- **System containers, not microVMs** - Coi's containers share the host kernel; a local Docker Sandbox is a microVM with its own Linux kernel and its own Docker Engine
- **Linux-first design** - Built for Linux from day one

Beyond architectural differences, Coi includes a [security monitoring](Security-Monitoring) layer: threat detection and automated response. Docker Sandboxes covers the network side: a default-deny policy and a log of allowed and blocked hosts (`sbx policy log`). Coi's monitoring is off by default (`[monitoring] enabled`). When on, Coi monitors processes for reverse shells and credential scanning, tracks filesystem I/O for data exfiltration, and, with `[monitoring.nft] enabled`, uses kernel-level nftables rules to detect and log suspicious network connections (C2 ports, cloud metadata endpoints, private network access outside `open` and `learn` mode; see [Network-Level Threats](Security-Monitoring#network-level-threats-nftables)). Threats trigger automated responses - HIGH severity events pause the container if `auto_pause_on_high`, CRITICAL events kill it if `auto_kill_on_critical` (pause a container the check sees as persistent; see [Automated Response](Security-Monitoring#automated-response)); both settings default to on - with every detected threat logged to JSONL audit files for forensic review.

## How Is Coi Different From DevContainers?

**Purpose:** DevContainers are for setting up development environments. Coi is for securely running AI coding tools that need broad system access.

**Security model:**

- **DevContainers** - Your code runs in the container, but typically with your host credentials mounted
- **Coi** - AI tools run in isolated containers with only their own credentials copied in (if they exist on the host; a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet), which the AI tool and every process it starts can read. Only your workspace is mounted, nothing else unless explicitly configured

**Architecture:**

- **DevContainers** - Application containers (Docker) without init systems
- **Coi** - System containers (Incus) with full systemd, can run Docker inside

Coi also includes [security monitoring](Security-Monitoring) that does not exist in the DevContainers ecosystem. It is off by default (`[monitoring] enabled`). Real-time process, filesystem, and kernel-level network monitoring detect threats like reverse shells, data exfiltration, and C2 connections - with automated container pause/kill responses based on threat severity (with `auto_pause_on_high` and `auto_kill_on_critical` enabled, both on by default).

## How Is Coi Different From Distrobox?

[Distrobox](https://github.com/89luca89/distrobox) is designed to feel like you are not in a container. It shares the host's home directory, network stack, display server, and often the entire filesystem. This is great for running desktop applications from different distros, but it is the opposite of what you want for an AI coding agent.

| Aspect | Distrobox | Coi |
|--------|-----------|-----|
| **Home directory** | Shared with host | Isolated per slot |
| **Network** | Shared with host | Isolated (restricted/allowlist/none/open/learn) |
| **Host filesystem** | Broadly accessible | Only workspace mounted |
| **Credentials** | Fully exposed | By default, only the AI tool's own credentials, copied in if they exist on the host (a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet) |
| **Security monitoring** | None | Optional (real-time threat detection; off by default, needs `[monitoring] enabled`) |
| **Purpose** | Run apps from other distros | Secure AI agent isolation |

Running an AI agent in Distrobox is essentially the same as running it directly on your host - it can access your SSH keys, read your `.env` files, reach your local network, and modify git hooks. Coi isolates all of these by default and adds [security monitoring](Security-Monitoring) (`[monitoring] enabled`, off by default) to detect malicious behavior in real time.

## Can I Use Lima/limactl or a Plain VM Instead of Coi?

You can run AI tools inside any Linux VM, but a plain VM provides only isolation - no security monitoring, no session management.

| Capability | Plain VM (Lima/etc.) | Coi |
|------------|---------------------|-----|
| **Filesystem isolation** | Yes | Yes |
| **Reverse shell detection** | No | Optional (off by default, needs `[monitoring] enabled`) |
| **Data exfiltration monitoring** | No | Optional (off by default, needs `[monitoring] enabled`) |
| **Network threat detection** | Manual firewall setup | Optional (nftables logging, off by default) |
| **Credential isolation** | Manual | Partly (by default, only the AI tool's own credentials are copied in, if they exist on the host (a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet); the AI tool and every process it starts can read them) |
| **Supply-chain protection** | No | Yes (read-only `.git/hooks`, `.vscode`) |
| **Session resume** | No | Yes |
| **Audit logging** | No | Optional (off by default, needs `[monitoring] enabled`) |
| **Startup time** | 30-60 seconds | 1-2 seconds |
| **Resource overhead** | Full VM (kernel + OS) | Container (shared kernel) |

Coi's value is not just isolation - it is the [security monitoring](Security-Monitoring) layer that detects and responds to threats in real time, once you turn it on (`[monitoring] enabled`, off by default). A VM is a locked room; Coi is a locked room with security cameras, motion sensors, and an automated response system.

## Quick Comparison: Coi vs. Other Tools

| Tool | Purpose | Credentials Isolated | Security Monitoring | AI Tool Support | Session Management | Best For |
|------|---------|---------------------|---------------------|-----------------|-------------------|----------|
| **Coi** | AI coding isolation | ⚠️ Partly (by default, only the AI tool's own credentials are copied in, if they exist on the host (a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet); the AI tool and every process it starts can read them) | ✅ Optional (process, filesystem, network with `[monitoring.nft] enabled`; off by default, needs `[monitoring] enabled`) | Built-in | Auto save/resume | Running AI coding tools securely |
| **Docker + Volume** | Basic isolation | ⚠️ Manual | ❌ No | Manual | Manual | Simple filesystem isolation |
| **Docker Sandboxes** | AI tool isolation | ⚠️ Partly (proxy-managed credentials stay outside the sandbox; a credential put in a sandbox environment variable is readable inside, and SSH agent forwarding is on by default) | ❌ No threat detection or automated response (network policy enforcement and a policy log) | Claude Code, Codex, Copilot, Cursor, Devin, Docker Agent, Droid, Kiro, OpenCode (Shell is agent-less) | Manual | Users who want each agent in its own microVM |
| **DevContainers** | Dev environment | ❌ No (typically mounted) | ❌ No | Manual | Manual | Reproducible development environments |
| **Distrobox** | Desktop apps/dev | ❌ No (shares home) | ❌ No | Manual | Manual | Running apps from different distros |
| **Plain VM** | General isolation | ⚠️ Manual | ❌ No | Manual | Manual | Full OS isolation without monitoring |
| **Bare metal** | Direct execution | ❌ No (full access) | ❌ No | Manual | None | Maximum performance, trusted environments |

**Choose Coi if:** You want AI to modify code without access to your SSH keys or host environment variables (except `TERM`), with real-time [security monitoring](Security-Monitoring) (`[monitoring] enabled`, off by default), automatic session management, and strong isolation.

## See Also

- [Architecture and Security Model](Architecture-and-Security-Model) - How Coi's defense layers work and what threat model it addresses
- [Security Monitoring](Security-Monitoring) - Real-time threat detection and automated response
- [Network Isolation](Network-Isolation) - Configuring network modes for different risk levels
- [FAQ](FAQ) - Return to the FAQ index
