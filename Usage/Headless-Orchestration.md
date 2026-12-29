# Headless Orchestration (`coi tool spec`)

`coi tool spec` is a non-executing command that prints the exact launch
command + environment for the profile's tool inside an existing container.
An external orchestrator then runs that command through its own container
exec + tmux — owning the terminal, streaming, input, and lifecycle — instead of
coi launching and driving the tool itself.

This is the thin seam for building automation on top of coi: coi already knows
how to turn a profile into the right argv for any supported tool (session id,
resume, model, permission), and `coi tool spec` is how you get that out without
executing it. Adding a new tool stays a coi-side change with zero orchestrator
work.

> For scripting an interactive session (send a prompt, capture output),
> you usually want [Tmux Automation](Tmux-Automation) instead. Reach for
> `coi tool spec` when an external driver needs to own the tool's runtime.

# Fire-and-Forget Prompt Runs (`coi run --prompt…`)

For cron and other unattended automation, `coi run` can execute the AI agent
against a predefined prompt, run it to completion, and exit with the agent's
own status code (`124` when `[limits.runtime] max_duration` stopped the
container, see [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop))
— no external orchestrator, no TTY, no interaction:

```bash
coi run --prompt "Update all dependencies and open a PR"   # inline prompt text
coi run --prompt-file ./nightly.md                         # prompt from a host file
coi run --prompt-name nightly-maintenance                  # a named prompt (see below)
```

The three flags are mutually exclusive, and none can be combined with a
positional command (`coi run --prompt … -- <cmd>` is a usage error) — a headless
prompt run is the command.

**Requirements**

- **`[tool] permission_mode = "bypass"`** — a headless run has no terminal to
  approve tool use, so bypass mode is required (it is the default; see
  [Configuration](Configuration)).
