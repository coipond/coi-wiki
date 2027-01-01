# Sandbox Context File

Coi automatically injects a `~/SANDBOX_CONTEXT.md` file into the container of every `coi shell` session and every `coi run` in prompt mode (`--prompt`, `--prompt-file`, `--prompt-name`), describing the sandbox environment to AI tools. This is part of Coi's isolation model — tools receive accurate information about what they can and cannot do without needing host configuration. See [Architecture and Security Model](Architecture-and-Security-Model) for how this fits into the broader security design. This includes:

- Workspace path and home directory
- OS and architecture
- Container mode (ephemeral/persistent) and container name (after a new [`[tool] memory = "fresh"`](Container-Lifecycle-and-Sessions#persistent-mode-container-persistent--true) session removed the tool's memory in a reused container, the container name entry also says the session started without the history and memory of earlier sessions and that what they installed and set up is still there, so the agent checks before it installs it again; `~/SANDBOX_CONTEXT.json` does not change)
- Network mode and restrictions
- SSH agent availability
- Docker availability
- User privileges and sudo access (with `[security] passwordless_sudo = false` the file says there is no sudo, and `~/SANDBOX_CONTEXT.json` has `"sudo_available": false`)
- Protected paths and limitations
- The `/tmp` cleanup limits that are on ([`tmp_max_age` and `tmp_max_size`](Resource-and-Time-Limits#tmp-cleanup-tmp_max_age-tmp_max_size)), with a reminder to keep files needed later in the workspace or home directory

The file is rendered from a built-in template with session-specific values and regenerated on every session start (including resume), so AI tools always have current information about their environment.

Values that can change per [slot](Container-Lifecycle-and-Sessions#aliases-and-slots) or per run are in the last section, `# This Session`: the workspace path, container name (with the memory note above), timezone (see [`[timezone]`](Configuration)), SSH agent, GitHub CLI, protected paths and forwarded environment variable lines, and the "Published Ports" and "Git Configuration" sections. The text before it is the same for every slot and run of one config, so the tool's prompt cache keeps it. The exception is persistent mode. When the config does not set `[container] persistent`, a launch takes persistent mode from the session it resumes, or from a container marked persistent by [`coi persist`](Container-Lifecycle-and-Sessions#coi-persist) or an earlier persistent launch. The Container mode and limitations entries then show that mode, so they can differ between slots and runs.

## Auto-Context Injection

By default, Coi also injects the sandbox context into each built-in tool's native context-loading mechanism, and into a declared tool's `auto_context_file` (`auto_context = true`):

- **Claude Code**: Sandbox context is written to `~/.claude/CLAUDE.md`, which Claude auto-reads at every session start. If the host has a `CLAUDE.md` with user instructions, those are preserved: the sandbox context is written as a single marker-delimited managed block (`# BEGIN COI Sandbox Context (managed by coi - do not edit this block)` … `# END COI Sandbox Context (managed by coi)`), and injection is idempotent — each session replaces the managed block with one fresh copy and removes older unmarked copies, while non-managed content is left untouched.
- **OpenCode**: The `instructions` field in `opencode.json` is set to reference `~/SANDBOX_CONTEXT.md`.
- **Codex**: A managed block is written into the container's `~/.codex/AGENTS.md` (never the workspace `AGENTS.md`).
- **pi**: `~/.pi/agent/APPEND_SYSTEM.md` is symlinked to `~/SANDBOX_CONTEXT.md`.
- **omp**: `~/.omp/agent/APPEND_SYSTEM.md` is symlinked to `~/SANDBOX_CONTEXT.md`.
- **goose**: A managed block is written into `~/.config/goose/.goosehints`, which goose loads as global hints. Your own hints in that file are preserved.
- **[Declared tools](Adding-New-Tools#declaring-a-tool)**: A managed block is written into `auto_context_file` in the tool's `config_dir`. A declared tool without `auto_context_file` gets no auto-context.

This means the built-in tools, and a declared tool with `auto_context_file`, automatically have full sandbox awareness without users needing to manually reference `~/SANDBOX_CONTEXT.md`.

For Claude Code, Codex, goose and declared tools, Coi keeps the content of the file that is not its own and writes the managed block after it, separated by a blank line.

With the built-in template, the parts of the managed block that change between slots or runs are the ones described above for `~/SANDBOX_CONTEXT.md`. A container name Coi generates ends in the slot number; a name given with `coi shell --container` is used as is.

To disable (the `~/SANDBOX_CONTEXT.md` file is still created):

```toml
[tool]
auto_context = false
```

**Override with a custom file:**

```toml
[tool]
context_file = "~/my-sandbox-context.md"
```

When `context_file` is set, Coi uses your custom file instead of the built-in template. Supports `~` expansion.

**Machine-readable companion (`~/SANDBOX_CONTEXT.json`):**

For programmatic consumers, Coi also writes a structured, versioned JSON
companion to the Markdown context (on by default; set `context_json = false` to skip it):

```toml
[tool]
context_json = true                      # default: write ~/SANDBOX_CONTEXT.json
context_json_file = "~/my-context.json"  # optional: use your own file instead of the built-in template
```

Custom context files (`context_file` / `context_json_file`) are honored only
from trusted-scope config (`~/.coi/config.toml` / `$COI_CONFIG`), not from an
untrusted project `./.coi/config.toml`.

## See Also

- [Supported Tools](Supported-Tools) - per-tool context-injection behavior
- [Configuration](Configuration) - the `[tool]` context options (`context_file`, `context_json`, `auto_context`)
- [Architecture and Security Model](Architecture-and-Security-Model) - how context injection fits the security model
- [Profiles](Profiles) - per-profile context files
