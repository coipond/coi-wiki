# Architecture and Security Model

Coi is a session manager for AI coding tools built on Incus system containers. It combines container isolation with an opt-in security monitoring layer to address the specific risks that arise when giving an AI agent broad system access to a development environment. This page explains the threat model Coi was designed for, how its defense layers work, and where its boundaries are.

## The Problem

AI coding tools are powerful because they can run arbitrary shell commands, install packages, modify files, and interact with your development environment directly. That same power is what makes them risky to run without containment.

Running an AI tool directly on your host exposes:

- **Credentials** - SSH keys, shell environment variables, API tokens, and anything in your home directory
- **Local network** - Internal services, databases, other machines on your subnet
- **Supply chain** - Git hooks, VS Code extension configs, and other tooling that executes automatically during normal development workflows
- **Persistent state** - Any file the AI can write, it can also corrupt or exfiltrate

Coi's design goal is to give AI tools everything they need to be useful (your workspace, your project's tools, internet access) while containing the blast radius if something goes wrong.

## Threat Model

Coi is designed to limit damage from these specific threat categories:

**Credential exposure** - An AI tool operating in a compromised codebase, or tricked via prompt injection, may attempt to read SSH keys, environment variables, or cloud credentials and send them out over the network.

**Lateral movement** - Once inside a developer's machine, a malicious agent can scan and probe internal network services - CI systems, internal APIs, databases, other developer machines.

**Supply-chain attacks** - Git hooks (`.git/hooks/`), VS Code settings (`.vscode/`), and Husky configs (`.husky/`) execute automatically during commits, pushes, and editor events. A modified hook can silently run attacker code on the developer's host machine.

**Data exfiltration** - Source code, secrets embedded in files, and environment state can be copied and sent to an attacker-controlled server.

**Reverse shells** - An agent can spawn a process that connects back to an attacker, providing persistent remote access that survives the AI session.

**Persistent damage** - Without containment, AI-generated changes to system files, package managers, or shell configuration persist after the session ends.

## Defense Layers

Coi addresses these threats through multiple independent layers. No single layer is sufficient on its own.

### Container Isolation

Each session runs inside an Incus system container - a full Linux OS instance with its own init system (systemd), user space, and filesystem. The container shares the host kernel but has isolated everything else.

What is mounted into the container:

- Your workspace directory (read-write)
- Essential config files (credentials, settings) of the AI tool the session runs - copied in at session start if they exist on the host (a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet), not bind-mounted from your live home directory

What is not accessible inside the container by default:

- Your SSH keys and `~/.ssh`
- Your home directory
- Your shell environment variables except `TERM` (others must be explicitly forwarded via `forward_env`)
- Any other host filesystem path

File ownership is handled automatically: Coi selects per container between Incus idmapped (`shift=true`) mounts and a `raw.idmap` mapping, checking each mount source's filesystem before start (FUSE-family/9p sources get `raw.idmap`) and falling back automatically when a kernel or filesystem cannot do idmapped mounts. On a detected Colima/Lima guest whose VM user's UID matches the container's `code` UID, neither is used — the VM maps UIDs itself. Usually the AI tool sees files owned by its `code` user without any manual `chown` or privilege escalation. On macOS VM hosts (Colima/Lima/OrbStack) see the [macOS Setup Guide](macOS-Setup-Guide) for the mechanism details.

### Credential Handling

