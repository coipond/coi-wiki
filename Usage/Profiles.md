# Profiles

Profiles are reusable, self-contained container configurations. Each profile bundles image, tool settings, limits, mounts, build scripts, environment variables, network config, and optional context files into a named directory.

## Directory Structure

Each profile is a directory under `profiles/` containing a `config.toml` and optional supporting files:

```text
.coi/
├── config.toml              # project config
└── profiles/
    ├── rust-dev/
    │   ├── config.toml      # profile config
    │   ├── build.sh         # profile-specific build script
    │   └── CONTEXT.md       # AI agent context (ignored in a project profile)
    └── python-ml/
        ├── config.toml
        └── setup.sh
```

Profile directories are scanned in these locations:

| Location | Scope |
|----------|-------|
| `~/.coi/profiles/NAME/config.toml` | user (trusted) |
| `./.coi/profiles/NAME/config.toml` | project (untrusted) |
| `$(dirname $COI_CONFIG)/profiles/NAME/config.toml` | when `COI_CONFIG` is set (trusted) |

A `.coi` in the current directory owned by neither the current user nor root is not scanned, so its `profiles/` are not read — unless `$COI_CONFIG` names a file directly inside it, which makes coi scan them as trusted (see [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration)).

When `$HOME` is unset or empty, the user location is coi's per-user runtime directory (`$XDG_RUNTIME_DIR/coi`, else `/tmp/coi-<uid>`), and profiles there are untrusted, like project profiles — unless `$COI_CONFIG` points at a file in that directory (see [Configuration - Without `$HOME`](Configuration#without-home)).

