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
skills_dir = ".mytool/skills"           # skills directory, relative to the home directory
memory_paths = ["memory"]               # in config_dir, memory of earlier sessions
session_excluded_files = ["server.key"] # in config_dir, left out of the saved session

[sandbox_settings]
auto_approve = true

[env]
MYTOOL_HISTORY = "{workspace}/.mytool-history"

[session]
files = "sessions/*.json"

[prompt]
args = ["--prompt-file", "{prompt_file}"] # added when there is a prompt
headless_args = ["--print"]               # added only by coi run --prompt

[[data_dirs]]
name = "history"                        # unique name
path = ".mytool/history"                # relative to the home directory
```

The names and arguments in this example are placeholders: use the ones your tool takes.

| Key | Description |
| ----- | ------------- |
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
| `[prompt] stdin` | `true`: the prompt file goes on the tool's stdin. |
| `[prompt] args` | Arguments added to the command only when there is a prompt. `{prompt_file}` expands to the container path of the file that holds the prompt. |
| `[prompt] headless_args` | Arguments added only by `coi run --prompt`, `--prompt-file` and `--prompt-name`, so the tool runs the prompt and exits; `coi tool spec` does not add them. They come before `[prompt] args` in the command. |
| `skills_dir` | The tool's skills directory, relative to the home directory. [`[tool] skills`](Configuration#installing-skills-skills) copies the listed folders into it; that page lists which folders are skipped and when a mount skips the whole install. |
| `memory_paths` | Paths in `config_dir` that hold the tool's memory of earlier sessions. [`[tool] memory = "fresh"`](Container-Lifecycle-and-Sessions#persistent-mode-container-persistent--true) removes them before each new `coi shell` session in a reused persistent container; that page lists the exceptions (`coi run`, a live tool session, `--container`). `--resume` removes them and restores the resumed session's from its saved session. When the saved session holds none of them or one cannot be read, the container's memory stays instead. Only the paths the saved session holds come back. |
| `[[data_dirs]]` | A container directory whose data must survive ephemeral containers without living in the workspace. Each entry has a `name` and a `path` relative to the home directory: coi mounts a per-workspace host directory (`~/.coi/tool-data/<tool>/<workspace-hash>/<name>`) over it. |
| `session_excluded_files` | Files in `config_dir` that coi leaves out of a saved session. |
| `sqlite_wal_files` | SQLite DBs in `config_dir` that run in WAL mode. On resume, coi removes the container's `<db>-wal` and `<db>-shm` before it pushes a DB the host has. Each DB and its `<db>-wal` must be in `config_files`. |

Placeholders:

- `{session_id}`: in `launch_args`, coi's session ID; in `resume_args`, the session ID to resume (found with `[session] files`, or given with `coi tool spec --resume-id`).
- `{workspace}`: in `[env]` values, the workspace path in the container.
- `{prompt_file}`: in `[prompt] args`, the container path of the file that holds the prompt.

A placeholder in an args key that does not expand it is refused at load. The check covers `launch_args`, `resume_args`, `continue_args`, `[prompt] args` and `[prompt] headless_args`; the error names the key, the value and the keys that expand the placeholder. `[env]` values are not checked: only `{workspace}` is replaced there, and other text stays as written.

Rules:

- The directory name must match `^[a-z0-9][a-z0-9_-]*$`.
- Each argument may contain only letters, digits and `._:/@+=,{}-`: no whitespace, quotes or `$`.
- `[prompt] args` or `[prompt] headless_args` need `stdin = true` or `{prompt_file}` in `[prompt] args`.
- `config_dir`, `config_files`, `sandbox_settings_file`, `auto_context_file`, `skills_dir`, `memory_paths`, `session_excluded_files`, `sqlite_wal_files`, each `[[data_dirs]] path` and `[session] files` must be relative paths inside their directory, and not the directory itself (`.`).
- `config_files`, `sandbox_settings_file`, `auto_context_file`, `memory_paths`, `session_excluded_files`, `sqlite_wal_files` and `[session] files` need `config_dir`.
- `config_dir` and each `config_files` or `memory_paths` entry may contain only letters, digits and `._/@+,=:-`: no whitespace, quotes, globs or `$`.
- Each `[[data_dirs]]` needs a `name` matching `^[a-z0-9][a-z0-9_-]*$` and a `path`; no two entries may share a `name` or a `path`. `from_workspace` and `from_container` are for built-in tools only: using one in a declared tool is an error.
- Each `sqlite_wal_files` DB and its `<db>-wal` must be in `config_files`.
- Each `[env]` name must be a valid variable name, `^[A-Za-z_][A-Za-z0-9_]*$`.
- `[session] files` must be a valid glob.
- An unknown key is an error.

With an invalid definition, `coi shell` and `coi tool spec` fail with exit code 5 (see [Container Operations - Exit Codes](Container-Operations#exit-codes)), and the error names the file. `coi run --prompt` exits with code 2. `coi build` prints a warning and goes on. `coi health` reports the error in its `tool`, `saved_sessions` and `sessions_directory` checks.

### How Coi Treats a Declared Tool

- **Built-in names win.** A built-in name (for example `claude`) always selects the built-in tool: coi does not read `~/.coi/tools/claude/tool.toml`.
- **Symlinks work.** `~/.coi/tools/<name>` can be a symlink to a directory, for example from a dotfile manager.
- **`coi build` does not install it.** Install the binary with [`[container.build]`](Image-Management#creating-custom-images) `script` or `commands`, or with [`[tool] pre_launch`](Configuration#running-commands-before-the-agent-pre_launch). `coi build` warns about this when the configured tool is a declared tool, and a launch without the binary says so (see [Tool Not Installed](Supported-Tools#tool-not-installed)).
- **The same session handling as a built-in.** A declared tool gets the same git identity, credentials and session save. Its saved sessions are in `~/.coi/sessions-<name>/`. Of the saved sessions, `coi list --all`, `coi clean --sessions` and `coi df` cover the configured tool's: `[tool] name` from your config, not from the `[defaults] profile`. When another tool is configured, pass `--profile <profile>`, where that profile sets `[tool] name = "<name>"`, to reach the declared tool's sessions (see [Profiles](Profiles)).
- **`[tool] skills` installs into `skills_dir`.** coi copies the [`[tool] skills`](Configuration#installing-skills-skills) folders into the tool's `skills_dir`, subject to the skip rules that page lists. A tool without a skills directory skips the whole list with the warning `[tool] skills ignored: <name> has no skills directory`.
- **Prompt support comes from `[prompt]`.** `coi run --prompt` runs a declared tool only when `[prompt]` declares how the prompt reaches the tool (`stdin = true` or `{prompt_file}` in `args`) and sets `headless_args`; otherwise it exits with code 2 before any container work. `coi tool spec --prompt-file` puts the prompt in the launch command when `[prompt]` declares it; when it declares none, the spec returns the prompt file path in the `prompt` field, for [out-of-band delivery](Headless-Orchestration#prompt-delivery-for-tools-that-cannot-embed-it).

## Built-in Tools in Go

A built-in tool reads its data from an embedded `tool.toml` definition, `internal/tool/builtin/<name>/tool.toml`, in the same format as `~/.coi/tools`. Instead of `config_dir` it sets `bundle = "<credential bundle>"`: the config directory and its files come from that bundle, not from the file. Go code keeps what the file cannot say (for example opencode's launch args, sandbox settings and session discovery: see the comment in `builtin/opencode/tool.toml`) and reads the rest from the definition with `mustBuiltin`.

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

These interfaces match the `skills_dir`, `memory_paths`, `[[data_dirs]]`, `session_excluded_files` and `sqlite_wal_files` keys: a declared tool implements them all from its definition, and a built-in implements the ones it needs in Go:

```go
type ToolWithSkillsDir interface {
    Tool
    SkillsDir() string                // Skills directory, relative to the home dir
}

