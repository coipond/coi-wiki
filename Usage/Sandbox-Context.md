# Sandbox Context File

Coi automatically injects a `~/SANDBOX_CONTEXT.md` file into every container, describing the sandbox environment to AI tools. This is part of Coi's isolation model — tools receive accurate information about what they can and cannot do without needing host configuration. See [Architecture and Security Model](Architecture-and-Security-Model) for how this fits into the broader security design. This includes:

- Workspace path and home directory
- OS and architecture
- Container mode (ephemeral/persistent; after [`[tool] memory = "fresh"`](Container-Lifecycle-and-Sessions#persistent-mode-container-persistent--true) removed the tool's memory in a reused container, the entry also says the session started without the history and memory of earlier sessions and that what they installed and set up is still there, so the agent checks before it installs it again; `~/SANDBOX_CONTEXT.json` does not change)
- Network mode and restrictions
- SSH agent availability
- Docker availability
- User privileges and sudo access (with `[security] passwordless_sudo = false` the file says there is no sudo, and `~/SANDBOX_CONTEXT.json` has `"sudo_available": false`)
- Protected paths and limitations
- The `/tmp` cleanup limits that are on ([`tmp_max_age` and `tmp_max_size`](Resource-and-Time-Limits#tmp-cleanup-tmp_max_age-tmp_max_size)), with a reminder to keep files needed later in the workspace or home directory

The file is rendered from a built-in template with session-specific values and regenerated on every session start (including resume), so AI tools always have current information about their environment.

## Auto-Context Injection

By default, Coi also injects the sandbox context into each tool's native context-loading mechanism (`auto_context = true`):

- **Claude Code**: Sandbox context is written to `~/.claude/CLAUDE.md`, which Claude auto-reads at every session start. If the host has a `CLAUDE.md` with user instructions, those are preserved: the sandbox context is written as a single marker-delimited managed block (`# BEGIN COI Sandbox Context (managed by coi - do not edit this block)` … `# END COI Sandbox Context (managed by coi)`), and injection is idempotent — each session replaces the managed block with one fresh copy and removes older unmarked copies, while non-managed content is left untouched.
- **OpenCode**: The `instructions` field in `opencode.json` is set to reference `~/SANDBOX_CONTEXT.md`.
- **Codex**: A managed block is written into the container's `~/.codex/AGENTS.md` (never the workspace `AGENTS.md`).
- **pi**: `~/.pi/agent/APPEND_SYSTEM.md` is symlinked to `~/SANDBOX_CONTEXT.md`.
- **omp**: `~/.omp/agent/APPEND_SYSTEM.md` is symlinked to `~/SANDBOX_CONTEXT.md`.
- **goose**: A managed block is written into `~/.config/goose/.goosehints`, which goose loads as global hints. Your own hints in that file are preserved.

This means these tools automatically have full sandbox awareness without users needing to manually reference `~/SANDBOX_CONTEXT.md`.

For Claude Code, Codex and goose, Coi keeps the content of the file that is not its own and writes the managed block after it, separated by a blank line. If the file has no other content, it contains only the managed block.

With the built-in template, some parts of the managed block change between slots or runs:

- The container name. A name Coi generates ends in the slot number; a name given with `coi shell --container` is used as is.
- The timezone (see [`[timezone]`](Configuration)).
- The note on the Mode line after `[tool] memory = "fresh"` removed the tool's memory in a reused container.
- The names of the forwarded environment variables, when any are forwarded.
- The "Published Ports" section, when ports are published.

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
