# Tmux Automation

Interact with running AI coding sessions for automation workflows.

> Building an external orchestrator that owns the tool's runtime (its own
> terminal, streaming, and lifecycle)? See [Headless Orchestration](Headless-Orchestration)
> (`coi tool spec`) — it prints the tool's launch command + env for you to run,
> and composes with the `coi tmux send` / `capture` commands below for
> out-of-band prompt delivery and I/O.

## List Sessions

```bash
# List all active tmux sessions
coi tmux list
```

## Send Commands

Send commands or prompts to a running AI session:

```bash
# Send a prompt to the AI
coi tmux send coi-abc12345-1 "write a hello world script"

# Send an exit command
coi tmux send coi-abc12345-1 "/exit"

# Send multiple commands
coi tmux send coi-abc12345-1 "run tests"
coi tmux send coi-abc12345-1 "fix any failures"
```

The text is typed exactly as given: coi and tmux pass it on unexpanded, so no shell between them expands `$VAR` or backticks in it, a text equal to a tmux key name (`Enter`, `C-c`) is not read as that key, and a newline in the text arrives as a line feed. A shell prompt in the pane still runs the text it receives: after the tool exits, the pane runs a shell, and text sent to that prompt is executed and expanded by it. The Enter that submits the text is appended after it. A text that starts with `-` needs `--` before it:

```bash
coi tmux send coi-abc12345-1 -- "--flag-like text"
```

The host shell still expands `$VAR` inside a double-quoted argument before coi sees the text. To run a command in the container instead of typing it, use `coi container exec`.

## Capture Output

Capture the current visible output from a session:

```bash
# Capture output from specific session
coi tmux capture coi-abc12345-1
```

## Automation Use Cases

### Batch Processing

Send prompts in sequence and poll for completion before moving on:

```bash
#!/bin/bash

# Helper: wait until the session output stops changing
wait_for_idle() {
  local session="$1"
  local prev=""
  while true; do
    current=$(coi tmux capture "$session")
    [ "$current" = "$prev" ] && break
    prev="$current"
    sleep 3
  done
}

for prompt in "create tests" "document code" "optimize performance"; do
  coi tmux send coi-abc12345-1 "$prompt"
  wait_for_idle coi-abc12345-1
  coi tmux capture coi-abc12345-1 > "output-${prompt// /-}.txt"
done
```

> **Polling, Not Sleep**
> Fixed `sleep` durations are unreliable — tasks complete at different speeds. The `wait_for_idle` helper above polls until output stabilizes. For AI tools that print a prompt marker when ready (e.g., `>`), grep for that marker instead of comparing full output.

### CI/CD Integration

```bash
#!/bin/bash
# Start a persistent session, run an AI task, capture results
# (persistence comes from config: [container] persistent = true)

# Launch and wait for the session to be ready
coi shell --background
SESSION=$(coi list --running --format=json | jq -r '.active_containers[0].name')

# Send task and wait for completion
coi tmux send "$SESSION" "analyze code for security issues"

# Poll until output stabilises (AI tool returned to prompt)
prev=""
while true; do
  current=$(coi tmux capture "$SESSION")
  [ "$current" = "$prev" ] && break
  prev="$current"
  sleep 5
done

coi tmux capture "$SESSION" > security-report.txt
coi shutdown "$SESSION"
```

### Monitoring

```bash
# Periodically check AI session output
while true; do
  coi tmux capture coi-abc12345-1 | grep -i "error\|warning" && notify-send "Issue detected"
  sleep 300
done
```

### Unattended Tasks

```bash
# Queue multiple AI tasks to run overnight
# (persistence via config: [container] persistent = true)
coi shell --slot 1 --background
sleep 5
coi tmux send coi-abc12345-1 "refactor module A"
coi tmux send coi-abc12345-1 "refactor module B"
coi tmux send coi-abc12345-1 "refactor module C"
coi tmux send coi-abc12345-1 "/exit"
```

## Mouse and Scrollback

The image's `/etc/tmux.conf` turns tmux mouse mode on, so in `coi shell` the mouse wheel scrolls the session's scrollback instead of stepping through the shell history:

- A plain drag selects text in tmux copy mode. For the terminal's own selection, hold Shift while you drag (Option in some macOS terminals).
- In a pager (`less`, `man`, `git log`) or another full-screen program without mouse support, the wheel sends Up/Down keys, so it scrolls that program.
- `coi tmux send` (and `coi shell --background` into an existing session) leaves copy mode first, so a command sent after a wheel scroll still runs.
- Settings in your own `~/.tmux.conf` in the container win: tmux loads it after `/etc/tmux.conf`.

The setting comes with the image: it takes effect after the next `coi build`. A persistent container keeps mouse mode off until it is recreated from the new image.

## Notes

- Sessions use tmux internally
- Standard tmux commands work after attaching with `coi attach`
- Use container name (from `coi list`) to target specific sessions
- Commands are sent as-is to the AI tool's input (see [Send Commands](#send-commands))
- Capture shows the current terminal buffer (visible output only)

## See Also

- [Headless Orchestration](Headless-Orchestration) - `coi tool spec`: drive any tool from an external orchestrator
- [Container Operations](Container-Operations) - Full container management commands
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How sessions and tmux windows relate