- **Tool support** — supported for the `claude`, `goose`, `opencode` and
  `opencode2` tools, and for a [declared tool](Adding-New-Tools#declaring-a-tool)
  whose `tool.toml` `[prompt]` declares the prompt (`stdin = true` or
  `{prompt_file}` in `args`) and sets `headless_args`; any other tool exits 2
  before any container work. coi runs
  the prompt with `goose run --quiet --instructions -` (`goose`, prompt on
  stdin), `opencode run --auto` (`opencode`) or `opencode2 run --standalone
  --auto` (`opencode2`). With these three tools, stdin piped into `coi run
  --prompt` does not reach the agent (`claude` still reads it). A declared
  tool with `stdin = true` gets the prompt file on stdin, so piped input does
  not reach it; with only `{prompt_file}` in `args` there is no redirect, so
  piped input reaches it.

## Named Prompts — the `[prompts]` Table

Instead of repeating prompt text, register reusable prompts in a `[prompts]`
table and invoke them by name with `--prompt-name`. Each entry is either an
inline string or a `{ file = "…" }` table whose path resolves relative to
the config file:

```toml
# ~/.coi/config.toml
[prompts]
tidy                = "Run the formatter and linter, commit any fixes."
nightly-maintenance = { file = "prompts/nightly.md" }   # relative to this config
```

`[prompts]` is also available in [profiles](Profiles) and inherits like the rest
of a profile's config.

> **Trusted-scope only.** `[prompts]` is honored only from trusted-scope
> config (`~/.coi/config.toml` / `$COI_CONFIG`). A `[prompts]` table in an
> untrusted project `./.coi/config.toml` (or a project-supplied profile) is
> stripped at load — an untrusted repo cannot inject prompts that run with
> bypass permissions.

## Cron Example

Because the run exits with the agent's status code, it drops straight into cron. A run that `[limits.runtime] max_duration` stopped exits with code `124` (see [Resource and Time Limits - Time Limits and Auto-Stop](Resource-and-Time-Limits#time-limits-and-auto-stop)). Coi's own failures use the codes in [Container Operations - Exit Codes](Container-Operations#exit-codes).

```cron
# Nightly maintenance at 03:00, logged for review
0 3 * * * cd ~/project && coi run --prompt-name nightly-maintenance >> ~/coi-nightly.log 2>&1
```

# `coi tool spec` — Launch Spec for an External Orchestrator

## Synopsis

```bash
coi tool spec --container <ctr> --session-id <id> --prompt-file <host> \
    [--system-prompt-file <host>] \
    [--continue[=<id>] | --resume-id <id> | --resume-latest] \
    --json
```

## What It Prints

With `--json`, it prints the spec as one compact JSON line on stdout: a
`command` (argv) and a tool-derived `env`. The example is pretty-printed for
reading: the real line has no whitespace between JSON tokens and escapes `<`
and `>` as `\u003c` and `\u003e`:

```json
{
  "command": ["claude","--verbose","--permission-mode","bypassPermissions",
              "--session-id","<id>","</home/code/.coi/runs/<id>.prompt"],
  "env": { "ANTHROPIC_MODEL": "opus", "CLAUDE_CODE_EFFORT_LEVEL": "high" }
}
```

- **`command`** — the exact argv to run in the container, built from the profile's
  tool, so it is correct for any tool (claude/codex/opencode/opencode2/pi/omp/goose, or a
  [declared tool](Adding-New-Tools#declaring-a-tool)). The
  claude and codex commands reference the prompt from a staged file, so arbitrary
  prompt text (quotes, newlines, `$()`, a leading `-`) cannot corrupt the command:
  claude reads the file on stdin through a `<` redirect (as in the example above),
  codex gets `-- "$(cat …/<id>.prompt)"`. Run the command through a shell (e.g.
  `bash -c "<command>"`) so the redirect and substitution apply. The opencode,
  opencode2, pi, omp and goose commands carry no prompt, and neither does codex
  with a prompt of 128 KiB or more, nor a declared tool whose `tool.toml`
  `[prompt]` declares no prompt: see
  [Prompt Delivery for Tools That Cannot Embed It](#prompt-delivery-for-tools-that-cannot-embed-it).
- **`env`** — tool-derived environment only. Per tool:
  claude: `ANTHROPIC_MODEL` and `CLAUDE_CODE_EFFORT_LEVEL`, when the profile sets
  a model or effort; goose: `GOOSE_MODE` (`auto`, or `approve` when
  `permission_mode = "interactive"`); codex, opencode and opencode2: none; pi:
  `PI_CODING_AGENT_SESSION_DIR`; omp: `PI_CODING_AGENT_SESSION_DIR` and `OMP_SESSION_DIR`. The pi and omp paths
  point under the container's workspace mount. A declared tool: its `[env]`. Secrets and
  auth stay with the caller — the orchestrator adds its own `--env` when it
  execs: a bare `--env NAME` (e.g. `--env CLAUDE_CODE_OAUTH_TOKEN`) takes the
  value from the orchestrator's own environment and keeps the secret off coi's
  command line ([Execute Commands](Container-Operations#execute-commands)). No
  auth is baked into the spec.

### Prompt Delivery for Tools That Cannot Embed It

Tools that cannot carry the initial prompt in their `command` (e.g. opencode,
codex with a prompt of 128 KiB or more, or a declared tool whose `tool.toml`
`[prompt]` declares no prompt) get a `prompt` field instead — the
in-container path to the staged prompt file — so the orchestrator delivers it
out-of-band after launch (e.g. `tmux load-buffer <path>` + `paste-buffer`, or
[`coi tmux send`](Tmux-Automation)).

## Flags

| Flag | Description |
|------|-------------|
| `--container <ctr>` | **Required.** Existing container to build the launch spec for. |
| `--session-id <id>` | **Required.** Session id for the launch. Validated as a safe token (letters, digits, `.`, `_`, `-`; starts alphanumeric; max 64) since it becomes a filename component and is joined into the shell-run command. |
| `--prompt-file <host>` | Host file whose contents are staged as the tool's initial prompt. |
| `--system-prompt-file <host>` | Host file staged as the tool's system prompt (only Claude supports one, via `--append-system-prompt-file`; codex, opencode, opencode2, pi, omp, goose and declared tools reject it). On a resume, see [System Prompt on a Resume](#system-prompt-on-a-resume). |
| `--json` | Print the spec as JSON (the machine-readable form orchestrators consume). |

### Resume Strategies (at Most One)

| Flag | Meaning |
|------|---------|
| `--continue[=<id>]` | **Discover-or-fresh.** Looks up coi's **host-side** session store (`~/.coi/…`) via `DiscoverSessionID`; resumes if found, else starts fresh. Only claude and codex sessions, and those of a declared tool with `[session] files`, are discoverable: for opencode, opencode2, pi, omp and goose it always starts fresh (use `--resume-latest`, or `--resume-id` for opencode and opencode2; for goose only `--resume-id`). Bare `--continue` targets `--session-id`. Correct when *coi* owns session persistence. |
| `--resume-id <id>` | **Assert, don't discover.** Builds a resume command for that exact id **verbatim** — no host-side lookup. For an orchestrator that owns session state itself (it restored the tool's state dir into the container and assigned the id). A `coi shell` session in a reused persistent container with `[tool] memory = "fresh"` can remove claude's and codex's conversations (and a declared tool's, when its `memory_paths` hold them): a new session removes all of them; a resume removes them and restores only the paths its saved session holds, so the conversation this id names can be gone. A resume removes nothing when the saved session holds none of the tool's memory files or one of them cannot be read. coi builds the resume command without checking the container for it. `coi shell --container` uses the container as it is. `--continue` looks only in the host-side session store, so it too can name a conversation the container no longer has (see [Container Lifecycle and Sessions - Persistent Mode](Container-Lifecycle-and-Sessions#persistent-mode-container-persistent--true)). |
| `--resume-latest` | **Resume-latest**, no id. Resumes the most recent conversation the tool can find. |

`--continue` / `--resume-id` / `--resume-latest` are mutually exclusive (a
usage error otherwise). Each renders in the tool's own vocabulary — e.g.
`--resume-id` becomes claude `--resume <id>`, codex `resume <id>`, opencode and
opencode2 `--session <id>`, goose `session --resume --session-id <id>`, a declared
tool its `resume_args` (`continue_args` without `resume_args`); pi/omp
resume the latest conversation. A declared tool renders `--resume-latest` with
its `continue_args`. goose has no resume without an id:
`--resume-latest` starts a new goose session.

> **No bare `--resume` on `coi tool spec`.** That name belongs to
> coi's root `--resume` (resume a coi session by id), which is inherited here but
> not read by this command. To avoid silently swallowing it, `coi tool spec
> --resume` is rejected with an error pointing at `--resume-latest` (no id) or
> `--resume-id <id>` (a specific id).

### System Prompt on a Resume

`--system-prompt-file` renders on a resume as it does on a new launch, but
Claude Code keeps the system prompt it recorded on that conversation's first
request. By default every later request reuses that recorded prompt, including
a launch that resumes the conversation
([System prompt flags in resumed conversations](https://code.claude.com/docs/en/cli-reference#system-prompt-flags-in-resumed-conversations)),
so a resume that adds, changes or drops the staged text does not change the
conversation's system prompt until that conversation is compacted or a new one
starts. A resume with the same text is not affected. coi does not pass
`--system-prompt-snapshot off`, the value that rebuilds the prompt on every
request instead of reusing the recorded one.

## Example: Orchestrator-Owned Resume

```bash
# The orchestrator has already restored the archived state dir into <ctr>.
coi tool spec --container <ctr> \
    --session-id <new-run-id> \
    --resume-id <prior-run-id> \
    --prompt-file <host-prompt> --json
# → one compact JSON line on stdout, pretty-printed here:
# { "command": ["claude","--verbose","--permission-mode","bypassPermissions",
#               "--resume","<prior-run-id>","<…/<new-run-id>.prompt"],
#   "env": { "ANTHROPIC_MODEL": "opus" } }
```

The orchestrator then runs that argv in its own `coi container exec -t <ctr>
--env … -- bash -c "<command>"` inside a tmux it controls, captured to its own
stream, with input via `send-keys` — adding its own auth `--env`; a bare name
keeps the value off coi's command line.

## Tool Hooks

An orchestrator often tracks the tool through hooks in the tool's own config:
for Claude Code, `hooks` such as `PreToolUse`, `Stop` and `SessionEnd` in
`~/.claude/settings.json`, with their scripts under `~/.claude/hooks/`. coi
installs no tool hooks of its own. Write yours into the container:

1. Start the container with `coi shell --no-tool --background`. Without
   `--no-tool`, `--background` also starts the tool in coi's own tmux session,
   before your hooks exist, so that instance runs without them. With `--no-tool`
   the session runs `bash` instead of the tool. coi prints the container name
   (see [Container Naming](Container-Lifecycle-and-Sessions#container-naming));
   steps 2 and 3 use it as `<ctr>`.
2. Write the hooks into the tool's config directory in the container home
   (`/home/code/.claude/`), with `coi container exec <ctr>` or
   [`coi file push`](File-Transfer).
3. Get the launch command with
   `coi tool spec --container <ctr> --session-id <id>` (see
   [Synopsis](#synopsis)) and run it with `coi container exec`, as shown above.

Merge your hooks into `settings.json`; do not replace the file. When the host
has a `~/.claude` directory, coi writes the container's `settings.json` from the
host `~/.claude/settings.json` (hooks included), merged with its own sandbox
settings, such as the bypass-permission keys. coi does not copy
`~/.claude/hooks/` by default; to share the host's scripts, mount that directory
read-only (see [Mounting Additional Files](Configuration#mounting-additional-files)).

coi writes the tool config during the start of a new container, so write the
hooks after the start. On `coi shell --resume`, coi again copies the host
`~/.claude/settings.json`, when there is one, over the container's file, so
write the hooks again after each resume. On a reused container that already has
the tool's config, a plain `coi shell` without `--resume` leaves that config as
it is; when the host has a `~/.claude` directory, a prompt run
(`coi run --prompt`) rewrites it from the host file and the sandbox settings
(from the sandbox settings alone when the host has no `settings.json`), so write
the hooks again after each prompt run.

Do not put the hooks in the workspace `.claude/settings.json` or
`.claude/settings.local.json`. By default these are
[protected paths](Security-Best-Practices#default-protected-paths), mounted
read-only in the container, so a write from inside the container fails
(`writable_paths` in trusted-scope config can lift this).

## Why Not Have coi Drive the Tool?

Having coi own the runtime (launch the tool in a coi-side tmux and hand back
handles) meant an external driver had to mirror it — tmux-in-tmux streaming lag,
auth not re-applied on a reused container, and no usable terminal input. `coi
tool spec` inverts that: coi computes, the driver runs. It reuses the driver's
already-working terminal path and stays a thin, tool-agnostic layer.

## See Also

- [Tmux Automation](Tmux-Automation) - `coi tmux send` / `capture`, which compose with `tool spec` for out-of-band prompt delivery and I/O
- [Container Operations](Container-Operations) - `coi container exec` and low-level container control
- [Supported Tools](Supported-Tools) - The per-tool command shapes `tool spec` renders
- [Profiles](Profiles) - Bundle tool + model + limits an orchestrator selects with `--profile`