Coi copies the credentials of the AI tool the session runs (e.g., `~/.claude/.credentials.json`) into the container at session start, if they exist on the host. The exception is a plain `coi shell` that reuses a container: once the container has any of the tool's config files, it copies none of its host config or credential files; a host login added later reaches the container through `coi shell --resume`, which needs a saved session of that tool. A plain `coi run` (a command or the `coi-run` script) copies no tool config or login files of its own — a `[[credentials]]` entry naming the tool's bundle is copied like any other entry, on every run; a `coi run` with a prompt (`--prompt`, `--prompt-file`, `--prompt-name`) copies them on every run, also into a reused container. The AI tool and every process it starts can read the copied files. The same holds for what you pass in with `forward_env`, `[[credentials]]`, `[defaults.environment]` or a profile's `[environment]`, and for the env vars that `[defaults.env_commands]` or a profile's `[env_commands]` set from host command output (see [Configuration](Configuration#full-config-reference) and [Profiles → Available Fields](Profiles#available-fields)). The built-in [`hardened` profile](Profiles#built-in-hardened-profile-safe-open-for-untrusted-repos) does not change this. Use short-lived or scoped tokens where the provider supports them. See [Limits and Non-Goals](Limits-and-Non-Goals#copied-tool-credentials-are-readable-by-the-agents-processes).

Coi copies these files rather than bind-mounting live config directories. This means:

- The AI tool can authenticate, but the credentials are a point-in-time copy, not a live window into your home directory
- No arbitrary credential files are reachable - only what Coi explicitly copies
- SSH keys are not copied unless you list them in `[[credentials]]`; SSH agent forwarding (`[ssh] forward_agent = true`) uses a socket proxy rather than copying key material

### Network Isolation

Network access is controlled by host-side nftables rules in Coi's own tables. The filter rules in the `ip coi` table (a forward-hook chain, plus an input chain for traffic to the host itself) are scoped by container IP address. In restricted, allowlist and none modes, Coi also adds two ingress chains to the `netdev coi` table, bound to the container's host-side veth. The IPv6 drop chain drops all IPv6 from the container. The boot block is temporary: it limits the container's traffic from right after the container starts until Coi's other rules are in place. Coi adds no boot block with `[network] use_sudo = false`, and in open and learn modes only `coi shell` adds it, when it can. Coi also keeps containers on the same bridge apart from each other in restricted, allowlist and none modes, with a bridge isolation chain and a hairpin chain in the `bridge coi` table. See [nftables Setup](nftables-Setup#key-points). Five modes are available:

**`restricted` (default)** - Internet access is allowed, but by default all RFC1918 private network ranges and 100.64.0.0/10 (CGNAT, tailnets) are blocked. With these defaults, the container can reach public services but not your internal network, databases, CI systems, or other machines on your subnet. Cloud metadata endpoints (169.254.0.0/16) are also blocked by default. `[network] allow_local_network_access = true`, `block_private_networks = false` and `block_metadata_endpoint = false` change these blocks; a project config or project profile cannot weaken them (see [Restricted Mode](Network-Isolation#restricted-mode-default)). Connections to known C2/backdoor ports are flagged by security monitoring when it is enabled.

**`allowlist`** - By default, only explicitly listed domains, IP or CIDR entries, `[[network.hosts]]` hosts, and the gateway's DHCP and ping are reachable; settings change this (see [Allowlist Mode](Network-Isolation#allowlist-mode)). Everything else is denied. Use for untrusted projects where you want to constrain which external services the AI can contact.

**`none`** - No outbound network beyond the gateway's DHCP and ping: allowlist mode that opens nothing. `allowed_domains`, `[[network.hosts]]`, `allowed_ports`, `dns_servers`, `allow_local_network_access` and `allow_host_access` are ignored, and DNS is blocked. Use for a container that needs no network. See [None Mode](Network-Isolation#none-mode).

**`open`** - No egress filtering except the cloud metadata range 169.254.0.0/16, blocked by default (`[network] block_metadata_endpoint`). The metadata block needs nftables plus passwordless sudo for `nft`; without them, open mode does not start unless `[network] block_metadata_endpoint = false` (see [Open Mode](Network-Isolation#open-mode)). Coi also drops IPv4 packets that a container sends through the gateway to another container on the same bridge, except in the setups listed in [nftables Setup](nftables-Setup#key-points). Use only for fully trusted projects that require local network access, or when nftables/passwordless sudo is unavailable (or `[network] use_sudo = false` is set).

**`learn`** - Runs as `open` and records the address, protocol and port of each new IPv4 TCP or UDP connection the container opens, up to 65535 distinct combinations per session. When `coi shell` returns or `coi run` finishes, coi prints a suggested `[network] allowed_domains` list for `allowlist` mode, without private (RFC1918, 100.64.0.0/10), link-local, loopback and multicast addresses. If no address was recorded, or all are in these ranges, coi prints no list. Review the list before use. Needs nftables plus passwordless sudo for `nft` (see [Learn Mode](Network-Isolation#learn-mode)).

See [Network Isolation](Network-Isolation) for the full configuration reference.

### Supply-Chain Protection

Selected paths inside the container are mounted read-only to prevent an AI tool from modifying code that executes automatically during normal developer workflows:

- `.git/hooks/` - Scripts that run on commit, push, merge, etc.
- `.vscode/` - VS Code workspace settings and extension configs
- `.husky/` - Git hook manager configs

These paths are write-protected from inside the container regardless of the network mode. An AI tool cannot make a change here that would silently execute on the developer's host at the next `git commit`.

> **Warning: Read-Only Protection Can Be Disabled**
> Setting `[security] disable_protection = true` removes all read-only enforcement on these paths. Only do this if you fully understand the supply-chain risk. See [Security Best Practices](Security-Best-Practices) for more.

### Security Monitoring

When enabled (`[monitoring] enabled = true`; off by default), Coi runs an active monitoring process that watches AI tool behavior in real time and responds automatically to detected threats. Monitoring operates at three levels:

**Process monitoring** - Watches all processes spawned inside the container for patterns associated with reverse shells (outbound connections on non-standard ports, common shell-over-network tools), environment scanning (commands such as `env` or `printenv`, reads of `/proc/*/environ`), and suspicious process trees.

**Filesystem monitoring** - Tracks I/O patterns associated with bulk data exfiltration - unusually high read rates across large numbers of files, access to paths outside the workspace, etc. Opening `/etc/shadow`, `/etc/gshadow` or root's SSH private keys is flagged; opening the agent's own credential files, such as `~/.claude/.credentials.json`, is not, but writing to them is (see [Security Monitoring → Sensitive File Access](Security-Monitoring#sensitive-file-access)).

**Network monitoring** (requires `[monitoring.nft] enabled = true`; skipped with `[network] use_sudo = false`) - Uses kernel-level nftables rules to detect and log connections to blocked destinations. The monitor sees only IPv4 traffic that the host forwards, not connections from the container to the host itself. Even when the container is in `open` or `learn` mode, it flags connections to common C2/backdoor ports and cloud metadata services, except a C2-port connection to a host and port you permitted explicitly; connections to private network ranges are flagged in the other modes, except a destination and port the firewall deliberately accepts. A connection to a public address on TCP port 8080, or on any C2 port over UDP, is logged only up to `rate_limit_per_second` and can go unflagged above it. See [Security Monitoring → Network-Level Threats](Security-Monitoring#network-level-threats-nftables).

Detected threats are classified by severity and trigger automatic responses:

| Severity | Response |
|----------|----------|
| INFO | Log to audit file |
| WARNING | Log and alert |
| HIGH | Log, alert, and pause the container if `auto_pause_on_high` is enabled |
| CRITICAL | Log, alert, and kill the container if `auto_kill_on_critical` is enabled (pause a container the check sees as persistent; see [Automated Response](Security-Monitoring#automated-response)) |

Detected threats are written to `~/.coi/audit/<container-name>.<YYYY-MM-DD>.jsonl`, one file per UTC day, for forensic review after a session; threats from the nftables monitor go to `<container-name>-nft.<YYYY-MM-DD>.jsonl` (see [Audit Log](Audit-Log)).

See [Security Monitoring](Security-Monitoring) for the full event catalog and configuration.

### Session Management

Sessions are ephemeral by default. When a session ends:

- The AI tool's conversation history and config are saved to `~/.coi/sessions-<tool>/`
- The container is deleted - any AI-generated changes to system state, installed packages, or container files are discarded
- Only your workspace files (which are mounted from the host) persist

This means a compromised or corrupted container is automatically cleaned up on exit. The next `coi shell` starts from a clean image.

Use persistent mode (`[container] persistent = true` in config or a profile) when you need the container state to survive (e.g., after installing tools or building artifacts), with the understanding that persistent containers accumulate state between sessions.

## How the Pieces Fit Together

```text
Host machine
├── Incus system container
│   ├── systemd (init)
│   ├── tmux
│   │   └── AI coding tool (Claude Code, opencode, etc.)
│   ├── /workspace  ← bind-mounted from host (read-write)
│   ├── /workspace/.git/hooks  ← read-only (supply-chain protection)
│   └── (rest of filesystem: isolated, ephemeral)
│
├── Security monitor (opt-in; watches container from host)
│   ├── Process watcher
│   ├── Filesystem watcher
│   └── Network watcher → ~/.coi/audit/<name>.<YYYY-MM-DD>.jsonl
│
└── nftables (Coi's own tables)
    ├── ip coi: filter rules applied per container IP
    ├── netdev coi: IPv6 drop and boot block on the container's host-side veth
    └── bridge coi: bridge isolation and hairpin chains on the container's bridge
```

By default, the workspace is mounted at `/workspace`; Coi mounts it at its host path instead for a linked git worktree Coi can resolve, or with `preserve_workspace_path`, unless the workspace is under a system directory (see [Preserve the Workspace Path](FAQ-Setup-and-Operation#can-i-preserve-the-workspace-path-inside-the-container)).

## What Coi Does Not Protect Against

Coi contains the blast radius of AI tool compromise. It does not prevent the AI from being tricked in the first place.

**Prompt injection** - Malicious content in files the AI reads (README, source code, web pages) can instruct the AI to take actions it otherwise would not. Coi limits what those actions can accomplish, but it cannot detect that an instruction is malicious.

**API key misuse** - If you give the AI an API key to use (e.g., AWS credentials to deploy something), a prompted AI can send those credentials to an attacker. Coi isolation does not protect credentials given to the AI, nor the AI tool's own credentials that Coi copies in (see [Limits and Non-Goals](Limits-and-Non-Goals#copied-tool-credentials-are-readable-by-the-agents-processes)).

**Insecure code generation** - Coi has no visibility into the quality or security of code the AI writes. Generated code may contain SQL injection, XSS, hardcoded secrets, or other vulnerabilities.

**Workspace file exfiltration** - The workspace is mounted read-write and the AI can read any file in it. In `allowlist` mode, Coi limits where those files can go; in `restricted` mode, any public host can receive them. Coi does not prevent the AI from reading your source code.

For the other limits (tool credentials readable in the container, open egress in `restricted` mode, bypassed permission prompts, monitoring off by default), see [Limits and Non-Goals](Limits-and-Non-Goals).

For a full picture of what Coi protects and does not protect, see [Does Coi prevent prompt injection attacks?](FAQ-Security-and-Trust#does-coi-prevent-prompt-injection-attacks) in the FAQ.

## When Coi Is the Right Tool

Coi is well-suited when:

- You are running an AI tool with broad shell access (Claude Code, opencode, Codex)
- You are working in a codebase you did not write and have not fully audited
- You want AI help on a project without exposing your host credentials
- You run multiple AI sessions in parallel across different projects
- You want forensic logs of what an AI tool did during a session

Coi is probably overkill when:

- You are running a purely generative AI (no tool use, no shell access)
- You fully trust the codebase and have no sensitive credentials on your machine
- You only need filesystem isolation and have no threat model for network or supply-chain attacks

## See Also

- [Limits and Non-Goals](Limits-and-Non-Goals) - What Coi does not protect by default, and its non-goals
- [Security Monitoring](Security-Monitoring) - Full event catalog, severity levels, and monitoring configuration
- [Network Isolation](Network-Isolation) - Configuring restricted, allowlist, none, open and learn network modes
- [Security Best Practices](Security-Best-Practices) - Recommended settings for different risk levels
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How ephemeral and persistent sessions work
- [FAQ](FAQ) - Common questions about Coi's security model and comparisons with other tools