`coi profile`, `coi health`, `coi build` and `coi clean` read every profile. Every other command reads only the profile it applies and the profiles it inherits from; `coi validate profile <path>` reads no profiles, only the file it is given. The applied profile is the one given with `--profile`, an alias-saved or `--resume`-remembered profile, or the [`[defaults] profile`](#selecting-the-profile-a-bare-coi-uses-defaults-profile), which `coi shell`, `coi run`, `coi attach`, `coi monitor`, `coi snapshot`, `coi freeze` (without a container name) and `coi container launch/start` apply. `coi build` uses it too, but only when the image it resolves to is unset or `coi-default`; a `[defaults] profile` with its own image does not change what a bare `coi build` produces. `coi clean` takes only the `[clean]` section of the `[defaults] profile` (see [Clean Up](Container-Operations#clean-up)). One exception: `coi shell --resume` (or `--continue`) without `--profile` or an alias-saved profile also reads the `[defaults] profile`, even when it applies the `--resume`-remembered profile. A command that applies no profile, such as `coi container list` or `coi version`, reads none.

A profile with invalid TOML or a setting the [JSON Schema](#json-schema) rejects fails `coi profile`, `coi build` and `coi clean`. Any other command that applies profiles fails on it only when it applies that profile or one that inherits from it, or in the `coi shell --resume` case above. In both cases the error contains `invalid configuration:` and the exit code is `5` (see [Container Operations - Exit Codes](Container-Operations#exit-codes)). `coi health` reads every profile too: while any profile is invalid, `coi health` without `--profile` runs on the default config, and `coi health --profile <name>` exits `1` with `profile '<name>' not found`, whichever profile `<name>` is. `coi validate profile <path>` reads the file it is given without applying it: an invalid one exits `1`, with `Profile validation failed:` in the default text output.

A profile directory removed while it is read (for example by an orchestrator that creates and deletes a profile per session) is skipped as if it were not there.

Profiles from all discovered locations are merged into a single namespace. If the same profile name is defined in more than one location, Coi refuses to start and asks you to rename one so it is always unambiguous which profile is being applied. Operational CLI flags (`--slot`, `--workspace`, `--resume`) are per-invocation choices, not configuration, and never conflict with profile settings.

## Profile Config Reference

A profile `config.toml` uses the same sections as the main config. All fields are optional - only set what you want to override.

```toml
# .coi/profiles/rust-dev/config.toml

context = "CONTEXT.md"                    # ignored in a project profile (see below)
forward_env = ["CARGO_REGISTRY_TOKEN"]    # ignored in a project profile (see below)

[container]
image = "coi-rust"
persistent = true

[container.build]
base = "coi-default"
script = "build.sh"           # resolved relative to this config.toml

[environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[[mounts]]
host = "~/.cargo"
container = "/home/code/.cargo"

[network]
mode = "restricted"
# allowed_domains = ["crates.io", "github.com"]   # from a project profile, needs 'coi trust --profile <name>' first

[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

coi ignores `forward_env` in a project profile (`./.coi/profiles/`) and prints a `WARNING` on stderr: it would let a cloned repo pick host environment variables, often tokens, for the container. To forward them, put the profile in a trusted location: `~/.coi/profiles/` or `$(dirname $COI_CONFIG)/profiles/`. The same applies to `[ssh] forward_agent = true`, which would expose your host SSH agent to the container; `forward_agent = false` is honored. coi also ignores `context` in a project profile, with a `WARNING`, as it reads a host file into the container (see [Context Files](#context-files)).

### Available Fields

| Field | Type | Description |
|-------|------|-------------|
| `context` | string | Path to context file (see [Context Files](#context-files)). **Trusted-scope only** — ignored (with a warning) in a project profile |
| `forward_env` | string[] | Host env vars to forward into the container. **Trusted-scope only** — ignored in a project profile |
| `[env_commands]` | map | Env vars minted from host commands at session start (`VAR = "~/bin/mint.sh"`). **Trusted-scope only** — stripped from an untrusted project profile |
| `env_command_timeout` | string | Profile-root duration bounding each `[env_commands]` invocation (e.g. `"5s"`; default `30s`). **Trusted-scope only**. Echoed by `coi profile info` |
| `[container]` | section | Container settings (`image`, `persistent`, `storage_pool`, `alias`, `session_name` — see [Named Sessions](Container-Lifecycle-and-Sessions#named-sessions-session_name), `shutdown_timeout`, `ready_timeout`, `docker` (default `true`), `stale_base_check` (`"warn"` default, `"error"`, `"off"`), `keep_on_failed_save` (default `false`), `delete_protection` (default `false`, echoed by `coi profile info` when set; see [Container Operations - Start/Stop/Delete](Container-Operations#startstopdelete))). `session_name` and `docker = true` are **trusted-scope only** — stripped from a project profile; `delete_protection = true` is honored from a project config and prints a note |
| `[container.build]` | section | Custom image build (`base`, `script`, `commands`, `compression` — `""` = Incus default, `agents` — default set claude/opencode2/pi, `cloud_init` — default `false`). When `coi build` builds `coi-default`, this section merges field by field over the top-level one: a profile that sets only some of `agents`, `base`, `compression` and `cloud_init` inherits the rest. A custom image is built from the profile's own section, including what it gets through `inherits`: it must set a `script` or `commands` (a `base` alone does not count), and the top-level section does not merge into it directly. A profile with `inherits = "default"` gets the build of its parent `default`. While `default` is the built-in one, that is the build of `~/.coi/config.toml`, the `$COI_CONFIG` file and the current directory's `.coi/config.toml`; the config of a workspace given by `-w` or an alias is not included when that workspace is another directory, unless `$COI_CONFIG` points at that file (see [List Profiles](#list-profiles)). Once a trusted `~/.coi/profiles/default` exists, that profile is the parent and the child gets its section. A profile applied only through `[defaults] profile` builds a custom image from its own section only when it sets an image; otherwise the config's own `[container.build]` is the source (see [Image Management - Build Configuration in Project Config](Image-Management#build-configuration-in-project-config)) |
| `[environment]` | map | Static environment variables |
| `[tool]` | section | AI tool config (`name`, `binary`, `permission_mode`, `context_file`, `auto_context`, `pre_launch`, `skills` (see [Installing Skills](Configuration#installing-skills-skills)), `memory` (`"keep"` default, `"fresh"`)). `context_file`, `context_json_file`, `pre_launch` and `skills` are **trusted-scope only** — stripped (with a warning) from a project profile, since they read host files into the container or run commands at every session start |
| `[tool.claude]` | section | Claude-specific settings (`model`, `effort_level`); `model` is delivered to Claude Code as `ANTHROPIC_MODEL` |
| `[[mounts]]` / `[[mounts.default]]` | array | Additional mount points (`host`, `container`, `readonly`). Both the flat `[[mounts]]` form and the nested `[[mounts.default]]` form are accepted here and in the main config, so a mount block reads identically in either scope — you can copy it between a profile and your top-level config verbatim |
| `[[credentials]]` | array | Credential files to copy into the container: `bundle = "<catalog name>"`, or ad-hoc `host`/`container`/`mode`. See [Configuration](Configuration) for the trust model |
| `[network]` | section | Network isolation (`mode`, `allowed_domains`, …). From a project profile, isolation-weakening values (`mode = "open"`, `mode = "learn"` (see [Learn Mode](Network-Isolation#learn-mode)), `block_private_networks = false`, `block_metadata_endpoint = false`, `allow_local_network_access = true`, `allow_host_access = true`), `hosts`, `dns_servers`, `allowed_ports`, `refresh_interval_minutes` and `use_sudo` are ignored, and `allowed_domains` is applied only after `coi trust --profile <name>` approves it (see [Project Network Settings](Network-Isolation#project-network-settings)) |
| `[limits.cpu]` | section | CPU limits (`count`, `allowance`, `priority`) |
| `[limits.memory]` | section | Memory limits (`limit`, `enforce`, `swap`) |
| `[limits.disk]` | section | Disk limits: IO rates (`read`, `write`, `max`), root disk `size`, `tmpfs_size`, `/tmp` cleanup `tmp_max_age` and `tmp_max_size` |
| `[limits.runtime]` | section | Runtime limits (`max_duration`, `max_processes`, `auto_stop`, `stop_graceful`, `restart_on_max_duration`, `stop_idle_wait`, `stop_idle_max_wait`). From a project profile, a value that weakens the section is ignored with a warning (see [Precedence](Resource-and-Time-Limits#precedence)). See [Runtime Limits](Resource-and-Time-Limits#runtime-limits) |
| `inherits` | string | Parent profile name for inheritance (see [Inheritance](#profile-inheritance)) |
| `[paths]` | section | Path overrides (`sessions_dir`, `storage_dir`, `logs_dir`, `preserve_workspace_path`) |
| `[incus]` | section | Incus settings (`project`, `group`, `code_uid`, `code_user`) |
| `[git]` | section | Git settings (`writable_hooks`, `protected_branches`, …). `writable_hooks`, `name`/`email`, `seed_host_identity`, `readonly`, `strip_attribution`, `strip_attribution_patterns` and `protected_branches` are **trusted-scope only** — ignored from a project profile |
| `[ssh]` | section | SSH settings (`forward_agent`). `forward_agent = true` is **trusted-scope only** — ignored from a project profile; `forward_agent = false` is honored |
| `[security]` | section | Security settings (`host_immutable`, `protected_paths`, `additional_protected_paths`, `writable_paths`, `secret_paths`, …). From a project profile only the add-only `additional_protected_paths` and `secret_paths` are honored; the rest are **trusted-scope only** |
| `[monitoring]` | section | Security monitoring settings. From a project profile, a value that weakens monitoring is ignored with a warning, `nft.lima_host` and `canary_paths` are always ignored, `poll_interval_sec` is ignored whenever it differs from the value in force (a stricter value too), and `canary_files` can be turned on, not off (see `[monitoring]` in [Configuration](Configuration#full-config-reference)) |
| `[timezone]` | section | Timezone settings (`mode`, `name`) |
| `[shell.tmux]` | section | tmux settings (`enabled`, default `true`; `right_click_menu`, default `false`) |
| `[[sockets]]` | array | Forward host Unix sockets into the container (`host`, `container`, `env`); gated behind `coi trust --profile <name>` from a project profile |
| `[ports]` | section | Publish container TCP ports on the host (`pool`, `[[ports.map]]`); gated behind `coi trust --profile <name>` from a project profile. See [Port Publishing](Port-Publishing) |
| `[clean]` | section | `coi clean` settings (`stopped_older_than`, see [Clean Up](Container-Operations#clean-up)). **Trusted-scope only** — ignored (with a warning) in a project profile |
| `[exec]` | section | `coi container exec` limits (`timeout`, `max_output`, see [Execute Commands](Container-Operations#execute-commands)). **Trusted-scope only** — ignored (with a warning) in a project profile. `coi container exec` applies only a profile given with `--profile`, not the `[defaults] profile` |
| `[prompts]` | map | Named prompts for `coi run --prompt-name` (inline string or `{ file = "..." }`, resolved relative to the profile dir). **Trusted-scope only** — stripped from a project profile |

## Profile Inheritance

Profiles can inherit from a parent using `inherits = "parent-name"`,
so you only override what differs:

```toml
# .coi/profiles/rust-dev-nightly/config.toml
inherits = "rust-dev"

[container]
image = "coi-rust-nightly"

[environment]
RUST_CHANNEL = "nightly"
```

**Merge strategy:**

- Environment maps deep-merge (child keys win; set to `""` to clear a parent key)
- Arrays (`mounts`, `forward_env`) fully replace if the child defines them
- Scalars override if set by the child, except the on-only flags `[paths] preserve_workspace_path`, `[incus] disable_shift` and `[security] disable_protection`: once a parent profile or a config file sets one to `true`, a `false` in a child profile, a selected profile or a later config file does not turn it off (see [Configuration](Configuration#configuration-hierarchy)). In a project profile, a `[monitoring]` or `[limits.runtime]` scalar that weakens the value it lands on is also ignored, with a warning (see `[monitoring]` in [Configuration](Configuration#full-config-reference) and [Precedence](Resource-and-Time-Limits#precedence))
- Struct sections (`limits`, `tool`, `build`, `network`) deep-merge field by field

Inheritance works across config levels (a project profile can inherit from a
user-level profile), supports chains up to 10 levels, and has cycle detection.
The built-in `default` profile can be used as a parent via `inherits = "default"`.

## Context Files

Profiles can include a context file - a markdown file with AI-agent-specific instructions that gets automatically added to the sandbox context when the profile is used in `coi shell` or a prompt-mode `coi run` (a plain `coi run` writes no sandbox context).

Only a profile in a trusted location (`~/.coi/profiles/` or `$(dirname $COI_CONFIG)/profiles/`) can set `context`. In a project profile (`./.coi/profiles/`) coi ignores it, loads no context file and prints a `WARNING` on stderr:

```text
WARNING: ignoring 'context' in project profile /home/user/myproject/.coi/profiles/python-ml/config.toml; it reads a host file into the container. Move it to a profile under ~/.coi/profiles to apply it.
```

```toml
# ~/.coi/profiles/python-ml/config.toml
context = "CONTEXT.md"
```

```markdown
<!-- ~/.coi/profiles/python-ml/CONTEXT.md -->
## Python ML Project Guidelines

- Use pytest for all testing
- Follow PEP 8 style conventions
- Use type hints for all function signatures
- Prefer numpy vectorized operations over loops
```

### How It Works

When `coi shell --profile python-ml` is used:

1. The context file path is resolved relative to the profile directory (absolute and `~` paths also work)
2. The file is validated - if it does not exist, the session fails with a clear error
3. The content is added to `~/SANDBOX_CONTEXT.md` under a `# User-Provided Profile Context` heading, before the last section, `# This Session` (see [Sandbox Context File](Sandbox-Context))
4. The content is also rendered into tool-native auto-context files (e.g., `~/.claude/CLAUDE.md` for Claude Code) as part of Coi's single marker-delimited managed block, which is replaced — not appended — each session

This means the AI agent automatically receives your profile-specific instructions on top of the standard sandbox environment info - no manual setup needed.

### Naming

The context file can be named anything (not just `CONTEXT.md`). The `context` field needs to point to a valid file:

```toml
context = "instructions.md"
context = "AI_GUIDELINES.md"
context = "../shared/common-context.md"    # relative paths work
context = "~/global-context.md"            # tilde expansion works
```

## Build Scripts

Profiles can specify a build script that runs on top of a base image to create a custom container image:

```toml
[container.build]
base = "coi-default"              # base image to build on
script = "build.sh"       # script path (relative to profile dir)
```

The script is resolved relative to the profile directory. Example build script:

```bash
#!/bin/bash
# .coi/profiles/rust-dev/build.sh
apt-get update && apt-get install -y rustup
rustup default stable
```

> **Note:** Coi pushes only the script file into the build container, as `/tmp/build.sh`, and runs it as root with no environment from coi. Other files in the profile directory are not copied, so a script that sources or reads them fails, and variables such as `COI_APT_MIRROR` do not reach it. Keep the script self-contained. See [Workflow 2: Profile with Build Script](Image-Management#workflow-2-profile-with-build-script).

You can also use inline commands instead of a script:

```toml
[container.build]
base = "coi-default"
commands = ["apt-get update", "apt-get install -y rustup"]
```

## Commands

### List Profiles

```bash
coi profile list
```

Shows all loaded profiles in a table:

```text
WARNING: ignoring 'context' in project profile /home/user/myproject/.coi/profiles/rust-dev/config.toml; it reads a host file into the container. Move it to a profile under ~/.coi/profiles to apply it.
WARNING: ignoring 'forward_env' in project config /home/user/myproject/.coi/profiles/rust-dev/config.toml; it hands host environment variables to the container. Move it to ~/.coi/config.toml (or a profile under ~/.coi/profiles) or set COI_CONFIG to apply it.
NAME       IMAGE        PERSISTENT  INHERITS  SOURCE
default    coi-default  -           -         (built-in)
hardened   (default)    false       -         (built-in)
limited    (default)    false       -         /home/user/.coi/profiles/limited/config.toml
python-ml  coi-default  -           default   /home/user/myproject/.coi/profiles/python-ml/config.toml
rust-dev   coi-rust     true        -         /home/user/myproject/.coi/profiles/rust-dev/config.toml
```

`IMAGE` shows `(default)` when the profile sets no image, and `INHERITS` shows the parent profile. `SOURCE` is the absolute path of the profile's `config.toml`.

A `default` profile is always present. The built-in one is a copy of your config made when coi loads it: built-in defaults plus `~/.coi/config.toml`, the current directory's `.coi/config.toml` and the `$COI_CONFIG` file. It can be used as a parent via `inherits = "default"`, but cannot be edited or deleted. When `coi shell` or `coi run` launches a workspace other than the current directory (`-w <dir>`, or `coi shell <alias>`), that workspace's `.coi/config.toml` is merged in after the copy is made (unless the `.coi` belongs to neither the current user nor root: coi skips it, see [Per-Repository Configuration](Configuration#per-repository-configuration)), so the copy does not contain that file's values (`[container.build]` included) and a profile with `inherits = "default"` does not get them from its parent. Exception: if `$COI_CONFIG` points at that same file, coi loaded it before making the copy, so its values are in the copy. Which values win in the session is in [Configuration Hierarchy](Configuration#configuration-hierarchy). A disk profile named `default` in a trusted location (`~/.coi/profiles/default/config.toml` or `$(dirname $COI_CONFIG)/profiles/default/config.toml`) replaces the built-in one everywhere coi uses the `default` profile, and can be edited. One exception: a custom image set in the config is built from the config's own `[container.build]`, not from this profile's — by `coi build --all` (which ignores `--profile`), by a bare `coi build`, and at launch when no profile is selected or the profile comes only from `[defaults] profile` and sets no image. When this profile is selected — with `--profile default`, a saved alias or a resumed session — coi builds the config's image from this profile's own `[container.build]`, as from any other selected profile (see [Image Management](Image-Management)). `coi profile delete` refuses it; to drop it, remove its directory by hand. A project profile cannot use the name `default` or `hardened`: with `./.coi/profiles/default/config.toml` (or `hardened`), every command that reads profiles fails with an error that names the file, exit code `5`, except `coi health`, which uses the default config instead and, with `--profile`, exits `1` with `profile '<name>' not found`. The check is part of the config load, so commands that apply no profile fail too, such as `coi version` and `coi list`; `coi kill`, `coi file push`/`pull` and `coi container exec`/`exists`/`running`/`stop`/`delete`/`list`/`info`/`mount` load the config without profiles and go on unless `--profile` names a profile, and `coi validate` and `coi schema` load no config. A directory of that name without `config.toml` is no profile. Create its directory and `config.toml` by hand: `coi profile create default` scaffolds `~/.coi/config.toml` (or `./.coi/config.toml` with `--project`) instead.

For scripts, `--format json` (default `text`; `--json` is an alias, see [JSON Output](Container-Operations#json-output---json)) prints the same profiles as a JSON array, sorted by name. Any other format exits with code 2. With the profiles above:

```bash
coi profile list --format json
```

```json
[
  {
    "name": "default",
    "image": "coi-default",
    "persistent": null,
    "source": "(built-in)"
  },
  {
    "name": "hardened",
    "image": "",
    "persistent": false,
    "source": "(built-in)"
  },
  {
    "name": "limited",
    "image": "",
    "persistent": false,
    "source": "/home/user/.coi/profiles/limited/config.toml"
  },
  {
    "name": "python-ml",
    "image": "coi-default",
    "persistent": null,
    "inherits": "default",
    "source": "/home/user/myproject/.coi/profiles/python-ml/config.toml"
  },
  {
    "name": "rust-dev",
    "image": "coi-rust",
    "persistent": true,
    "source": "/home/user/myproject/.coi/profiles/rust-dev/config.toml"
  }
]
```

`image` is an empty string when the profile sets no image, and `persistent` is `null` when it is not set. `inherits` and `storage_pool` are present only when the profile sets them; `storage_pool` is not shown in the text table. Warnings such as the `forward_env` one go to stderr, not into the JSON.

### Selecting the Profile a Bare `coi` Uses (`[defaults] profile`)

By default a plain `coi` (no `--profile`) applies no profile: it runs with your
resolved config (built-in defaults plus your config files). Set `[defaults] profile` in your
trusted config to point the no-flag `coi` at a profile of your choice instead:

```toml
# ~/.coi/config.toml
[defaults]
profile = "pickles"
```

Now `coi shell` / `coi run` launch the `pickles` profile, while `coi --profile default`
still gives you the `default` profile (the built-in copy of your config, current
directory's project config included, unless a disk `default` profile replaces it) — so
opinionated setup (git identity, extra tools, a custom image) lives in a profile and
vanilla stays reachable.

**Precedence (lowest to highest).** `[defaults] profile` is the lowest-precedence
profile source. Anything more explicit wins, and the default never stacks on top of it:

| Priority | Source |
|----------|--------|
| 1 (lowest) | `[defaults] profile` (this setting) |
| 2 | a `--resume`-remembered profile (the profile the resumed session ran) |
| 3 | an alias-saved profile |
| 4 (highest) | an explicit `--profile <name>` on the command line |

The alias-saved profile comes from `coi shell --profile <name>`: when the workspace has a
[container alias](Container-Lifecycle-and-Sessions#container-aliases), `coi shell` saves `<name>`
for that alias in `~/.coi/aliases.json`. A later `coi shell <alias>` without `--profile` uses it.
`coi run` keeps the saved profile.

`coi shell` saves into the alias only a profile that came from `--profile`, from the alias
itself or from a resume. A profile that came only from `[defaults] profile` is never saved:
the entry keeps its earlier saved profile (or none), so a later change of `[defaults] profile`
applies to every alias that has no saved profile. This also holds for `coi shell --resume` of
a session whose profile came only from the default: its session metadata records this
(`profile_from_default`). The resume of a saved session with no such record, without
`--profile` and for an alias with no saved profile, still saves the session's profile into
the alias, also one that came from `[defaults] profile`.

An alias entry that such a resume saved from `[defaults] profile` keeps that profile. To
replace it, run `coi shell <alias> --profile <name>` once, or remove its `"profile"` field from
`~/.coi/aliases.json`.

**Trusted scope only.** Honored only from trusted config (`~/.coi/config.toml` or
`$COI_CONFIG`). A project `./.coi/config.toml` naming a default profile is ignored
with a warning — a cloned or agent-planted repo cannot silently redirect your no-flag
default to a weaker profile.

**Unknown name is a hard error for `coi shell`, `coi run` and `coi build`.** If
`[defaults] profile` names a profile that does not exist, `coi shell` / `coi run`
fail when they apply it, and so does `coi build` when it resolves its default
source — a bare `coi build`, or `coi build --all` (which ignores `--profile`);
`coi build --profile <name>` without `--all` never reads the `[defaults] profile`.
The message points at `coi profile list`. The other commands that apply it
(`coi attach`, `coi monitor`, `coi snapshot`, `coi freeze` without a container name,
`coi container launch/start`, and `coi clean` for its `[clean]` section) only warn
and continue: they are the recovery tools. A command that applies no profile
(`coi list`, `coi kill`, `coi profile list`, …) is unaffected.

`coi build` uses the `[defaults] profile` only when the image it resolves to is
unset or `coi-default` (see [Image Management](Image-Management)). For a custom
image, the launch auto-build from the `Build it now?` prompt uses that profile's
own `[container.build]` only when the profile sets an image, directly or through
`inherits`; otherwise the config's own `[container.build]` builds it (see
[Image Management - Build Configuration in Project Config](Image-Management#build-configuration-in-project-config)).

### Built-in `hardened` Profile (Safe-Open for Untrusted Repos)

Coi also ships a built-in `hardened` profile — a hardened, one-flag preset for inspecting code you do not trust (a freshly-cloned repo). It bundles Coi's strongest controls (no in-shell command policing):

```bash
coi shell --profile hardened        # open an untrusted repo safely
coi run --profile hardened -- ...    # run a one-off command, hardened
coi profile info hardened           # summary of its settings (full list below)
```

| Setting | Value | Why |
|---|---|---|
| `network.mode` | `allowlist` (+ block private nets & metadata endpoint), with the hosts below | no exfil path / SSRF |
| `security.secret_paths` | `.env`, `*.pem`, `*.key`, `*.p12`, `id_rsa`, `id_ed25519`, `*.tfvars`, `*.tfstate`, `.npmrc`, `.netrc`, `.git-credentials`, `credentials.json`, `service_account.json`, `kubeconfig`, `database.yml`, `secrets/**` | mask repo-local secrets from the agent |
| `security.host_immutable` | `true` | lock host-side protection of protected paths |
| `container.persistent` | `false` | ephemeral — nothing from the session persists |
| `ssh.forward_agent` | `false` | never hand an untrusted repo your SSH agent |
| `monitoring` (+ nft) | enabled, auto-pause/kill, `canary_files` | catch in-container exfil / reverse shells, and plant decoy credential files so the container looks like it holds real credentials - reading one raises no threat yet ([Security Monitoring - Decoy Credential Files](Security-Monitoring#decoy-credential-files-canary_files)); a repo's own `.coi/config.toml` cannot switch monitoring off, and neither can a project profile inheriting `hardened` (see [Use a Profile](#use-a-profile)) |
| `security.reduce_kernel_surface` | `true` | no Docker/nesting, and the syscall families behind most recent kernel escape chains denied (io_uring, bpf, userfaultfd, keyring) — shrink the shared-kernel escape surface |
| `security.passwordless_sudo` | `false` | no sudo: the agent cannot become root or install system packages, and Docker stays off |
| `limits.runtime.max_duration` | `"4h"` | bound autonomous persistence — the [Trail of Bits escapes](https://blog.trailofbits.com/2026/08/26/vms-wont-contain-cyber-capable-agents/) took 12+ hours of uninterrupted autonomy; a repo's own `.coi/config.toml` cannot lengthen it, and neither can a project profile inheriting `hardened` |

`.npmrc` is also in the default `protected_paths`: under `--profile hardened` the `secret_paths` mask covers it, and it is not mounted as its own read-only device ([Security Best Practices - How It Works](Security-Best-Practices#how-it-works)).

**Network:** only these hosts are reachable, plus the API hosts of the session's tool (`[tool] name`, from your config, a profile, or the project's `.coi/config.toml`); all DNS egress is blocked:

- Package registries: `rubygems.org`, `index.rubygems.org`, `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`, `proxy.golang.org`, `sum.golang.org`
- GitHub: `github.com`, `codeload.github.com`, `objects.githubusercontent.com`, `raw.githubusercontent.com`
- Tool API hosts: `api.anthropic.com` and `platform.claude.com` for Claude Code; `api.openai.com`, `auth.openai.com` and `chatgpt.com` for Codex. opencode, opencode2, pi, omp and goose talk to a provider you choose, so none are added for them.

To reach other hosts (for example your model provider for opencode, pi, omp or goose), create a profile with `inherits = "hardened"` and `[network] allowed_domains`. A profile in a trusted location (`~/.coi/profiles/` or `$(dirname $COI_CONFIG)/profiles/`) replaces the default hosts with your own, so name the default hosts too; `coi profile info hardened` shows them. A project profile (`./.coi/profiles/`) keeps the default hosts: its `allowed_domains` is not applied until `coi trust --profile <name>` approves it (or `COI_TRUST_ALL=1` is set), and an approved list is added to them, so you need not name them again (see [Project Network Settings](Network-Isolation#project-network-settings)). In both cases the tool API hosts are still added. A cloned repo's `.coi/config.toml` cannot add hosts to this network with its `[network]` settings, but its `[tool] name` can select which tool's API hosts are added (see [Use a Profile](#use-a-profile)).

It overrides only the keys it sets (a global `mode = "open"` still becomes `allowlist` under `--profile hardened`); every other key keeps the value from your config files (see Limitations below). It ships built-in (no setup), and can be overridden by a same-named disk profile in a trusted location (`~/.coi/profiles/hardened/` or `$(dirname $COI_CONFIG)/profiles/hardened/`); a project profile cannot use the name (see [List Profiles](#list-profiles)).

Without sudo, packages come from the image ([`[container.build]`](Image-Management#workflow-2-profile-with-build-script) `script` or `commands`), and `close`/`poweroff` inside the container do not end the session: run `coi shutdown` on the host ([Stopping Containers](Container-Lifecycle-and-Sessions#from-inside-the-container)). A persistent container without sudo (for example after `coi persist`) is deleted by `coi shutdown` (a delete-protected one is kept until `coi container unprotect`; a protection key set through an Incus profile must be removed from that profile); see the note under [Long-Running Project](Container-Lifecycle-and-Sessions#long-running-project-persistent-mode).

**Limitations:** the preset hardens network egress, secrets, immutability, ephemerality, SSH-agent forwarding, sudo, monitoring, the kernel attack surface, and session duration. `secret_paths` is a sensible default set, not exhaustive — add repo-specific paths via your own config if needed. It does not change `[tool] permission_mode`, so with the default `bypass` the AI tool still runs commands without asking. To approve commands yourself, set `permission_mode = "interactive"`: this works for Claude Code, opencode, opencode2, Codex CLI and [goose](Supported-Tools#goose); pi and omp ignore it, and a declared tool does not receive it in `coi shell` ([Permission Prompts Are Bypassed](Limits-and-Non-Goals#permission-prompts-are-bypassed)).

The preset replaces `[network] allowed_domains` with its own list. Some lists keep your entries, for example `forward_env`, `[security] secret_paths`, `[security] writable_paths`, `[security] additional_protected_paths`, `[[mounts]]`, `[[sockets]]` and `[[credentials]]`: the preset adds its entries to your list and cannot remove yours. Global settings that weaken a session and still apply under `--profile hardened` include:

- `forward_env`: the variables are still forwarded.
- `[security] disable_protection = true`: protections stay off.
- `[security] protected_paths`: your list replaces the defaults, so a path it leaves out (for example `.git/hooks`) stays unprotected.
- `[security] writable_paths`: the listed paths stay unprotected.
- `[git] writable_hooks = true`: `.git/hooks` stays writable.
- `[network] allow_host_access = true`: the container reaches every service on the coi host except DNS (port 53).
- `[[network.hosts]]` entries: the ports they open stay open.
- `[[mounts]]` and `[[sockets]]`: they are still added to the container.

In allowlist mode these global settings make network setup fail:

- `[network] dns_servers`: `network.dns_servers is not compatible with allowlist mode`.
- A `[[network.hosts]]` entry that allowlist mode refuses ([Mode-Aware Reachability](Static-Host-Entries#mode-aware-reachability)). For example: a host address whose port scope (its `ports`, else the global `allowed_ports`) includes 53 or 853. With `allow_local_network_access` off (the default), also a private address whose port scope is empty or includes 53 or 853.

### Show Profile Details

```bash
coi profile info rust-dev
```

Displays a summary of a named profile's configuration:

```text
WARNING: ignoring 'context' in project profile /home/user/myproject/.coi/profiles/rust-dev/config.toml; it reads a host file into the container. Move it to a profile under ~/.coi/profiles to apply it.
WARNING: ignoring 'forward_env' in project config /home/user/myproject/.coi/profiles/rust-dev/config.toml; it hands host environment variables to the container. Move it to ~/.coi/config.toml (or a profile under ~/.coi/profiles) or set COI_CONFIG to apply it.
Profile: rust-dev
Source:  /home/user/myproject/.coi/profiles/rust-dev/config.toml

[container]
image = "coi-rust"
persistent = true
[container.build]
script = "/home/user/myproject/.coi/profiles/rust-dev/build.sh"

[environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[container.build]
base = "coi-default"
script = "/home/user/myproject/.coi/profiles/rust-dev/build.sh"

[[mounts]]
host = "~/.cargo"
container = "/home/code/.cargo"

[network]
mode = "restricted"

[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

The `WARNING` lines go to stderr: coi ignores `context` and `forward_env` in a project profile, so `rust-dev` above has neither.

The summary is not complete. It leaves out, among others, `[env_commands]`, `[prompts]`, `[[sockets]]`, `[ports]`, `[[credentials]]`, `[shell]`, `[monitoring.nft]`, every `[network]` key except `mode` and `allowed_domains` (so not `block_private_networks`, `block_metadata_endpoint`, `allow_local_network_access` or `allow_host_access`), and some keys of other sections (for example the `readonly` of a `[[mounts]]` entry). For the full settings, read the profile's `config.toml` (the `Source` line). The built-in `hardened` profile has no file: its settings are in the table under [Built-in `hardened` Profile](#built-in-hardened-profile-safe-open-for-untrusted-repos).

### Use a Profile

```bash
coi shell --profile rust-dev
```

Profile settings are merged into the running config. An explicitly selected profile's `[container]`, `[network]`, `[monitoring]` and `[limits.runtime]` settings win over the workspace's project config (so an untrusted repo's `.coi/config.toml` cannot silently override the profile you asked for, switch its monitoring off or lengthen its runtime limit). This also holds when you name the workspace with `-w` and start coi from another directory. A project profile (under the current directory's `.coi/profiles/`) can only tighten `[monitoring]` and `[limits.runtime]` and cannot weaken `[network] mode` with the values it sets itself (values it inherits from `hardened` or a profile of your own win like any profile). Exception: the built-in `default` profile is a copy of your own config, so with `--profile default` the workspace's `[network]`, `[monitoring]` and `[limits.runtime]` apply (a profile of your own that inherits from the built-in `default` keeps its own `[network]` and `[monitoring]` values). `[container]` follows the profile in every case.

### Create a Profile

```bash
coi profile create rust-dev --inherits default
coi profile create limited --project
```

Flags (profiles are authored by editing their `config.toml`; there are no `--image`/`--persistent` flags):

- `--inherits <parent>` - set a parent profile to inherit from
- `--user` - force creation in `~/.coi/profiles/`
- `--project` - force creation in `./.coi/profiles/`

Without `--user`/`--project`, the location auto-detects: project `.coi/` if it exists, otherwise `~/.coi/`. Without `$HOME`, `--user` fails with `cannot determine home directory: <reason>`, and so does the auto-detected user location when the workspace has no `.coi/`; `coi profile create` never writes to the per-user runtime directory (see [Configuration - Without `$HOME`](Configuration#without-home)). `coi profile create default` writes the user config instead of a profile (see [List Profiles](#list-profiles)) and, unless `--project` is set, fails without `$HOME` with `failed to determine home directory: <reason>`. Settings like `[container] image` / `persistent` are edited into the created `config.toml` afterwards (`coi profile edit <name>`).

### Edit a Profile

```bash
coi profile edit rust-dev
EDITOR=nano coi profile edit rust-dev
```

Opens the profile's `config.toml` in `$VISUAL`, `$EDITOR`, or `vi`. After the editor exits, the file is re-parsed and validated - warnings are printed on invalid TOML but the file is not deleted.

### Delete a Profile

```bash
coi profile delete rust-dev           # Interactive confirmation
coi profile delete old-profile --force  # Skip confirmation
```

`coi profile delete` removes the whole profile directory with every file in it, not only `config.toml`. This works for user and project profiles alike, except a profile named `default` or `hardened`. If your repository tracks a project profile (`./.coi/profiles/NAME/`), its files show as deleted in `git status`.

Without `--force` (`-f`), coi prints the profile's path and asks `Continue? [y/N]:`. Any answer other than `y` or `yes` aborts.

The built-in profiles `default` and `hardened` cannot be edited or deleted. A disk profile with one of these names in a trusted location replaces the built-in one; `coi profile delete` refuses it too, and its error names the profile's directory to remove by hand.

## Examples

### Minimal Profile

```toml
# .coi/profiles/quick/config.toml
[container]
persistent = false

[limits.runtime]
max_duration = "30m"
```

### Full-Stack Development

```toml
# ~/.coi/profiles/fullstack/config.toml
forward_env = ["GITHUB_TOKEN", "DATABASE_URL"]

[container]
image = "coi-default"
persistent = true

[environment]
NODE_ENV = "development"

[tool]
name = "claude"
permission_mode = "bypass"

[[mounts]]
host = "~/.npm"
container = "/home/code/.npm"

[limits.cpu]
count = "4"

[limits.memory]
limit = "8GiB"
```

### Restricted Research

```toml
# ~/.coi/profiles/research/config.toml
context = "CONTEXT.md"

[tool]
name = "claude"
permission_mode = "interactive"

[network]
mode = "allowlist"
allowed_domains = ["github.com", "stackoverflow.com", "docs.python.org"]

[limits.runtime]
max_duration = "1h"

[limits.memory]
limit = "2GiB"
```

## Validation

- Profile directories without a `config.toml` are silently skipped
- Invalid TOML or a setting the JSON Schema rejects in a profile `config.toml` fails a command that reads that profile, except `coi health` without `--profile` (see [Directory Structure](#directory-structure))
- Missing context files are validated when the profile is applied (not at config load) - so a command that reads every profile does not require every referenced file to exist
- Missing build scripts are validated when the profile is applied
- `coi profile info` displays all resolved paths (build scripts, context files) so you can verify they are correct

## JSON Schema

Coi ships a JSON Schema 2020-12 document that describes every field accepted by a profile `config.toml`. External tools — a web UI, an editor plugin, a CI validator — can consume it to validate profile data without duplicating Coi's validation logic.

```bash
# Print the schema
coi schema profile

# Save it for use in another tool
coi schema profile > profile.schema.json
```

The self-contained schema (all `$defs` bundled inline) is produced by `coi schema profile`; the source files live under [`schema/`](https://github.com/coipond/coi/tree/master/schema) but are incomplete without the bundling step. It covers all field types, enum values (`network.mode`, `tool.permission_mode`, `tool.memory`, `tool.claude.effort_level`, `tool.codex.reasoning_effort`, `container.stale_base_check`, `limits.memory.enforce`, `monitoring.reverse_shell_one_liners`, `timezone.mode`), required fields on mount and socket entries, and rejects unknown keys.

Any JSON Schema 2020-12 validator can use it — for example the Ruby [`json_schemer`](https://github.com/davishmcclurg/json_schemer) gem or the Python [`jsonschema`](https://python-jsonschema.readthedocs.io/) package.

### Agent Skill: `coi-profile`

To have your coding agent write a profile for you, give it the [coi-profile skill](https://github.com/coipond/coi/blob/master/skills/coi-profile/SKILL.md). It teaches the agent to read the format from `coi schema profile`, scaffold with `coi profile create`, and check its work with `coi validate profile` and `coi profile info`.

To install it in every session, put the folder on the host and list it in [`[tool] skills`](Configuration#installing-skills-skills) in `~/.coi/config.toml` or a profile under `~/.coi/profiles`:

```toml
[tool]
skills = ["~/skills/coi-profile"]
```

## Best Practices

1. **One profile per distinct workload type, not per project** - Profiles work best as reusable templates: `rust-dev`, `python-ml`, `restricted-research`. Avoid creating a profile for every individual project; use per-project `.coi/config.toml` for project-specific overrides instead.

2. **Use inheritance to avoid duplication** - If you have a `rust-dev` profile and a `rust-dev-nightly` variant, use `inherits = "rust-dev"` and override only what differs. This keeps profiles maintainable when you need to change a shared setting.

3. **Check profiles into the project repo** - Project-level profiles (`.coi/profiles/NAME/`) should be committed to the repo. This makes the development environment reproducible for all contributors without per-machine setup, apart from a custom image: a profile that sets one needs its own `[container.build]` `script` or `commands`, and each contributor builds that image on their own machine (see [Image Management - Team Images](Image-Management#team-images)).

4. **Name context files clearly** - `CONTEXT.md` is conventional but `AI_GUIDELINES.md` or `AGENT_CONTEXT.md` are more self-explanatory for contributors who do not know Coi. The filename does not affect behavior.

5. **Validate profile paths with `coi profile info`** - After creating or editing a profile, run `coi profile info <name>` to verify that build script and context file paths resolve correctly before using the profile in a session.

6. **Pin image versions in team profiles** - If multiple contributors share a profile, use a specific versioned image (`myproject-v1.2`) rather than a mutable name. This prevents "works on my machine" issues when the image is rebuilt.

## See Also

- [Configuration](Configuration) - Base configuration reference
- [Network Isolation](Network-Isolation) - Per-profile network mode settings
- [Image Management](Image-Management) - Per-profile image configuration
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How profiles affect session behavior
