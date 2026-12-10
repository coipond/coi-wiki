# Adding New Tools

There are two ways to add an AI coding assistant to Coi:

- **Declare it** in `~/.coi/tools/<name>/tool.toml`, without Go code. See [Declaring a Tool](#declaring-a-tool).
- **Build it into coi** in Go, as the [supported tools](Supported-Tools) are. See [Built-in Tools in Go](#built-in-tools-in-go).

## Declaring a Tool

Put a `tool.toml` file in `~/.coi/tools/<name>/` on the host, then select the tool by its directory name:

```toml
# ~/.coi/config.toml
[tool]
name = "mytool"
```

`~/.coi/tools/mytool/tool.toml`:

```toml
binary = "mytool"                       # required: the executable to launch
launch_args = ["--session={session_id}"]
resume_args = ["--resume={session_id}"] # resume with a known session ID
continue_args = ["--continue"]          # resume without one
config_dir = ".mytool"                  # relative to the home directory
config_files = ["config.json"]          # relative to config_dir
sandbox_settings_file = "settings.json" # a JSON file in config_dir
auto_context_file = "CONTEXT.md"        # in config_dir, gets the sandbox context

[sandbox_settings]
auto_approve = true

[env]
MYTOOL_HISTORY = "{workspace}/.mytool-history"

[session]
files = "sessions/*.json"
```

The names and arguments in this example are placeholders: use the ones your tool takes.

| Key | Description |
|-----|-------------|
| `binary` | **Required.** The executable coi launches. The same rule as [`[tool] binary`](Configuration#replacing-the-tools-executable-binary) applies: a command name or path, no whitespace, quotes or shell metacharacters. A `[tool] binary` in your config replaces it. |
| `launch_args` | Arguments for a new session. |
| `resume_args` | Arguments to resume a known session ID: on `coi shell --resume` and [`coi tool spec --continue`](Headless-Orchestration#resume-strategies-at-most-one) when `[session] files` finds one, and on `coi tool spec --resume-id <id>` with that ID. |
| `continue_args` | Arguments to resume without a session ID: on `coi shell --resume` when `[session] files` finds no ID or there is no `resume_args`, on `coi tool spec --continue` when `[session] files` finds an ID but there is no `resume_args`, on `coi tool spec --resume-id <id>` when there is no `resume_args`, and on `coi tool spec --resume-latest`. |
| `config_dir` | The tool's config directory, relative to the home directory. coi sets it up in the container and saves it with the session. |
| `config_files` | Files in `config_dir` that coi copies from the host. |
| `always_setup_config` | `true`: set up `config_dir` in the container also when the host has none. |
| `sandbox_settings_file` | A JSON file in `config_dir`. coi merges `[sandbox_settings]` into it. |
| `[sandbox_settings]` | Settings merged into `sandbox_settings_file`, for example the settings that turn off the tool's permission prompts. Needs `sandbox_settings_file`. |
| `auto_context_file` | A file in `config_dir` that gets the [sandbox context](Sandbox-Context#auto-context-injection). Without it, the tool gets no auto-context. |
| `[env]` | Environment variables for the tool in the container. |
| `[session] files` | A glob in `config_dir`. The base name of the newest matching file, without its extension, is the session ID that `resume_args` gets. |

Placeholders:

- `{session_id}`: in `launch_args`, coi's session ID; in `resume_args`, the session ID to resume (found with `[session] files`, or given with `coi tool spec --resume-id`).
- `{workspace}`: in `[env]` values, the workspace path in the container.

Rules:

- The directory name must match `^[a-z0-9][a-z0-9_-]*$`.
- Each argument may contain only letters, digits and `._:/@+=,{}-`: no whitespace, quotes or `$`.
- `config_dir`, `config_files`, `sandbox_settings_file`, `auto_context_file` and `[session] files` must be relative paths inside their directory, and not the directory itself (`.`).
- `config_files`, `sandbox_settings_file`, `auto_context_file` and `[session] files` need `config_dir`.
- Each `[env]` name must be a valid variable name, `^[A-Za-z_][A-Za-z0-9_]*$`.
- `[session] files` must be a valid glob.
- An unknown key is an error.

With an invalid definition, `coi shell` and `coi tool spec` fail with exit code 5 (see [Exit Codes](Container-Operations#exit-codes)), and the error names the file. `coi run --prompt` exits with code 2. `coi build` prints a warning and goes on. `coi health` reports the error in its `tool`, `saved_sessions` and `sessions_directory` checks.

### How Coi Treats a Declared Tool

- **Built-in names win.** A built-in name (for example `claude`) always selects the built-in tool: coi does not read `~/.coi/tools/claude/tool.toml`.
- **Symlinks work.** `~/.coi/tools/<name>` can be a symlink to a directory, for example from a dotfile manager.
- **`coi build` does not install it.** Install the binary with [`[container.build]`](Image-Management#creating-custom-images) `script` or `commands`, or with [`[tool] pre_launch`](Configuration#running-commands-before-the-agent-pre_launch). `coi build` warns about this when the configured tool is a declared tool, and a launch without the binary says so (see [Tool Not Installed](Supported-Tools#tool-not-installed)).
- **The same session handling as a built-in.** A declared tool gets the same git identity, credentials and session save. Its saved sessions are in `~/.coi/sessions-<name>/`, and `coi list`, `coi clean --sessions` and `coi df` find them also when another tool is configured.
- **No prompt support.** A declared tool cannot run `coi run --prompt` (it exits with code 2), and `coi tool spec` does not put the prompt in the launch command: it returns the prompt file path for [out-of-band delivery](Headless-Orchestration#prompt-delivery-for-tools-that-cannot-embed-it).

## Built-in Tools in Go

A built-in tool implements the `Tool` interface:

```go
type Tool interface {
    Name() string
    Binary() string
    ConfigDirName() string
    SessionsDirName() string
    BuildCommand(sessionID string, resume bool, resumeSessionID string) []string
    DiscoverSessionID(stateDir string) string
    GetSandboxSettings() map[string]interface{}
}
```

Tools that use a config directory (most tools) should also implement `ToolWithConfigDirFiles`, which tells Coi which files to copy from the host and where to inject sandbox settings:

```go
type ToolWithConfigDirFiles interface {
    Tool
    EssentialConfigFiles() []string       // Files to copy from host config dir
    SandboxSettingsFileName() string      // File to inject sandbox/bypass settings into
    StateConfigFileName() string          // Sibling state file (e.g. ".claude.json"), "" if none
    AlwaysSetupConfig() bool              // Run config setup even when the host config dir is absent
}
```

Tools that support configurable reasoning effort (like Claude) can implement `ToolWithEffortLevel`:

```go
type ToolWithEffortLevel interface {
    Tool
    SetEffortLevel(level string)  // "low", "medium", "high", "xhigh", "max", or "auto"
}
```

Tools that support configurable permission modes can implement `ToolWithPermissionMode`:

```go
type ToolWithPermissionMode interface {
    Tool
    SetPermissionMode(mode string)  // "bypass" (default) or "interactive"
}
```

Tools that support auto-loading context from a file (like Claude's `~/.claude/CLAUDE.md`) can implement `ToolWithAutoContextFile`:

```go
type ToolWithAutoContextFile interface {
    Tool
    AutoContextFile() string  // Path relative to home dir (e.g. ".claude/CLAUDE.md")
}
```

Tools that reference the context file path in their config (like OpenCode's `instructions` field) can implement `ToolWithAutoContextPath`:

```go
type ToolWithAutoContextPath interface {
    Tool
    SetAutoContextPath(path string)  // Absolute path to sandbox context file
}
```

Tools that can be launched non-interactively with an initial prompt (for `coi tool spec`) can implement `ToolWithPrompt` and expose model/effort as container env via `ToolWithContainerEnv`; see [Headless Orchestration](Headless-Orchestration) for how those are used.

See `internal/tool/tool.go` and `internal/tool/opencode.go` for complete examples.

## See Also

- [Supported Tools](Supported-Tools) - the built-in tools
- [Sandbox Context](Sandbox-Context) - the context a new tool inherits and can auto-load
- [Headless Orchestration](Headless-Orchestration) - the `ToolWithPrompt` / `ToolWithContainerEnv` capabilities `coi tool spec` uses
- [Architecture and Security Model](Architecture-and-Security-Model) - the isolation model a new tool runs inside
