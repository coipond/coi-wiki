# Supported AI Coding Tools

Coi supports multiple AI coding assistants through a pluggable tool abstraction.

## Built-in Tools

### Claude Code (Default)

Anthropic's official CLI tool for AI-assisted coding.

```bash
# Use Claude Code (default)
coi shell
```

```toml
# Explicit tool selection (config or profile)
[tool]
name = "claude"
```

**Configuration:**

- Config directory: `~/.claude/`
- Host files seeded into the container: `.credentials.json`, `config.yml`, `settings.json`, `CLAUDE.md`, each one copied when the host has it. A plain `coi shell` that reuses a container copies them only while the container has none of Claude's config files yet. Coi merges its own sandbox settings into the container's `settings.json`, so the `hooks` entries of the host file arrive with it. When the host `settings.json` is not valid JSON, Coi writes the sandbox settings alone.
- Coi does not copy `~/.claude/hooks/`, so a hook command that names a script under it has no script to run in the container. On most events Claude Code treats a hook that fails to start as a non-blocking error: a `PreToolUse` call goes ahead, with a `<hook name> hook failed` notice in the transcript. The call is blocked when the command starts and exits 2, as a missing script run through `python3` does. Setting `onFailure` to `"block"` blocks the action on an event that can block it; on `PostToolUse` the tool already ran, so nothing is blocked there. The field has no effect on `Stop`, `SubagentStop`, `TaskCompleted` and `TeammateIdle` hooks, where a missing script stays non-blocking even on exit 2, and none on a hook that runs with `async` or `asyncRewake`. Coi prints no warning for a missing hook script. To share the host's scripts or keep hooks in the repo, see [Configuration - Mounting Additional Files](Configuration#mounting-additional-files).
- Session storage: `~/.coi/sessions-claude/`
- Resume: `coi shell --resume` (auto-continues last conversation)

**Claude-Specific Settings:**

You can configure Claude Code-specific settings in your `.coi/config.toml`:

```toml
[tool]
name = "claude"

[tool.claude]
effort_level = "medium"  # "low", "medium", "high", "xhigh", "max", or "auto"
```

The `effort_level` setting controls Claude's response thoroughness. By default it is unset, leaving the user in control of the effort level interactively inside Claude; when set, Coi injects the configured level into the session. Either way, Coi suppresses the interactive effort selection prompt during autonomous shell sessions.

**Requirements:**

- Claude account (shows login screen if not authenticated)
- API access via Anthropic or AWS Bedrock

### opencode

