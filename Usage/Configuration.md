# Configuration

## Configuration Files

Coi uses TOML configuration files. The primary user config lives at:

```text
~/.coi/config.toml
```

Create this file manually, or run `coi profile create default` to write a commented starter (it never overwrites an existing file; without `$HOME` it fails — see [Without `$HOME`](#without-home)). See the [Full Config Reference](#full-config-reference) below for a complete example you can copy and trim down.

## Without `$HOME`

When `$HOME` is unset or empty, coi has no home directory. It then keeps the user config, the user profiles, `aliases.json`, the immutable-lock manifests and the network cache in a per-user directory instead of under `~/.coi`:

1. `$XDG_RUNTIME_DIR/coi`, when `$XDG_RUNTIME_DIR` is set to an absolute path
2. otherwise `/tmp/coi-<uid>`, where `<uid>` is the current uid

coi creates the directory with mode `0700`. It holds `config.toml`, `profiles/`, `aliases.json`, `immutable-locks/` and `network-cache/`. With `$HOME` set, all of these stay under `~/.coi`.

The user config and the user profiles in that directory are untrusted, like a project config: what a project config cannot set, they cannot set either (see [What You Can Set In `.coi/config.toml`](#what-you-can-set-in-coiconfigtoml) and [Profiles - Directory Structure](Profiles#directory-structure)). `$COI_CONFIG` stays trusted: when it points at a file in that directory, that file and the profiles next to it are trusted.

`coi profile create default`, which writes the user config, fails without `$HOME` with `failed to determine home directory: <reason>` unless `--project` is set; create the file by hand.

When that directory cannot be created or checked, or an existing one is not a directory, belongs to another user or is group or world writable, coi refuses it. Every config load then prints one line on stderr — `WARNING: user config and profiles not loaded: <reason>` — and loads no user config and no user profiles; the project config and `$COI_CONFIG` still load. The `<reason>` is one of:

```text
failed to create runtime directory: <reason>
failed to check runtime directory: <reason>
runtime directory <dir> is not a directory; remove it or set $HOME
runtime directory <dir> belongs to uid <N>, not to the current user (uid <M>); remove it or set $HOME
runtime directory <dir> is group or world writable (mode <NNNN>); run chmod 700 on it or set $HOME
```

Loading `aliases.json` then fails with `failed to locate alias registry: <reason>` (see [Container Aliases](Container-Lifecycle-and-Sessions#container-aliases) for what each command does when the registry cannot load). Saving an immutable-lock manifest fails, logged as `Warning: Cannot save immutable lock manifest, so protected paths get no immutable attribute: locate manifest dir: <reason>`, and every network cache operation fails with the same reason.

## Configuration Hierarchy

Settings are loaded in order, with later sources overriding earlier ones:

| Priority | Source | Path |
|----------|--------|------|
| 1 (lowest) | Built-in defaults | embedded `profiles/default/config.toml` |
| 2 | User config | `~/.coi/config.toml` |
| 3 | Project config | `./.coi/config.toml` (current directory) — a `.coi` owned by neither the current user nor root is skipped, see [Per-Repository Configuration](#per-repository-configuration) |
| 4 | `$COI_CONFIG` file | the file `$COI_CONFIG` points at, if set — loaded in addition to, and on top of, both files above |
| 5 (highest) | Profile | selected with `coi shell/run --profile <name>` |

With `-w <dir>` or an alias whose workspace is another directory, that workspace's `.coi/config.toml` is not layer 3: it is merged after layers 1-4 and an explicit `--profile` (which then applies four of its sections again), but before an alias's saved profile and a `[defaults] profile`, as the `--profile` exception below describes.

Each layer only overrides the fields it explicitly sets. Unset fields inherit from the previous layer.

Two exceptions:

- **On-only flags.** `[paths] preserve_workspace_path`, `[incus] disable_shift` and `[security] disable_protection` can only be turned on. Once a layer sets one to `true`, a later layer's `false` does not turn it off. This applies to config files, profiles and profile inheritance alike. For example, with `preserve_workspace_path = true` in `~/.coi/config.toml`, a profile that sets `preserve_workspace_path = false` still mounts the workspace at its host path. To turn the flag off, remove the `true` from the earlier layer.
- **`--profile` with another workspace or an alias.** An explicit `--profile` is applied before the project config of a workspace other than the current directory (`-w <dir>`) or of an alias whose workspace is another directory. coi then applies the profile's `[container]`, `[network]`, `[monitoring]` and `[limits.runtime]` sections again. So the profile still wins for those four (image, persistent, storage pool and build; network isolation; monitoring; the runtime limit) — except that a project profile (under the current directory's `.coi/profiles/`) can only tighten `[monitoring]` and `[limits.runtime]` and cannot weaken `[network] mode` with the values it sets itself (values it inherits from `hardened` or a profile of your own win like any profile) — and that project config wins for the rest (for example `[limits.cpu]`, `[limits.memory]`, `[limits.disk]`, `[tool]`, `[timezone]`). For example, if the profile sets `[limits.cpu] count = "4"` and `/path/to/project/.coi/config.toml` sets `count = "1"`, then `coi shell --profile <name>` run from that project gets 4 CPUs, and `coi shell --profile <name> -w /path/to/project` run from another directory gets 1. Exception: the built-in `default` profile — and any profile that inherits from it — is a copy of your own config, made before that project config was read, so re-applying it would erase the project's stricter values: for those profiles the project config wins for `[limits.runtime]`, and for `[monitoring]` and `[network]` apart from the values the profile sets itself. `[container]` still follows the profile. A profile selected with `[defaults] profile` (no `--profile` flag) is applied after that project config and wins for all sections. An untrusted project config cannot weaken network, monitoring, the runtime limit, security or git settings this way: coi strips the weakening keys from it first.

A config file or profile with a key coi does not know (a typo, or a removed or renamed key) fails to load, and the error names each unknown key.

There is no environment-variable config layer: the legacy `CLAUDE_ON_INCUS_*` and `COI_LIMIT_*` overrides were removed — they silently outranked explicit config. `$COI_CONFIG`, `COI_TRUST_ALL`, `COI_CONTAINER_PREFIX` and test/debug toggles still exist (see [Environment Variables](#environment-variables)), but they select config files, gate trust, or diagnose — they do not set config keys. CLI flags are operational only (`--workspace`, `--slot`, `--resume`/`--continue`, `--profile`) and never carry configuration.

## Per-Repository Configuration

Place a `.coi/config.toml` file in any repository root to auto-configure Coi for that project. When you run `coi shell` from that directory, the project config is automatically loaded.

**Key points:**

- Only the fields you set are overridden - everything else inherits from your user and system defaults
- The file uses the same TOML format and sections as the user config
- The `.coi/` directory can also contain build scripts, profile directories, and other project assets
- Useful for teams: commit `.coi/` to the repo so every developer gets the same environment and resource limits without touching their personal config. A custom `[container] image` lives in the Incus store of the machine that built it: committing the name does not give it to the others. To have Coi build it on each machine, the committed config or profile also needs a `[container.build]` with a `script` or `commands`, and each developer builds the image locally (see [Image Management - Team Images](Image-Management#team-images))

> **Note:** Project config lives in `.coi/config.toml`, not `.coi.toml`. Coi refuses to start if a `.coi.toml` file is detected, displaying the command that moves it: `mkdir -p .coi && mv .coi.toml .coi/config.toml`. A `.coi.toml` owned by neither the current user nor root is skipped with a warning naming its path and owner instead; when `$COI_CONFIG` names that file, coi prints no warning and loads it as trusted. A `.coi.toml` owned by the current user or root still stops coi, even when `$COI_CONFIG` names it.

A `.coi` in the current directory that belongs to neither the current user nor root is not read: coi skips its `config.toml`, does not scan its `profiles/`, and does not use its `[container] alias` for the current-directory alias lookup. The same check covers the `.coi` of a `-w <dir>` or alias workspace: its `config.toml` is not applied. Each path is reported at most once per coi run, even when coi loads the config more than once:

```text
WARNING: project config <path> not loaded: it belongs to <owner>, not to the current user or root
```

`<path>` is the `.coi` path. `<owner>` is `<name> (uid N)`, or `uid N` when no user name resolves for that uid. The check covers a directory, a file or a symlink; for a symlink the owner of the entry and of its target both count, and a symlink whose target does not exist is judged by its own owner. A root-owned `.coi` is read. When `$COI_CONFIG` names a file inside such a `.coi`, coi loads that file and the profiles next to it as trusted; the `.coi/config.toml` itself stays skipped unless it is the file `$COI_CONFIG` names. The warning is suppressed only when that file is directly in the `.coi` path; a deeper file inside it still prints one.

### Example `.coi/config.toml`

```toml
# my-project/.coi/config.toml - project-specific overrides

[container]
image = "coi-rust"
persistent = true
# alias = "my-rust-project"
# storage_pool = ""

[defaults.environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

With this file in your repo root and a user config that sets `code_uid = 1000` and `group = "incus-admin"`, those user settings still apply - only `image`, `persistent`, `environment`, and `limits` are overridden by the project config.

### What You Can Set In `.coi/config.toml`

Any section from the full config is valid in a project config:

| Section | Example use case |
|---------|-----------------|
| `[container]` | Image, persistence, delete protection, alias, storage pool, shutdown/readiness timeouts (but `session_name` and `docker = true` are **trusted-scope config only** — ignored from project config; `docker = false` is honored) |
| `[defaults]` | Environment variables, `forward_env`, and `profile` — the profile a no-flag `coi` uses (`forward_env` and `profile` are trusted-scope only; ignored with a warning from a project config, and `forward_env` also from a project profile). In profiles, `forward_env` is a top-level key, not under `[defaults]`. |
| `[limits.*]` | CPU, memory, disk, and runtime limits — but a project config or project profile may only tighten `[limits.runtime]` `max_duration`, `auto_stop`, `stop_idle_wait`, `stop_idle_max_wait`, `max_processes` and `restart_on_max_duration`: a weakening value is ignored with a warning |
| `[tool]` | Default AI tool, permission mode, executable (`binary`) — but `context_file`, `context_json_file`, `pre_launch` and `skills` are **trusted-scope config only** (ignored with a warning from a project config or a project profile) |
| `[network]` | Network isolation mode and allowed domains (but settings that weaken isolation — `mode = "open"`, `mode = "learn"`, `block_private_networks = false`, `block_metadata_endpoint = false`, `allow_local_network_access = true`, `allow_host_access = true` — and `[[network.hosts]]`, `dns_servers`, `allowed_ports`, `refresh_interval_minutes`, `use_sudo` are **trusted-scope config only** — ignored from project config; a project's `allowed_domains` is applied only after `coi trust` approves it) |
| `[mounts]` | Additional mount points (out-of-workspace mounts gated behind `coi trust`) |
| `[[sockets]]` | Forward host Unix sockets into the container (gated behind `coi trust`) |
| `[ports]` | Publish container TCP ports on the host — `pool` + `[[ports.map]]` (gated behind `coi trust`; see [Port Publishing](Port-Publishing)) |
| `[[credentials]]` | Copy credential files from host into the container (ad-hoc entries gated behind `coi trust`) |
| `[defaults.env_commands]` (+ `env_command_timeout`) | Mint env vars from host commands, and the duration bounding each invocation — **trusted-scope config only** (ignored from project config) |
| `[prompts]` | Named prompts for headless `coi run --prompt-name` — **trusted-scope config only** (ignored from project config) |
| `[git]` | Git settings — but `writable_hooks`, `name`/`email`, `seed_host_identity`, `readonly`, `strip_attribution`, `strip_attribution_patterns` and `protected_branches` are all **trusted-scope config only** (ignored from project config; a project config can't change the protected-branch list) |
| `[ssh]` | SSH agent forwarding (`forward_agent = true` is **trusted-scope config only** — ignored with a warning from a project config or a project profile; `forward_agent = false` is honored) |
| `[timezone]` | Container timezone (host, fixed, or UTC) |
| `[security]` | Add-only protections (`additional_protected_paths`, `secret_paths`) — everything that removes or replaces protection (`protected_paths`, `writable_paths`, `disable_protection`, `host_immutable`) and `reduce_kernel_surface`/`reduce_kernel_surface_strict`/`passwordless_sudo` are **trusted-scope config only** (ignored from project config) |
| `[monitoring]` | Security monitoring settings — a project config or project profile may only tighten them: a weakening value is ignored with a warning; `poll_interval_sec` is set by trusted-scope config only (any value different from the one in force is ignored, a stricter one too), `canary_paths` from a project config or project profile is always ignored, and `canary_files` can be turned on, not off (see `[monitoring]` in the full config reference below) |
| `[detection]` | Detection rule databases for `coi update patterns` — `gtfobins_dir` and `sigma_dir` are **trusted-scope config only** (ignored from project config; see [Updating Coi](Updating-Coi#updating-the-detection-databases-coi-update-patterns)) |
| `[clean]` | `coi clean` settings — `stopped_older_than` is **trusted-scope config only** (ignored with a warning from a project config or a project profile; see [Clean Up](Container-Operations#clean-up)) |
| `[exec]` | `coi container exec` limits — `timeout` and `max_output` are **trusted-scope config only** (ignored with a warning from a project config or a project profile; see [Execute Commands](Container-Operations#execute-commands)) |
| `profiles/` | Named configuration profiles (as [profile directories](Profiles)) |

A project config is untrusted, so coi holds back the entries it declares until you approve them with `coi trust`: out-of-workspace mounts, forwarded sockets, ad-hoc credential entries, port entries, and `allowed_domains`. The gated entries of a project profile need `coi trust --profile <name>`. An approval is stored per config file and pinned to a fingerprint of the entries it covers, so changing one of them needs approval again. `coi trust --list` prints every approval of every workspace as its fingerprint and the config file it covers; `coi untrust` revokes those of the current workspace, and with `--profile <name>` those granted for one of its project profiles.

## Full Config Reference

```toml
[container]
image = "coi-default"
# persistent = false           # unset by default; an explicit value overrides the
#                              # session's saved mode on --resume
# delete_protection = false    # Keep containers launched by coi shell and coi run
#                              # from deletion: coi kill and coi shutdown stop them
#                              # and keep them, coi clean skips them and coi
#                              # container delete refuses them, and incus delete
#                              # fails. Implies persistent when persistent is unset;
#                              # an explicit persistent = false with it is refused.
#                              # Clear it on one container with 'coi container
#                              # unprotect <name>'
storage_pool = ""              # empty = Incus default pool
# session_name = ""            # Key the session identity on this name instead of the
#                              # workspace path: the same persistent session (container,
#                              # slots, ports, saved sessions for --resume) continues
#                              # from ANY workspace location. Typically set in a profile
#                              # with persistent = true. Trusted scope only;
#                              # letters/digits/._-, starting alphanumeric, max 64 chars.
# alias = "myproject"          # Human-friendly name for this workspace's containers
# shutdown_timeout = 60        # Seconds to wait for graceful shutdown before force-killing (default: 60)
# ready_timeout = 30           # Seconds to wait for a launched container to become ready (default: 30)
#                              # Ready: it runs a command and, if the image boots systemd
#                              # (`/sbin/init`), PID 1 is systemd and boot has reached
#                              # sysinit.target (after boot empties /tmp)
#                              # Raise on slow hosts (nested virt, cold storage pools)
# docker = true                # Docker-in-container support (nesting + syscall interception,
#                              # default: true). false shrinks the shared-kernel attack surface.
#                              # An untrusted project config can set false, but not true.
# stale_base_check = "warn"    # "warn" (default), "error", or "off" — react when the image
#                              # is older than the base it was built from
# keep_on_failed_save = false  # Keep a stopped non-persistent container when saving its
#                              # session data fails, instead of deleting it (default: false)

[container.build]
# base = "ubuntu:26.04"        # Base to build from (default: "ubuntu:26.04" for coi-default,
#                              # "coi-default" for a custom image)
# script = "build.sh"
# commands = ["apt-get update"] # Inline build commands (alternative to script)
# compression = ""             # Image compression: "none", "gzip", "xz" ("" = Incus default)
# agents = ["claude"]          # AI agents to install (default set: claude, opencode2, pi;
#                              # codex, omp, goose and opencode (v1) are opt-in and must be listed explicitly)
# cloud_init = false           # Keep cloud-init in the built coi image. Off by default:
#                              # it ran on every container boot and slowed starts.
#                              # Takes effect on the next `coi build --force`.

[defaults]
# Profile a bare `coi` (no --profile) launches into; a bare `coi build` or
# `coi build --all` builds `coi-default` from it when the image it resolves to
# is unset or `coi-default`. Lowest-precedence profile source: an explicit
# --profile, an alias, and a --resume-remembered profile all win over it
# (`coi build --all` ignores --profile). Honored ONLY from trusted-scope
# config (~/.coi/config.toml / $COI_CONFIG); ignored (with a warning) from a
# project ./.coi/config.toml. An unknown name is a hard error for `coi shell`,
# `coi run`, and for `coi build` when it resolves its default source (a bare
# `coi build` or `coi build --all`).
# profile = "pickles"
# Forward host environment variables into the container by name
# Values are read from the host at session start - never stored in config
# forward_env = ["ANTHROPIC_API_KEY", "GITHUB_TOKEN"]
# Static environment variables set inside the container
# [defaults.environment]
# MY_VAR = "value"
# Command-sourced env vars: run a host command at session start and inject its
# trimmed stdout as the value — for minting short-lived secrets per session.
# Honored ONLY from trusted-scope config (~/.coi/config.toml / $COI_CONFIG);
# ignored (with a warning) from an untrusted project ./.coi/config.toml.
# [defaults]
# env_command_timeout = "30s"   # bounds each [env_commands] invocation (default 30s);
#                               # trusted-scope only. Also settable at a profile's root (see Profiles).
# [defaults.env_commands]
# AWS_BEARER_TOKEN_BEDROCK = "~/bin/mint-bedrock-key.sh"
# A name in forward_env, [defaults.environment] or [defaults.env_commands] must
# be a shell name: letters, digits and _, not starting with a digit. A name like
# MY-VAR stops `coi run` and every `coi shell` (attached, `--background`, or
# `[shell.tmux] enabled = false`) with `invalid environment variable name`; a
# forward_env name unset on the host is skipped with a warning instead. The
# values are not on the host `incus` command line.

# Named prompts for headless `coi run --prompt-name <name>` (see Headless
# Orchestration). Each value is an inline string OR a { file = "..." } table
# whose path resolves relative to this config file. TRUSTED-SCOPE ONLY: a
# [prompts] table in an untrusted project ./.coi/config.toml is stripped at load.
# [prompts]
# tidy = "Run the formatter and linter, commit any fixes."
# nightly-maintenance = { file = "prompts/nightly.md" }

[tool]
name = "claude"              # AI coding tool: "claude", "codex", "opencode", "opencode2", "pi", "omp", "goose"
                             # or a tool declared in ~/.coi/tools/<name>/tool.toml (see Adding New Tools);
                             # a built-in name always selects the built-in
permission_mode = "bypass"   # "bypass" (default) or "interactive"; any other value warns
                             # and runs as "bypass"
# binary = "/workspace/scripts/claude-wrapper.sh"
#                            # Optional: executable to launch instead of the tool's default
#                            # (e.g. a wrapper script); it receives the tool's usual arguments.
#                            # A plain command name or path — no spaces or shell syntax.
# Commands run inside the container, in order, before the tool starts in
# `coi shell` — e.g. install the workspace's dependencies.
# Output shows in the session; each command gets 5 minutes (it and anything it
# started are stopped after that); a failing or slow command is reported and
# the tool starts anyway; Ctrl+C skips the rest. Commands get no terminal input.
# TRUSTED-SCOPE ONLY: ignored (with a warning) from a project ./.coi/config.toml
# or a project profile. See "Running commands before the agent" below.
# pre_launch = ["npm install"]
# Host skill folders (each holding a SKILL.md), copied read-only into the
# selected tool's skills directory every time `coi shell` or `coi run` in
# prompt mode starts. TRUSTED-SCOPE ONLY.
# See "Installing Skills" below.
# skills = ["~/skills/release"]
# Path to a custom context file injected as ~/SANDBOX_CONTEXT.md by `coi shell`
# and by `coi run` in prompt mode.
# Supports ~ expansion. If empty, the built-in template is used.
# context_file = "~/my-sandbox-context.md"
# Also emit a structured, versioned ~/SANDBOX_CONTEXT.json companion for
# programmatic consumers (default: true).
# context_json = false
# context_json_file = "~/my-context.json"   # optional: custom JSON template
# NOTE: context_file / context_json_file are honored only from trusted-scope
# config (~/.coi/config.toml / $COI_CONFIG), not from a project ./.coi/config.toml.
# Auto-inject sandbox context into tool's native context system (default: true)
# Claude: writes to ~/.claude/CLAUDE.md; OpenCode: sets instructions field in opencode.json
# auto_context = true
# Tool memory in a reused persistent container: "keep" (default) or "fresh",
# which starts each new `coi shell` session without the tool's earlier memory.
# memory = "keep"

# Claude-specific settings
[tool.claude]
# model = "opus"             # Claude model, delivered as ANTHROPIC_MODEL: an alias
#                            # like "opus" or a full ID like "claude-opus-4-8".
#                            # Unset (default): Claude Code uses its own default.
# effort_level = "medium"    # "low", "medium", "high", "xhigh", "max", or "auto"
#                            # unset (default): user controls it interactively

[shell.tmux]
# enabled = true             # false = run the tool directly without a tmux
#                            # session (was the removed `--tmux` flag)
# right_click_menu = false   # true: right-click opens tmux's menu (split, swap, kill, zoom...)

[paths]
sessions_dir = "~/.coi/sessions"
storage_dir = "~/.coi/storage"
logs_dir = "~/.coi/logs"
# preserve_workspace_path = true  # Mount at same path as host instead of /workspace

[incus]
project = "default"          # Incus project for Coi containers/images; `coi build` works in any project, not just "default"
group = "incus-admin"
code_uid = 1000
code_user = "code"
# disable_shift = false      # Force UID shifting off; raw.idmap is used instead, except
#                            # on a detected Colima/Lima guest whose user UID matches the
#                            # container's code UID — there the VM maps UIDs itself. Rarely
#                            # needed: Coi checks the workspace/mount source
#                            # filesystems itself and skips shift for FUSE-family/9p sources
#                            # (OrbStack/Colima/Lima host shares), with an automatic
#                            # raw.idmap fallback when an idmapped-mount start fails anyway.
#                            # Keep it only for a source those checks clear but that still
#                            # can't do idmapped mounts. See the macOS Setup Guide.

[ssh]
forward_agent = false  # Forward host SSH agent (keys stay on host)

[network]
# mode = "restricted"        # "restricted" (default), "open", "allowlist", "learn", or "none"
# block_private_networks = true                      # Block RFC1918 / 100.64.0.0/10 from the container
# block_metadata_endpoint = true                     # Reject 169.254.0.0/16 (cloud metadata) in every mode
# allowed_domains = ["github.com", "pypi.org"]       # Only used in "allowlist" mode
# refresh_interval_minutes = 30                       # Max DNS refresh interval (actual uses DNS TTL if shorter)
# allow_local_network_access = false                  # Allow connections from entire local network
# allow_host_access = false                           # Let restricted/allowlist containers reach every service
#                                                      # on the host itself (allowlist mode still blocks DNS).
#                                                      # Trusted scope only.
# use_sudo = true                                      # false = never invoke sudo for nft/iptables (see "Running without sudo")
# dns_servers = ["192.168.1.2"]                        # Pin the resolvers the container may reach on port 53
#                                                      # (restricted mode; IPv4; not valid in allowlist mode).
#                                                      # Trusted scope only.
# allowed_ports = [80, 443]                            # Restrict outbound destination ports (restricted and
#                                                      # allowlist modes, LAN included). In allowlist mode, an
#                                                      # entry with its own ports uses those instead.
#                                                      # Trusted scope only.

# Static /etc/hosts entries with mode-aware firewall reachability.
# TRUSTED-SCOPE ONLY: entries in a project ./.coi/config.toml are ignored with a
# warning. See the Static Host Entries wiki page for the per-mode reachability rules.
# [[network.hosts]]
# ip        = "10.0.0.5"              # IPv4 address
# hostnames = ["db.internal", "db"]   # one or more names for that address

# [network.logging] was removed: a config file or profile that still sets it fails
# to load. For network threat events use [monitoring.nft]
# (see the Security Monitoring wiki page).

[mounts]
# Default mounts applied to all sessions
# [[mounts.default]]
# host = "~/.aws"
# container = "/home/code/.aws"
# readonly = false              # Set to true for read-only mount
# shift = true                  # Override UID/GID shifting for this mount (default: inherit
#                               # the session decision). Use shift = true when a writable mount
#                               # shows up owned by nobody:nogroup instead of the `code` user.

# See "Mounting Additional Files" section below for common mount patterns

# Forward host Unix sockets into the container via an Incus proxy device, so the
# host endpoint never enters the container (the building block for credential
# brokers). Sockets from an untrusted project ./.coi/config.toml are gated behind
# `coi trust`, like out-of-workspace mounts.
# [[sockets]]
# host = "~/.coi/broker.sock"    # host socket (~ expanded)
# container = "/run/broker.sock" # absolute path inside the container
# env = "AWS_BROKER_SOCK"        # optional: env var set to the container path

# Publish container TCP ports on the host via an Incus proxy device (the same
# primitive as [[sockets]], pointed the other way), so agent-started services
# are reachable at localhost:<port>. Loopback-only by default;
# gated behind `coi trust` from an untrusted project ./.coi/config.toml.
# See the Port Publishing wiki page for allocation, preflight, and trust details.
# [ports]
# pool = 3                       # identity-mapped ports per session (0-10):
#                                # host port == container port; exported as COI_PORTS,
#                                # and the sandbox context tells the agent to use them
# [[ports.map]]
# name = "web"                   # unique; exported as COI_PORT_WEB
# container = 3000               # TCP port inside the container
# host = 13000                   # optional exact host pin (omit = auto per session identity/slot)
# listen = "127.0.0.1"           # optional host listen address (default loopback;
#                                # "0.0.0.0" opts into LAN exposure)

# Copy credential FILES from host into the container at session setup — for
# tools that read credentials from disk rather than an env var
# or a socket. Files are pushed (not mounted), chowned to the container user,
# and optionally chmod'd; a missing host file is skipped with a log line.
# Coi copies these files when `coi shell` creates a container, on every
# `coi run`, and on `coi shell --resume` (which needs a saved session of the
# tool). A plain `coi shell` that reuses a container copies none of them.
# Reference a named bundle from Coi's built-in catalog (the same catalog
# claude/opencode/pi use for their own credentials):
# [[credentials]]
# bundle = "ollama"              # copies ~/.ollama/id_ed25519, mode 0600
# ...or declare an ad-hoc host/container pair for anything not yet cataloged.
# Ad-hoc entries from an untrusted project ./.coi/config.toml are gated
# behind `coi trust` (bundle references are never gated — the host path comes
# from Coi's own catalog, not the referencing config):
# [[credentials]]
# host = "~/.config/some-tool/token.json"            # host file (~ expanded)
# container = "/home/code/.config/some-tool/token.json" # absolute in-container path
# mode = "0600"                  # optional chmod after copy

[limits.cpu]
count = ""           # "2", "0-3", "0,1,3" or "" for unlimited
allowance = "50%"    # relative CPU weight "50%" or time slice "25ms/100ms"; "100%" = Incus default weight
priority = 0         # 0-10

[limits.memory]
limit = "80%"        # "512MiB", "2GiB", "80%" of host memory; "100%" for unlimited
enforce = "soft"     # "hard" or "soft"
swap = "true"        # "true", "false", or size like "1GiB"

[limits.disk]
read = ""            # bytes/sec: "10MiB", "1000iops" or "" for unlimited (no "/s" suffix)
write = ""           # bytes/sec: "5MiB" or "" for unlimited (no "/s" suffix)
max = ""             # Combined read+write limit
priority = 0
size = ""            # Rootfs disk quota: "" = unlimited, "20GiB" = cap (needs btrfs/zfs/lvm pool)
tmpfs_size = ""      # "" = disk-backed /tmp (default), "4GiB" = RAM-backed (opt-in)
tmp_max_age = "7d"   # Remove /tmp files unused this long; "0" = off
tmp_max_size = "4GiB" # Above this, remove the least recently used /tmp files; "0" = off

[limits.runtime]
max_duration = ""    # "2h", "30m" or "" for unlimited. A project config or project profile can only shorten it
max_processes = 10000 # processes and threads; 0 for unlimited. A project config or project profile can only lower it
auto_stop = true     # a project config or project profile cannot switch this off
stop_graceful = true
restart_on_max_duration = false # restart a coi shell still open in your terminal after a max_duration stop; a project config or project profile cannot switch it on
stop_idle_wait = "0"            # hold a coi shell's max_duration stop until no input for this long; "0" = stop at once. A project config or project profile can only shorten it
stop_idle_max_wait = "15m"      # longest stop_idle_wait holds that stop after max_duration is reached. A project config or project profile can only shorten it

[git]
writable_hooks = false  # Allow container to write .git/hooks
# name  = "Jane Dev"                  # pin the commit identity (overrides host git config)
# email = "jane@corp.example"         # ...both name+email required to take effect
# seed_host_identity = true           # default: copy host `git config --global` user.name/email
#                                     # (in a macOS VM: the Mac's gitconfig, then the VM's)
#                                     # into the container. Set false to keep only the fail-closed guard.
# readonly = true                     # LOCK the identity so the agent cannot commit as anyone
#                                     # else: mounts ~/.gitconfig read-only AND pins GIT_AUTHOR_*/
#                                     # GIT_COMMITTER_* env (beats `git -c user.*`) AND installs a
#                                     # root-owned post-commit hook that re-stamps any commit whose
#                                     # author/committer differs (corrects `--author=`, survives
#                                     # `--no-verify`). Needs a resolvable name/email; default off.
# strip_attribution = true            # default: a global commit-msg hook strips auto-injected AI
#                                     # attribution (Co-Authored-By trailers, "Generated with" footers)
#                                     # from every commit. Set false to keep tool attribution.
# strip_attribution_patterns = ["^X-Bot:"]  # replace the default strip patterns (grep -E, per line)
# protected_branches = ["main", "master"]   # default: the agent can't commit on, or push to,
#                                     # these branches — it works on a feature branch and opens
#                                     # a PR. Set [] to disable. See "Protected branches" below.

[security]
# host_immutable = true        # Apply chattr +i to protected paths (default: true)
# protected_paths = [".git/hooks", ".git/config", ".git/config.worktree", ".git/info/attributes", ".git/commondir", ".husky", ".vscode", ".coi", ".claude/settings.json", ".claude/settings.local.json", ".codex/config.toml", ".claude/hooks", ".pre-commit-config.yaml", "lefthook.yml", ".lefthook.yml", "lefthook-local.yml", ".lefthook-local.yml", ".lefthook", ".lefthook-local", ".mcp.json", ".gemini/settings.json", ".cursor/hooks.json", ".idea", ".devcontainer", ".devcontainer.json", ".npmrc", ".yarnrc.yml", ".pnpmfile.cjs", ".pnpmfile.mjs", ".irbrc", "irbrc", "_irbrc", ".pryrc", "mise.toml", ".mise.toml", "mise.local.toml", ".mise.local.toml", ".tool-versions"]
# additional_protected_paths = [".gradle", "Makefile"]
# writable_paths = [".claude/settings.json"]  # Remove entries from the effective protected paths so the
#                                             # container can write them (default: none). Trusted scope only.
# secret_paths = [".env", "*.pem"]            # Workspace-relative globs masked inside the container (contents
#                                             # hidden, not just read-only; default: none). Add-only, any scope.
# disable_protection = false
# reduce_kernel_surface = false        # opt-in kernel attack-surface hardening: deny the syscall
#                                      # families behind recent kernel escape chains (io_uring, bpf,
#                                      # userfaultfd, keyring) via security.syscalls.deny, and turn
#                                      # off Docker/nesting. Denied syscalls return EPERM. Default off;
#                                      # enabled by the built-in "hardened" profile. Trusted scope only.
# reduce_kernel_surface_strict = false # STRICT tier: also deny perf_event_open (a kernel-LPE vector).
#                                      # Implies reduce_kernel_surface. Removes kernel profiling (perf,
#                                      # async-profiler) but degrades gracefully. Trusted scope only.
# passwordless_sudo = true             # keep the image's NOPASSWD sudo rule for the code user (default).
#                                      # false runs the session without any sudo: the agent cannot become
#                                      # root or install system packages, so packages come from the image
#                                      # ([container.build] script or commands). Also turns Docker off (the
#                                      # docker socket gives root). Disabled by the built-in "hardened"
#                                      # profile. A session that would run as root (no code user in
#                                      # the image) does not start. Trusted scope only.

[timezone]
mode = "host"              # "host" (inherit from host, default), "fixed", or "utc"
# name = "Europe/Warsaw"   # IANA timezone name, only used when mode = "fixed"

[clean]
# stopped_older_than = "7d"  # coi clean deletes only stopped containers whose last start
#                            # (Incus last_used_at) is older; unset (default) = all stopped,
#                            # except persistent and delete-protected ones.
#                            # Trusted scope only (see Clean Up in Container Operations)

[exec]
# timeout = "30s"            # Go duration bounding one coi container exec ("30s", "5m");
#                            # unset (default) = no time limit. On expiry coi stops the
#                            # command; a plain or --capture --format=raw exec exits 124.
#                            # A -t/--tty exec is not timed out. Trusted scope only (see
#                            # Execute Commands in Container Operations)
# max_output = 0             # Bytes coi container exec --capture keeps per stream, head
#                            # and tail with the middle cut; unset (default) or 0 = keep
#                            # everything. Trusted scope only (see Execute Commands in
#                            # Container Operations)

[monitoring]
# A project .coi/config.toml or project profile may only tighten this section:
# coi ignores a value that switches monitoring, an auto-response, the forensic
# copy or DNS-query logging off, raises a threshold,
# shrinks rejected_burst_window_sec or [monitoring.nft] rate_limit_per_second,
# sets one of those negative, disables process_spawn_rate_threshold, picks a
# milder reverse_shell_one_liners mode, prunes the audit log sooner, or sets
# [monitoring.nft] lima_host. poll_interval_sec is set by trusted-scope config
# only: any value different from the one in force is ignored with a warning, a
# stricter value too. canary_paths from untrusted scope is ignored whatever it
# holds. canary_files can be switched on, not off.
# enabled = false                  # Enable background security monitoring
# auto_pause_on_high = true        # Pause container on high-severity threats
# auto_kill_on_critical = true     # Kill container on critical threats (pause a container the check sees as persistent)
# forensics_on_kill = false        # Keep a forensic copy (*-forensics-*) before an auto-kill deletes the container (a delete-protected one is stopped and kept unless it is ephemeral)
# reverse_shell_one_liners = "critical"  # python -c/perl -e/ruby -e/php -r class: "critical" | "warn" | "off"
# poll_interval_sec = 2            # How often to collect stats; trusted-scope config only
# file_read_threshold_mb = 50.0    # Alert if >N MB read in poll interval. Not checked
#                                  # while a session's monitor starts up (at most 30 s)
# file_read_rate_mb_per_sec = 10.0 # Alert on sustained read rate. Not checked while a
#                                  # session's monitor starts up (at most 30 s)
# process_count_threshold = 0      # Max processes before a fork-bomb alert (off by default; 0 does not cancel a value from a lower-priority config)
# process_spawn_rate_threshold = 0 # Max processes spawned per poll interval before an alert (0 = disabled)
# audit_log_retention_days = 30    # Days to keep audit log day files: a day file
#                                  # is deleted once its whole day is older
#                                  # (0 = keep everything, pruning off). Unset inherits the
#                                  # default (30 in the shipped profile). See the Audit Log page
# rejected_burst_threshold = 10   # Distinct firewall-rejected destinations that make a HIGH (one alone: WARNING)
# rejected_burst_window_sec = 60  # Window for rejected_burst_threshold (seconds)
# canary_files = false             # Plant decoy credential files in the code user's home
#                                  # (needs enabled = true; true in the hardened profile)
# canary_paths = ["password.txt", ".aws/credentials.bak", ".ssh/id_rsa_prod"]
#                                  # Decoys to plant, relative to the code user's home;
#                                  # replaces the built-in set ([] = plant none). Trusted scope only

[monitoring.nft]
# enabled = false                  # Enable nftables network monitoring
# rate_limit_per_second = 100
# dns_query_threshold = 100        # Alert if >N logged port-53 packets/min
# log_dns_queries = true
# lima_host = ""                   # Lima VM whose nft rules coi manages via limactl
#                                  # shell instead of locally; leave empty for coi
#                                  # running inside the VM. Trusted scope only: a
#                                  # project config's or project profile's value is
#                                  # always ignored

# === Profiles ===
# Profiles are self-contained directories under profiles/.
# See the Profiles wiki page for full documentation.
#
# Directory structure:
#   .coi/profiles/rust-dev/config.toml
#   .coi/profiles/python-ml/config.toml
#
# Use: coi shell --profile rust-dev
# List: coi profile list
# Show: coi profile info rust-dev
```

## Environment Variables

There is no env-var config layer. The legacy `CLAUDE_ON_INCUS_*` and `COI_LIMIT_*` overrides were removed entirely — a stray value in a shell profile could silently defeat explicit config. Their replacements are ordinary config keys:

| Removed variable | Config replacement |
|------------------|--------------------|
| `CLAUDE_ON_INCUS_IMAGE` | `[container] image` |
| `CLAUDE_ON_INCUS_PERSISTENT` | `[container] persistent` |
| `CLAUDE_ON_INCUS_SESSIONS_DIR` / `_STORAGE_DIR` | `[paths] sessions_dir` / `storage_dir` |
| `COI_LIMIT_CPU` / `_CPU_ALLOWANCE` | `[limits.cpu] count` / `allowance` |
| `COI_LIMIT_MEMORY` / `_MEMORY_SWAP` | `[limits.memory] limit` / `swap` |
| `COI_LIMIT_DISK_READ` / `_DISK_WRITE` | `[limits.disk] read` / `write` |
| `COI_LIMIT_DURATION` | `[limits.runtime] max_duration` |

`COI_CONFIG` still exists — it names an additional trusted config file, loaded after `~/.coi/config.toml` and the project config (so it has the highest file precedence); its directory is also scanned for `profiles/`. It does not configure anything itself.

`COI_TRUST_ALL=1` (also `true`/`yes`) skips the `coi trust` gate for project-config mounts, sockets, ports, ad-hoc credentials and `allowed_domains` — intended for CI; a repo's config cannot set it. `COI_CONTAINER_PREFIX` overrides the `coi-` container-name prefix.

Two diagnostic env vars also exist and, like `COI_CONFIG`, never configure anything — they only observe: `COI_TIMING_DEBUG=1` prints a startup timing breakdown to stderr at exit (including the time before the first phase), and `COI_TIMING_DEBUG_JSON=<path>` writes the same data as JSON. See [Profiling Slow Startup](Troubleshooting#profiling-slow-startup) in Troubleshooting.

## CLI Flags

Only operational, per-invocation flags remain on the CLI. Everything config-shaped — image, persistence, tool selection, tmux, network, mounts, environment, SSH, monitoring, timezone, resource limits — lives exclusively in config files or [profiles](Profiles). Using a removed flag fails with a migration hint naming the exact replacement key.

**Operational flags (global):**

```bash
coi shell \
  --workspace /path/to/project \
  --slot 2 \
  --resume \
  --profile rust-dev
```

`--workspace <dir>` names the project directory when coi runs from another one. Neither `coi shell` nor `coi run` accepts a workspace that contains coi's own `~/.coi` directory (the home directory, `/home`, `/`, also through a symlink); see [Troubleshooting - Workspace Refused](Troubleshooting#workspace-refused-it-contains-cois-own-directory).

**Shell-only flags:**

```bash
coi shell --no-tool        # Set up the container as usual, run bash instead of the AI tool (--debug is the same flag)
coi shell --background     # Run in background
coi shell --container NAME # Target specific container
coi shell --json           # Print the effective grants as one JSON line on stderr
```

**Removed flags and their config keys:**

| Removed flag | Config replacement |
|--------------|--------------------|
| `--image` | `[container] image = "..."` |
| `--persistent` | `[container] persistent = true` |
| `--tmux` / `--tmux=false` | `[shell.tmux] enabled = true/false` |
| `--tool <name>` | `[tool] name = "..."` (a per-tool [profile](Profiles) also carries the tool's whole setup) |
| `coi build --compression` | `[container.build] compression = "..."` |
| `coi shutdown --timeout` | `[container] shutdown_timeout = <seconds>` |

## Sandbox Context File

Coi automatically injects a `~/SANDBOX_CONTEXT.md` file describing the sandbox environment into the container of every `coi shell` session and every `coi run` in prompt mode (`--prompt`, `--prompt-file`, `--prompt-name`), and by default injects it into each built-in tool's native context-loading mechanism, and into a declared tool's `auto_context_file` (`auto_context = true`).

See the [Sandbox Context](Sandbox-Context) wiki page for full details on auto-context injection, per-tool behavior, disabling it, and using a custom (or JSON) context file.

## Mounting Additional Files

Use `[[mounts.default]]` to bring additional host directories into the container. Either TOML shape works in either scope: the nested `[[mounts.default]]` form shown here and the flat `[[mounts]]` form (same `host`/`container`/`readonly`/`shift` keys) are both accepted in top-level config **and** in a profile's `config.toml`, so a mount block can be copied between them verbatim.

Each mount entry accepts these fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | *(required)* | Host path to mount (supports `~` expansion) |
| `container` | string | *(required)* | Absolute path inside the container |
| `readonly` | bool | `false` | Mount the path read-only |
| `shift` | bool | *(inherit)* | Override UID/GID shifting for this mount (see [Per-mount UID/GID shifting](#per-mount-uidgid-shifting) below) |

> **Warning:** Always mount subdirectories, not the parent config directory. Mounting `~/.claude` or `~/.config/opencode` directly will conflict with Coi's own config injection and can silently overwrite your credentials and settings. Mount `~/.claude/commands` or `~/.config/opencode/agents` instead.

```toml
# Mount specific subdirectories - NOT the parent config dir
[[mounts.default]]
host = "~/.config/opencode/agents"
container = "/home/code/.config/opencode/agents"
readonly = true
```

**Mounting Claude Code commands, plugins and hooks:**

Coi copies essential Claude config files (credentials, settings) automatically (a plain `coi shell` that reuses a container copies them only while the container has none of Claude's config files yet), but custom subdirectories like `commands`, `plugins` and `hooks` are not included by default. Mount them individually as read-only for security:

```toml
[[mounts.default]]
host = "~/.claude/commands"
container = "/home/code/.claude/commands"
readonly = true

[[mounts.default]]
host = "~/.claude/plugins"
container = "/home/code/.claude/plugins"
readonly = true

[[mounts.default]]
host = "~/.claude/hooks"
container = "/home/code/.claude/hooks"
readonly = true
```

**Important:** Always use `readonly = true` for these mounts to prevent the AI tool from modifying your host configuration. See issue [#260](https://github.com/coipond/coi/issues/260) for background on this pattern.

The host `~/.claude/settings.json` is copied, so its `hooks` entries reach the container, but a script that lives only on the host does not: a hook that points into `~/.claude/hooks/` fails to start in the container (see [Supported Tools - Claude Code](Supported-Tools#claude-code-default)). Mount the directory as above to share the host's scripts. The path the hook names must resolve in the container. Shell form expands `~`, so `~/.claude/hooks/check.sh` resolves after the mount; a host-home path such as `/home/alice/.claude/hooks/check.sh` does not. Exec form (with `args`) runs with no shell and expands no `~`, so name the container path `/home/code/.claude/hooks/check.sh`. Every program the script calls must be installed in the container too. When the host directory does not exist, Coi warns and skips a read-only mount.

Keep hooks in the repo instead: put the entries in the workspace `.claude/settings.json` and the scripts in the repo, and point the hook commands at them with `${CLAUDE_PROJECT_DIR}`. By default the workspace `.claude/settings.json` and `.claude/hooks` are both [protected paths](Security-Best-Practices#default-protected-paths): read-only in the container, and with `host_immutable` (the default) they can also be immutable on the host while a session runs, so change them on the host [after the session stops](Security-Best-Practices#host-side-immutable-protection). A `.claude/hooks` that is absent at session start is not created and not protected, so the container can create it. To let the agent write a present `.claude/hooks`, remove it from the effective list with `writable_paths` in trusted-scope config.

> **Note:** To give a tool skills, use [`[tool] skills`](#installing-skills-skills), not a mount. Do not combine the two: a mount at the tool's skills directory (`~/.claude/skills` for claude), at one of its parents below home (`~/.claude`), or at a path inside it skips the `[tool] skills` install with a warning.

**Common use cases:**

| What to mount | Host path | Container path |
|---------------|-----------|----------------|
| opencode custom agents | `~/.config/opencode/agents` | `/home/code/.config/opencode/agents` |
| opencode global AGENTS.md | `~/.config/opencode/AGENTS.md` | `/home/code/.config/opencode/AGENTS.md` |
| Shared coding standards | `~/my-standards` | `/home/code/standards` |

Do not mount the entire `~/.config/opencode` or `~/.claude` directory - Coi manages those automatically and mounting over them will cause config files to be wiped on both host and container.

> **Note:** With `[container] persistent = true`, Coi attaches mount entries only when it creates the container. A mount added to the config later is not attached when the container is reused, and Coi shows no warning for it. To attach it, recreate the container: delete it with [`coi shutdown <container>`](Container-Operations#shut-down-containers) (for a delete-protected container, `coi container unprotect <container>` first — `coi list` shows the name; a protection key set through an Incus profile must be removed from that profile), then run `coi shell`. The new container does not keep the packages and services of the old one; workspace files and the AI tool session are kept (see [What Gets Preserved](Container-Lifecycle-and-Sessions#what-gets-preserved)). A mount from an untrusted project `./.coi/config.toml` that points outside the workspace is the exception: Coi attaches it only after `coi trust` (or with `COI_TRUST_ALL=1`), in a new container too, and a reused container prints a warning with the number of such untrusted mounts.

When `coi shell` or `coi run` creates a container with mounts, coi records the directory each mount's `host` path resolves to (symlinks followed) in the container's Incus config key `user.coi.mount_sources`. Before `coi shell`, `coi run` or `coi container start` starts that container again, and before `coi shell` attaches to it while it runs, coi resolves each recorded mount's source again. When one now resolves to a different directory, for example because a symlink in the path points elsewhere, coi refuses to start or attach:

```text
container <container>: mount source now resolves to a different directory than when it was added: device <device> (<source> resolves to <new path>, was <recorded path>); point the path back, or re-create the container (coi kill <container>, then launch again)
```

With `coi shell --container` and with `coi container start`, the error ends with `remove the device (incus config device remove <container> <device>)` instead of re-creating the container. For a running container, the remedy at the end of the error starts with `stop it (coi container stop <container>), then`. A container without the Incus config key `user.coi.mount_sources` is not checked.

### Per-Mount UID/GID Shifting

By default Coi decides UID/GID shifting once per session and applies the same decision to the workspace and every configured mount, so files usually appear owned by the container's `code` user. On some setups a mount can instead show up owned by `nobody:nogroup` (UID 65534) — readable and executable, but not writable by `code`. This happens when the mount is attached without idmap shifting, e.g. a writable directory a downstream tool expects to write into:

```text
$ stat /coipond
Access: (0775/drwxrwxr-x)  Uid: (65534/nobody)   Gid: (65534/nogroup)
$ date +%s > /coipond/stops.log
/bin/sh: cannot create /coipond/stops.log: Permission denied
```

The `shift` field overrides the shifting decision for a single mount, mapping directly to `incus config device add … shift=<value>`:

```toml
[[mounts.default]]
host = "/home/user/some/host/path"
container = "/some/container/path"
shift = true      # force an idmapped mount → host files show up owned by `code`
```

- **`shift = true`** — force an idmapped mount so host files appear owned by the container `code` user instead of `nobody:nogroup`.
- **`shift = false`** — opt this mount out of shifting.
- **unset** (default) — inherit the session-wide decision the workspace uses. Leave it unset unless you have a specific reason; the default is correct for the vast majority of mounts.

**Interaction with `raw.idmap` / `disable_shift`:** `shift` and `raw.idmap` are mutually exclusive (Incus rejects the combination). When Coi maps UIDs via `raw.idmap` instead of shifting — a host/container UID mismatch, or, with matching UIDs, `disable_shift = true` or a source filesystem that cannot do idmapped mounts (FUSE-family, 9p) on a guest that does not map UIDs itself, or the automatic fallback after a start that failed on idmapped mounts — the whole container is already remapped, so a per-mount `shift = true` is unnecessary and is ignored, with a warning. In those environments the mount is already writable by `code` without any override. On a detected Colima/Lima guest with matching UIDs the VM maps UIDs itself and no `raw.idmap` is set, so a per-mount `shift = true` is not ignored there — until a start that fails on idmapped mounts triggers the automatic `raw.idmap` fallback, which drops it too.

## Replacing the Tool's Executable (`binary`)

`[tool] binary` makes `coi shell` launch a different executable in place of the tool's default (`claude`, `codex`, `opencode`, `opencode2`, `pi`, `omp`, `goose`); `coi run --prompt` launches the replacement only for the tools it supports ([Fire-and-Forget Prompt Runs](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt)). For a [declared tool](Adding-New-Tools#declaring-a-tool) it replaces the definition's `binary` in `coi shell` and in `coi run --prompt`; `coi run --prompt` runs a declared tool only when its `[prompt]` declares the prompt and sets `headless_args`. The executable receives the tool's usual arguments, so a wrapper script can do its own setup and then hand off:

```toml
[tool]
binary = "/workspace/scripts/claude-wrapper.sh"
```

```sh
#!/bin/sh
# claude-wrapper.sh — runs in place of `claude`, with claude's arguments
exec claude "$@"
```

The value must be a plain command name or path (letters, digits and `._:/@+-`; no spaces, quotes or shell syntax) — it is placed directly on the launch command line. An invalid value stops the launch with an error rather than being ignored. The executable must exist inside the container: in the workspace (at `/workspace` by default), a [mounted directory](#mounting-additional-files), or the image.

## Running Commands Before the Agent (`pre_launch`)

`[tool] pre_launch` runs commands inside the container, in order, every time `coi shell` starts the tool — for example to install the workspace's dependencies:

```toml
# ~/.coi/config.toml (or a profile under ~/.coi/profiles)
[tool]
pre_launch = ["npm install"]
```

- Each entry is a full shell command, so it can also run a script with arguments: `pre_launch = ["/workspace/scripts/before-agent.sh --quiet"]`.
- Commands run as the container user, in the workspace, with the session's environment. Their output shows in the session.
- Each command gets **5 minutes**; after that it is stopped (anything it left running in the background may keep running). A failing or timed-out command is reported and the next one runs; the tool **always starts**. Ctrl+C skips the current command and the remaining ones, and the tool starts right away.
- Commands get no terminal input, so they must not prompt.
- `claude update` here does not change the claude coi starts: without [`[tool] binary`](#replacing-the-tools-executable-binary), coi launches the version pinned in the image (see [Supported Tools → Keeping Tools Up to Date](Supported-Tools#keeping-tools-up-to-date)).
- It applies to `coi shell` (new sessions, re-launching into an existing tmux session, and `[shell.tmux] enabled = false`), not to headless `coi run`.
- **Trusted-scope only.** Commands that run automatically at every session start are honored from `~/.coi/config.toml`, `$COI_CONFIG` and profiles under `~/.coi/profiles` or `$(dirname $COI_CONFIG)/profiles` — never from a project's `.coi/config.toml` or a project profile, where they are ignored with a warning (a cloned repo can't switch them on).

`pre_launch` and `binary` combine: the `pre_launch` commands finish first, then `binary` (or the default tool) starts.

## Installing Skills (`skills`)

`[tool] skills` lists skill folders on the host, each holding a `SKILL.md`. Every time `coi shell` or `coi run` in prompt mode (`--prompt`, `--prompt-file`, `--prompt-name`) starts, coi copies each folder into the selected tool's skills directory in the container ([Supported Tools → Skills](Supported-Tools#skills) lists the directory of each tool):

```toml
# ~/.coi/config.toml (or a profile under ~/.coi/profiles)
[tool]
skills = ["~/skills/release"]
```

- Paths are absolute or start with `~`. A folder keeps its name, so `~/skills/release` lands in `~/.claude/skills/release` for claude.
- The copied files are read-only. A copy from an earlier launch is replaced. Edits inside the container do not change the skill folders on the host.
- The list follows the selected tool, so a profile that switches tool needs no per-tool skills mount.
- Skipped with a warning: a path that is not absolute or not a directory, `/`, and a second folder with the same name. A tool without a skills directory skips the whole list with a warning.
- **Do not combine it with a skills mount.** A mount at the tool's skills directory (`~/.claude/skills` for claude), at one of its parents below home (`~/.claude`), or at a path inside it skips the whole install with this warning, so the install never writes through a mount:
  `Warning: [tool] skills skipped: a mount overlaps <dir>`
- A failed install only warns; the session starts.
- A `skills` list in a profile replaces the list from `~/.coi/config.toml`; it does not add to it.
- **Trusted-scope only.** Honored from `~/.coi/config.toml`, `$COI_CONFIG` and profiles under `~/.coi/profiles` or `$(dirname $COI_CONFIG)/profiles`; ignored with a warning in a project's `.coi/config.toml` or a project profile, because it copies host folders into the container.

## Protected Branches

By default the agent can't commit on, or push to, `main` or `master` — it works on a feature branch and opens a pull request instead. coi enforces this with root-owned git hooks in the container (the agent can't edit them):

```toml
[git]
protected_branches = ["main", "master", "release"]   # replace the list
# protected_branches = []                            # disable the guard
```

- Refused on a protected branch: commits and merge commits, and moving the branch to a commit the remote doesn't already have — cherry-pick, revert, `git am`, fast-forward merge, rebase, `reset`, `update-ref`, `branch -f`, or deleting and recreating it. Pushes whose destination is a protected branch are refused too.
- Still allowed: `git pull` and `git reset --hard origin/main` (commits the remote already has), deleting the branch, the first commit of a brand-new repository, and pushes **into** a local bare repository.
- `git fetch origin main:main` is refused (git moves `main` before `origin/main`, so the guard can't tell it from a local commit); use `git fetch origin && git branch -f main origin/main`, which the refusal message suggests.
- Only your own config (`~/.coi/config.toml`, `$COI_CONFIG`, profiles under `~/.coi/profiles` or `$(dirname $COI_CONFIG)/profiles`) can change or disable the list; a project's `.coi/config.toml` or project profile can't, and the default stays on.
- The hooks guard against accidental commits, not a determined workaround: `git commit --no-verify`, a repository-local `core.hooksPath` (e.g. husky), `git branch -M`/`-C`, `git symbolic-ref`, or writing a commit under `refs/remotes/` first get around the local checks. Server-side branch protection is the real backstop.

## Profiles

Profiles are self-contained directories that bundle image, tool, limits, mounts, build scripts, context files, and environment into named templates. Use `coi shell --profile NAME` to activate one.

See the [Profiles](Profiles) wiki page for complete documentation including config reference, inheritance, context files, build scripts, and the `create`/`edit`/`delete` commands.

## See Also

- [Profiles](Profiles) - Reusable config bundles that extend per-project settings
- [Network Isolation](Network-Isolation) - Configuring restricted, allowlist, none, open and learn network modes
- [Supported Tools](Supported-Tools) - Tool-specific configuration options
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How containers and sessions use your config
- [Security Best Practices](Security-Best-Practices) - Recommended security settings