type ToolWithMemoryPaths interface {
    Tool
    MemoryPaths() []string            // Paths in the config dir holding memory of earlier sessions
}

type ToolWithDataDirs interface {
    Tool
    DataDirs() []DataDir              // Data dirs backed by per-workspace host dirs
}

type ToolWithSessionExcludes interface {
    Tool
    SessionExcludedFiles() []string   // Paths in the config dir left out of a saved session
}

type ToolWithSQLiteWALFiles interface {
    SQLiteWALFiles() []string         // SQLite DBs in WAL mode, as paths inside the config dir
}
```

Tools that can be launched non-interactively with an initial prompt (for `coi tool spec`) can implement `ToolWithPrompt` and expose model/effort as container env via `ToolWithContainerEnv`; see [Headless Orchestration](Headless-Orchestration) for how those are used.

See `internal/tool/tool.go` and `internal/tool/opencode.go` for complete examples.

## See Also

- [Supported Tools](Supported-Tools) - the built-in tools
- [Sandbox Context](Sandbox-Context) - the context a new tool inherits and can auto-load
- [Headless Orchestration](Headless-Orchestration) - the `ToolWithPrompt` / `ToolWithContainerEnv` capabilities `coi tool spec` uses
- [Architecture and Security Model](Architecture-and-Security-Model) - the isolation model a new tool runs inside