Open-source AI coding agent from [opencode.ai](https://opencode.ai).

```toml
# Select opencode in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "opencode"
```

A per-tool [profile](Profiles) selects the tool from the command line: `coi shell --profile opencode-dev` carries the tool's whole setup, not just its name.

**Configuration:**

- Config file: `~/.config/opencode/opencode.json` (XDG-compliant location)
- Session storage: opencode's data dirs (`~/.local/share/opencode/` with its SQLite session database, and `~/.local/state/opencode/`) are mounted from per-workspace host dirs under `~/.coi/tool-data/opencode/<workspace-hash>/`, so they survive ephemeral containers and stay out of the workspace. When the workspace's host dir does not exist yet, coi moves opencode's data from the workspace (`.local/share/opencode/`, `.local/state/opencode/`) into it; [opencode2](#opencode2-opencode-v2) never takes that data. If the move fails, coi warns and the data stays in the workspace. OpenCode v1 sessions can also be in opencode2's host dir (`~/.coi/tool-data/opencode2/<workspace-hash>/share/`): [Migration Guide - Upgrading to 0.16](Migration-Guide#upgrading-to-016) says how they got there and how to copy them to opencode's.
- Resume: `coi shell --resume` with `[tool] name = "opencode"` configured (or `--continue`, both are aliases). As for the other tools, it needs a saved session for the workspace, and when you pass both flags, a session ID wins over a flag without one (see [`--resume` Flag](Container-Lifecycle-and-Sessions#--resume-flag)). In that session, coi opens the workspace's latest opencode session with `opencode --session <id>`; when it finds none, it starts opencode with `--continue`.
- Permissions: in bypass mode (the default) coi also starts opencode with `--auto`, which approves everything that is not explicitly denied. Otherwise an `ask` rule in the host or workspace `opencode.json`, an agent's permission or `OPENCODE_PERMISSION` would win over coi's `"*": "allow"`, as OpenCode applies the last matching rule. `--auto` needs OpenCode 1.18 or later; `coi build` installs a newer one. With `permission_mode = "interactive"` coi does not pass `--auto`.

**Requirements:**

- API key required (unlike Claude, opencode will not start without one)
- Set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` environment variable
- Or configure in `~/.config/opencode/opencode.json`:

```json
{
  "providers": {
    "anthropic": {
      "apiKey": "sk-ant-..."
    }
  }
}
```

**Key Differences from Claude:**

| Feature | Claude Code | opencode |
|---------|-------------|----------|
| Login screen | Shows if no API key | Fails if no API key |
| Session storage | `~/.claude/` (home dir) | `~/.local/share/opencode/` (SQLite), mounted from `~/.coi/tool-data/opencode/` on the host |
| Resume behavior | `--resume` continues last conversation | `--resume` or `--continue` (identical aliases) resumes the saved session, then opens the workspace's latest opencode session |
| Config location | `~/.claude/` directory | `~/.config/opencode/opencode.json` |
| Permission bypass | Auto-injected into settings.json | Auto-injected `"permission": {"*": "allow"}` and the `--auto` flag |

**Not in the default image** - the image installs [opencode2](#opencode2-opencode-v2) by default. To keep opencode (v1), add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "opencode2", "pi", "opencode"]
```
```bash
coi build --force
```

### opencode2 (OpenCode v2)

OpenCode v2, installed as `opencode2` next to `opencode` (v1).

```toml
# Select opencode2 in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "opencode2"
```

**In the default image:** `coi build` installs a pinned 2.x release with mise from OpenCode's GitHub releases (`github:anomalyco/opencode`) and checks the download against the release's sha256 digest and GitHub attestation. `opencode2` runs the newest installed 2.x. On an image where OpenCode v2 was unpacked by hand instead of installed with mise, `opencode2 upgrade` fails with "Could not detect the installation method": rebuild it with `coi build --force`.

**Upgrading:** in the container, `opencode2 upgrade` installs the newest 2.x with mise, and `opencode2 upgrade <version>` that 2.x version; both remove the other installed versions. OpenCode's GitHub releases start at 2.2.0, so `opencode2 upgrade` with an older version exits `2` with `opencode2 upgrade: versions before 2.2.0 have no GitHub release`. opencode2 has its own mise data dir (`~/.local/share/coi/opencode2-mise`) and is not in the global mise config: its binary is also called `opencode`, and a shim for it on `PATH` would shadow OpenCode v1.

opencode2 launches like [opencode](#opencode): same flags and the same config dir (`~/.config/opencode/`). The differences:

- Binary: `opencode2` (`[tool] binary` still overrides it)
- Launch: coi starts opencode2 with `--standalone` (`coi run --prompt`, which needs bypass mode, runs `opencode2 run --standalone --auto`), so no background `opencode serve --service` outlives the session: opencode2's own server exits with it.
- Config files: coi copies the host's `opencode.json` and `cli.json` (v2's TUI config) instead of opencode's `opencode.json` and `tui.json`. `opencode.jsonc` is not copied: v2 loads it after `opencode.json`, so its settings would win over the sandbox settings coi merges into `opencode.json`.
- Permissions: in bypass mode (the default) coi also starts opencode2 with `--auto`, which approves everything that is not explicitly denied. Otherwise a v2 `permissions` rule with `ask`, in the host or the workspace config, would win over coi's v1 `permission` setting. With `permission_mode = "interactive"` coi does not pass `--auto`.
- Session storage: the same data dirs as opencode, mounted from `~/.coi/tool-data/opencode2/<workspace-hash>/` on the host. opencode2 never takes the data in the workspace (see [opencode](#opencode)), and OpenCode v1 history is not imported.
- Plan files: OpenCode v2's Plan agent writes plans to `~/.opencode/plan`. coi mounts that dir from `~/.coi/tool-data/opencode2/<workspace-hash>/plan/` on the host, so plans survive ephemeral containers. A workspace's own `.opencode/plan` is not touched. A persistent container that does not have this mount yet gets it the next time coi starts it (not with `coi shell --container`). The plans it already holds in `~/.opencode/plan` are copied to the host dir first; a plan of the same name already there is kept, and coi warns that the container's copy stays hidden. Past 8 GiB of file content or 500,000 entries the copy fails and copies nothing to the host. If the copy fails, coi warns and the plans stay in the container, hidden by the mount.
- coi's saved sessions are kept apart from opencode's (`sessions-opencode2`). A saved opencode2 session never includes `service.json` (it holds the background server's password), even if opencode2 was started by hand without `--standalone`.
- Resume: `coi shell --resume` (or `--continue`) needs a saved opencode2 session for the workspace, as for the other tools (see [`--resume` Flag](Container-Lifecycle-and-Sessions#--resume-flag)); opencode's saved sessions do not count, so after you switch from opencode it fails with `no previous session to resume for this workspace` until the first opencode2 session is saved. coi cannot look up the opencode2 session inside it, so it starts opencode2 with `--continue`.

### pi

AI coding assistant from [pi.dev](https://pi.dev).

```toml
# Select pi in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "pi"
```

**Configuration:**

- Config directory: `~/.pi/agent/`
- Essential config files copied from host: `settings.json`, `models.json`, `auth.json`, `AGENTS.md`
- Session storage: redirected to `.pi-sessions/` in the workspace (via `PI_CODING_AGENT_SESSION_DIR`) so sessions survive ephemeral container recreation
- Resume: `coi shell --resume` with `[tool] name = "pi"` configured (pi auto-continues via `--continue`; it manages its own session discovery)

**Context injection:** pi has no permission-bypass system (it runs autonomously without a permission gate), so `permission_mode` is effectively a no-op. Sandbox context is injected by symlinking `~/.pi/agent/APPEND_SYSTEM.md` to `~/SANDBOX_CONTEXT.md` — pi appends `APPEND_SYSTEM.md` to its system prompt without replacing your `AGENTS.md`.

**Requirements:**

- pi authenticated (`auth.json`) or an API key forwarded via `forward_env`

### omp (Oh My Pi)

[Oh My Pi (`omp`)](https://github.com/can1357/oh-my-pi), a coding agent in the pi family.

```toml
# Select omp in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "omp"
```

**Not in the default image** - omp is opt-in at build time. Add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "omp"]   # omit this key to install the default set (claude, opencode2, pi)
```
```bash
coi build --force
```

**Configuration:**

- Config directory: `~/.omp/`
- Copied from the host: `config.yml`, `models.yml`, `agent.db` with its `agent.db-wal` (credentials) and `AGENTS.md` from `~/.omp/agent`
- Session storage: redirected to `.omp-sessions/` in the workspace (via `PI_CODING_AGENT_SESSION_DIR`; `OMP_SESSION_DIR` is set to the same path) so sessions survive ephemeral container recreation and `coi shell --resume` continues them — the same mechanism `pi` uses
- Context injection: the sandbox context is linked to `~/.omp/agent/APPEND_SYSTEM.md` (appended to omp's system prompt, like pi's `APPEND_SYSTEM.md`)

**Authentication:** log in on the host first, and coi copies `agent.db` (omp's credential store) into the container. omp can encrypt the credentials in it with a master key kept in the host's OS credential vault (macOS Keychain, Windows Credential Manager, or a Secret Service keyring on Linux). The key stays on the host, so omp in the container cannot use the encrypted credentials. By default an existing unencrypted store stays unencrypted, and a fresh store is encrypted only when the vault answers without prompting; on a headless host (SSH session, CI, Linux without a display) it is encrypted only when encryption is forced (`auth.encrypt: true` or `OMP_AUTH_ENCRYPT=1`).

**Encrypted credentials:** when the `agent.db` coi copies holds encrypted credentials, coi prints a warning at session start; the session still starts. The check needs `sqlite3` in the container; without it coi prints no warning. To fix it, on the host set `auth.encrypt: false` in `~/.omp/agent/config.yml` and run omp once, or run omp once with `OMP_AUTH_ENCRYPT=0` when the config does not set `auth.encrypt: true` (the variable wins only while it is set). That start reads the vault one last time and leaves the credentials unencrypted in the host's `agent.db`. It must be able to read the vault: with a locked or unreachable keyring (for example over SSH) the credentials stay encrypted. Then start coi again. A plain `coi shell` that reuses a container copies the host files only while the container has none of omp's config files yet; `coi shell --resume`, which needs a saved omp session, copies them again.

### Codex CLI

OpenAI's coding agent, [Codex CLI](https://learn.chatgpt.com/docs/codex/cli).

```toml
# Select codex in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "codex"

# Optional model / reasoning knobs
[tool.codex]
# model = "o4-mini"          # -> codex -m <model>
# reasoning_effort = "high"  # -> codex -c model_reasoning_effort=high
```

**Not in the default image** - Codex is opt-in at build time. Add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "codex"]   # omit this key to install the default set (claude, opencode2, pi)
```
```bash
coi build --force
```

If the image would be built without your configured tool (see `agents` above), coi warns when it builds the image (`coi build`, or the auto-build on `coi shell`/`coi run`). The check uses the resolved agent set — the profile's `[container.build] agents` over the top-level ones — so a profile without its own `[container.build]` does not trigger the warning when the top-level `agents` include the tool. If the tool is still missing at launch, see [Tool Not Installed](#tool-not-installed).

**Permission mode:** `bypass` (default) maps to `--dangerously-bypass-approvals-and-sandbox` - the Incus container is the sandbox, codex's own Landlock sandbox may not work nested inside it, and the flag also skips the first-run folder-trust prompt. `interactive` keeps codex's own approval prompts (`-s workspace-write -a on-request`).

**Configuration:**

- Config directory: `~/.codex/`
- Host files seeded into the container: `auth.json`, `config.toml`, `AGENTS.md` (via the same credential catalog claude/opencode/pi use).
- Unlike the others there is no settings-file injection - codex config is TOML while coi's settings merge is JSON-only, so `config.toml` is copied verbatim and everything coi controls is passed as launch flags (centralized in `CodexTool.BuildCommand`).
- Context injection: the sandbox context block is written into `~/.codex/AGENTS.md` (container-global - never the workspace `AGENTS.md`, which lives on the host bind-mount).
- Resume: `coi shell --resume` discovers the newest `sessions/**/rollout-*.jsonl` UUID and runs `codex resume <uuid>`, falling back to `codex resume --last`.
- The workspace `.codex/config.toml` is a protected path (read-only + placeholder), like `.claude/settings.json`, so a contained agent cannot plant a host-auto-executed command (notify hooks, MCP launchers).

**Authentication:** log in on the host first with `codex login`, and coi seeds `~/.codex/auth.json` into the container. A plain `coi shell` that reuses a container copies the host files only while the container has none of codex's config files yet; `coi shell --resume`, which needs a saved codex session, copies them again. If the host stores credentials in the OS keyring (no `auth.json`) or you have never logged in, authenticate inside the container with `codex login --device-auth` (needs device-auth enabled in your org) or `codex login --with-api-key` - the plain `codex login` browser flow cannot work in a container because its OAuth localhost callback is unreachable from the host browser.

### goose

[goose](https://goose-docs.ai), an open-source coding agent.

```toml
# Select goose in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "goose"
```

**Not in the default image** - goose is opt-in at build time. Add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "goose"]   # omit this key to install the default set (claude, opencode2, pi)
```
```bash
coi build --force
```

The build installs a pinned goose release with mise (see [Keeping Tools Up to Date](#keeping-tools-up-to-date)).

**Configuration:**

- Config directory: `~/.config/goose/`
- Host files copied into the container: `config.yaml`, `secrets.yaml`, `.goosehints`, `AGENTS.md`, and the provider token files `chatgpt_codex/tokens.json`, `githubcopilot/info.json`, `gemini_oauth/tokens.json`, `xai_oauth/tokens.json`, `kimicode/token.json`. On a resume, coi also copies a token file that the saved session does not have yet.
- Image defaults: `/etc/goose/config.yaml` turns goose telemetry off (`GOOSE_TELEMETRY_ENABLED: false`) and keeps secrets in a file, not the system keyring (`GOOSE_DISABLE_KEYRING: true`). A copied host `config.yaml` that sets these keys wins.
- Launch: coi starts `goose session`.
- Permissions: coi sets the container env var `GOOSE_MODE` from [`permission_mode`](#permission-mode): `approve` (goose asks before every tool call) for `interactive`, `auto` otherwise. The env var wins over the mode in your goose `config.yaml`, also on a resume. `GOOSE_MODE` is goose's own approval mode, not a security control: the container is the security boundary.
- Context injection: coi writes the [sandbox context](Sandbox-Context) as a coi-managed block into `~/.config/goose/.goosehints`, which goose loads as global hints. Your own hints in that file are kept.
- Session storage: goose's data dir (`~/.local/share/goose/`, with its SQLite session database) and state dir (`~/.local/state/goose/`) are mounted from per-workspace host dirs under `~/.coi/tool-data/goose/<workspace-hash>/`, so sessions survive ephemeral containers.
- A saved goose session (`~/.coi/sessions-goose/`) leaves out `tls` and `roaming_node_key`, the private keys of `goose serve`, which coi does not run.
- Not supported: coi runs only `goose session`, `goose run`, and `goose session list` (to find the session to resume). It does not run goose Desktop (the build installs only the `goose` CLI), `goose serve`, `goose acp`, `goose gateway`, or `goose schedule`.
- Resume: `coi shell --resume` needs a saved goose session for the workspace (see [`--resume` Flag](Container-Lifecycle-and-Sessions#--resume-flag)). coi then looks up the workspace's latest goose session and runs `goose session --resume --session-id <id>`; when it finds none, it starts a new goose session.
- Headless runs: `coi run --prompt` runs `goose run --quiet --instructions -` with the prompt on stdin (see [Fire-and-Forget Prompt Runs](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt)).

**Authentication:** with the image default `GOOSE_DISABLE_KEYRING: true`, goose in the container reads provider API keys from env vars and from `~/.config/goose/secrets.yaml`. Keys that goose on the host keeps in the OS keyring do not reach the container. Put them in the host `secrets.yaml`, which coi copies (goose on the host writes that file when its keyring is disabled or unavailable), or pass them as env vars with `forward_env` (see [Passing API Keys](#passing-api-keys)). Once the container has any of goose's config files, a plain `coi shell` copies none of its host config or credential files; a host key added later reaches the container through `coi shell --resume`, which needs a saved goose session.

**Note:** on every start, goose fetches its model catalog from `https://models.dev/api.json` in the background, and goose has no setting to turn this off. A failed fetch only logs a warning, so in [allowlist mode](Network-Isolation#allowlist-mode) you do not have to add `models.dev` to `allowed_domains`.

## Passing API Keys

For opencode, pi, goose, and other tools that require API keys:

```toml
# Via forward_env in config (~/.coi/config.toml)
[defaults]
forward_env = ["ANTHROPIC_API_KEY"]
```

```bash
# Via host config file (copied into container automatically; a plain coi shell
# that reuses a container copies them only while it has none of the tool's config files yet)
# ~/.config/opencode/opencode.json (and tui.json; opencode2 gets cli.json instead of tui.json) on host is copied and merged with the permission setting
# ~/.config/goose/secrets.yaml on host is copied for goose
```

## Tool Selection

Tool selection is config-only: coi has no `--tool` flag. For per-invocation switching, use a per-tool [profile](Profiles): `coi shell --profile opencode-dev`. To switch tools inside one persistent container (keeping its code and packages), give two per-tool profiles the same `[container] session_name` — see [Running a different AI tool in the same container](Container-Lifecycle-and-Sessions#running-a-different-ai-tool-in-the-same-container).

### Per-Project (.coi/config.toml)

```toml
# .coi/config.toml in project root
[tool]
name = "opencode"
```

> **Note:** A `.coi.toml` in the project root makes Coi stop with an error that gives the move command; one owned by neither the current user nor root is skipped with a warning instead, unless `$COI_CONFIG` names it, which loads it as trusted with no warning. See [Configuration](Configuration#per-repository-configuration) for details.

### Global Default (~/.coi/config.toml)

```toml
[tool]
name = "opencode"
```

**Precedence:** profile (`--profile`) > `.coi/config.toml` > global config > `"claude"` (default)

## Tool Credentials and Third-Party Providers

The credential files each built-in tool needs (listed under "Configuration" above) come from Coi's embedded credential catalog and are copied into the container automatically when `coi shell` creates it, on `coi shell --resume`, into a reused container that has none of the tool's config files yet, and on every `coi run` in prompt mode (`--prompt`, `--prompt-file`, `--prompt-name`) — pushed, chowned to the container user, never bind-mounted. The same catalog serves tools that are not Coi-managed AI tools: a profile or config can reference a named bundle, or declare an ad-hoc file, via `[[credentials]]`:

```toml
# e.g. a profile that runs Claude through Ollama Cloud
[[credentials]]
bundle = "ollama"          # copies ~/.ollama/id_ed25519 into the container, mode 0600
```

See [Configuration](Configuration) for the ad-hoc form and the trust model (ad-hoc entries from untrusted project configs are gated behind `coi trust`).

## Permission Mode

By default, Coi bypasses the permission prompts of Claude Code, opencode, opencode2, Codex CLI and goose, so they run autonomously. pi and omp ignore the setting: each keeps its own behaviour. If you prefer a human-in-the-loop workflow where the tool asks before running commands, set `permission_mode` under `[tool]`:

```toml
# .coi/config.toml or ~/.coi/config.toml
[tool]
permission_mode = "interactive"  # "bypass" (default) or "interactive"
```

| Tool | `bypass` (default) | `interactive` |
|------|--------------------|---------------|
| `claude` | `--permission-mode bypassPermissions` flag + bypass settings injected into `settings.json` | No bypass flag or settings - Claude asks before running commands unless your host or workspace Claude settings allow them (read-only commands like `ls` run without asking), and **auto mode stays selectable in-session** (Shift+Tab) |
| `opencode` | `--auto` flag + `"permission": {"*": "allow"}` injected into `opencode.json` | No `--auto`; `"permission": {"*": "ask"}` injected - opencode asks before running commands unless a host or workspace `opencode.json` rule, an agent's permission or `OPENCODE_PERMISSION` allows the action (the last matching rule wins) |
| `opencode2` | Same as `opencode`, plus the `--standalone` flag | Same as `opencode`, plus the `--standalone` flag; a v2 `permissions` rule also wins |
| `codex` | `--dangerously-bypass-approvals-and-sandbox` | `-s workspace-write -a on-request` - codex's own approval prompts stay on |
| `goose` | Container env var `GOOSE_MODE=auto` | Container env var `GOOSE_MODE=approve` - goose asks before every tool call |
| `pi` | No effect: pi has no permission gate and runs autonomously either way | No effect |
| `omp` | No effect: coi changes no flag or setting for omp | No effect |

**Notes:**

- This is a cross-cutting setting: one value for whichever tool is active; how it maps depends on the tool (table above)
- A [declared tool](Adding-New-Tools#declaring-a-tool) ignores the setting in `coi shell`: coi passes it only to the built-in tools above
- `coi run --prompt` needs `bypass`: a headless run has no terminal to approve tool use, so under `interactive` it exits with code 2 before any container work ([Fire-and-Forget Prompt Runs](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt))
- For Claude, opencode and opencode2 the mode is also in an injected settings file, which a reused persistent container keeps: a change from `bypass` to `interactive` takes effect when the container is recreated, or on `coi shell --resume` that restarts the tool (for Claude, only when the host has a `settings.json`); a change to `bypass` takes effect on any launch that restarts the tool, because the bypass flag skips the prompts regardless of the old file. codex and goose take the mode from launch flags and env vars. For every tool, a launch that only reattaches to a still-running session keeps that session's mode. Claude's `disableAutoMode` policy (last note) is cleared only when the managed-settings file is rewritten: with `interactive` and `[git] strip_attribution = false` there is nothing to write, so a policy from an earlier `bypass` session stays in a reused container and auto mode remains blocked until the container is recreated
- Effort level settings (for Claude) are always injected regardless of permission mode
- Empty or omitted value defaults to `"bypass"` for backward compatibility
- A config file (`~/.coi/config.toml`, `.coi/config.toml` or the file `$COI_CONFIG` points at, see [Configuration Hierarchy](Configuration#configuration-hierarchy)) does not reject any other value, for example `"Interactive"` (wrong case). Coi prints this warning on stderr and runs the tool as `bypass`:
  `Warning: [tool] permission_mode = "Interactive" is not valid (valid: "bypass", "interactive"); using "bypass"`.
  In a [profile](Profiles), such a value fails schema validation. [Directory Structure](Profiles#directory-structure) lists which commands then fail.
- **Auto mode under `interactive`:** for Claude, Coi writes the Claude Code managed-settings policy (`disableAutoMode`) only under `bypass`. That policy is the highest-precedence tier, un-overridable by any user setting, and it strips auto mode from the in-session Shift+Tab cycle. So `interactive` is a genuinely interactive session: you get manual approval prompts by default and can opt into auto mode yourself. Under `bypass` the policy suppresses Claude's startup auto-mode prompt.

## Keeping Tools Up to Date

Of the tools in `[container.build] agents`, `coi build` installs claude, codex, omp, goose and opencode (v1) with mise, each at a version pinned in coi's image build script. mise checks each download against the release's sha256 digest. The tools are installed under `~/.local/share/coi/agents-mise/installs`, and `/usr/local/bin/<tool>` links each one. [opencode2](#opencode2-opencode-v2) is also pinned, in its own mise data dir.

A newer version of these tools and opencode2 comes with a newer coi image: run `coi update`, then `coi build --force` (see [Old Image After Coi Update](Image-Management#old-image-after-coi-update)). A persistent container keeps the image it was created from. pi is not pinned: the build runs pi's install script (`https://pi.dev/install.sh`), so `coi build --force` gets the newest pi.

The tools' own updaters in the container:

- `claude update` installs the latest release into `~/.local/bin`, but coi still starts the pinned claude in `/usr/local/bin` (unless [`[tool] binary`](#running-commands-before-the-tool-and-wrapping-it) names another executable). Claude Code's auto-updater is off: the image sets `DISABLE_AUTOUPDATER` in `/etc/claude-code/managed-settings.d/coi.json`.
- `codex update` fails with `Could not detect the Codex installation method`.
- `opencode upgrade` (v1) asks whether to install anyway.
- `omp update` replaces omp in place.
- `opencode2 upgrade` installs the newest 2.x (see [opencode2](#opencode2-opencode-v2)).

## Running Commands Before the Tool and Wrapping It

Two `[tool]` settings, which can be combined, run your own commands or executable without rebuilding the image:

```toml
# ~/.coi/config.toml
[tool]
pre_launch = ["npm install"]                       # run before the tool starts, every session
# binary = "/workspace/scripts/claude-wrapper.sh"  # launch this instead of the tool's executable
```

- `pre_launch` runs commands in the container before the tool starts; a failing or slow command never blocks the session. It is honored only from your own config, not a project's.
- `binary` replaces the executable coi launches; it receives the tool's usual arguments, so a wrapper can do its own setup and `exec` the tool.

See [Configuration → Running commands before the agent](Configuration#running-commands-before-the-agent-pre_launch) and [Replacing the tool's executable](Configuration#replacing-the-tools-executable-binary).

## Skills

`[tool] skills` copies skill folders from the host into the selected tool's skills directory every time `coi shell` or `coi run` in prompt mode (`--prompt`, `--prompt-file`, `--prompt-name`) starts, so the same list works for every built-in tool:

```toml
# ~/.coi/config.toml
[tool]
skills = ["~/skills/release"]
```

| Tool | Skills directory |
|------|------------------|
| `claude` | `~/.claude/skills` |
| `opencode`, `opencode2` | `~/.config/opencode/skills` |
| `pi` | `~/.pi/agent/skills` |
| `codex` | `~/.codex/skills` |
| `omp`, `goose` | `~/.agents/skills` |

A [declared tool](Adding-New-Tools#declaring-a-tool) with `skills_dir` in its `tool.toml` gets the same install into that directory.

See [Configuration → Installing skills](Configuration#installing-skills-skills) for the rules, including why it does not combine with a skills mount.

## Tool Not Installed

If the configured tool is not in the container, `coi shell` prints this instead of bash's `command not found`:

```text
coi: <binary> not found in this container. If <tool> is missing from the image, add it to [container.build] agents, run coi build --force, then recreate a persistent container.
```

`coi shell` in a tmux session (the default) shows the message in the session, then a bash prompt. `coi shell` with `[shell.tmux] enabled = false` prints `Error: exit status 127` and exits with code 1.

`coi run --prompt` prints the same message and exits with code 127, but only in bypass mode (the default) and only for the tools it supports ([Fire-and-Forget Prompt Runs](Headless-Orchestration#fire-and-forget-prompt-runs-coi-run---prompt)). With `codex`, `pi` or `omp`, and with any tool under `permission_mode = "interactive"`, it exits with code 2 before any container work, whether the tool is installed or not.

For a [declared tool](Adding-New-Tools#declaring-a-tool), `coi shell` prints another remedy, because `coi build` does not install a declared tool. `coi run --prompt` prints it too, when it can run the tool (its `[prompt]` declares the prompt and sets `headless_args`):

```text
coi: <binary> not found in this container. <tool> is a declared tool, and coi build does not install it: install its binary with [container.build] script or commands or [tool] pre_launch.
```

The check runs after the [`[tool] pre_launch`](#running-commands-before-the-tool-and-wrapping-it) commands, so a tool that they install still starts. A persistent container keeps the image it was created from, so it gets a tool added to `agents` only when it is recreated.

## Adding New Tools

A new AI coding assistant does not need Go code: declare it in `~/.coi/tools/<name>/tool.toml` and select it with `[tool] name = "<name>"`. A built-in tool is written in Go against the `Tool` interface, but reads its data from an embedded `tool.toml` definition ([Built-in Tools in Go](Adding-New-Tools#built-in-tools-in-go)).

**→ See [Adding New Tools](Adding-New-Tools)** for the `tool.toml` keys and the Go interfaces.

## Sandbox Context File

Coi injects a `~/SANDBOX_CONTEXT.md` (and an optional structured `~/SANDBOX_CONTEXT.json`) describing the sandbox to the tool, and by default wires it into each built-in tool's native context system, and into a declared tool's `auto_context_file`.

**→ See [Sandbox Context](Sandbox-Context)** for what it includes, auto-context injection per tool, disabling it, and custom / JSON context files.

## See Also

- [Configuration](Configuration) - Tool-specific configuration options
- [Profiles](Profiles) - Per-profile tool selection
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How tools run inside containers
- [Sandbox Context](Sandbox-Context) - The injected environment description and auto-context injection
- [Adding New Tools](Adding-New-Tools) - Declare a new assistant in `tool.toml`, or implement the `Tool` interface
- [Architecture and Security Model](Architecture-and-Security-Model) - How sandbox context injection fits into the security model
