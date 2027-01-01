# Security Best Practices

Coi provides multiple layers of security to protect your host system from potentially malicious code generated or modified by AI tools.

## Automatic Path Protection (Default)

Coi automatically mounts security-sensitive paths as read-only by default. This prevents containers from modifying files that could execute automatically on your host system.

### Default Protected Paths

| Path | Risk | Protection |
|------|------|------------|
| `.git/hooks` | Git hooks execute on commits, pushes, etc. | Read-only mount |
| `.git/config` | Can set `core.hooksPath` to bypass hooks protection | Read-only mount |
| `.git/config.worktree` | Per-worktree config sink (with `extensions.worktreeConfig`) — can plant filter/diff/textconv drivers or `core.hooksPath` | Read-only mount |
| `.git/info/attributes` | Can name filter/textconv drivers that run on the host's next git operation | Read-only mount |
| `.git/commondir` | Names the dir git reads config and hooks from ([How It Works](#how-it-works)) | Read-only mount |
| `.husky` | Husky git hooks manager | Read-only mount |
| `.vscode` | VS Code `tasks.json` can auto-execute, `settings.json` can inject shell args | Read-only mount |
| `.coi` | Project Coi config — an agent could otherwise weaken the next session's settings | Read-only mount, when present |
| `.claude/settings.json` | Claude Code project settings carry `hooks` the host auto-executes | Read-only mount |
| `.claude/settings.local.json` | Same auto-executed `hooks` risk as `settings.json` | Read-only mount |
| `.codex/config.toml` | Codex project config can define commands/hooks that a later session auto-executes | Read-only mount |
| `.claude/hooks` | Claude Code hook scripts the host auto-executes | Read-only mount, when present |
| `.pre-commit-config.yaml`, `lefthook.yml`, `.lefthook.yml`, `lefthook-local.yml`, `.lefthook-local.yml`, `.lefthook`, `.lefthook-local` | pre-commit and lefthook run them on `git commit` | Read-only mount, when present |
| `.mcp.json`, `.gemini/settings.json`, `.cursor/hooks.json` | MCP and agent configs that host tools load without a prompt | Read-only mount, when present |
| `.idea` | JetBrains startup tasks | Read-only mount, when present |
| `.devcontainer`, `.devcontainer.json` | Dev container `initializeCommand` | Read-only mount, when present |
| `.npmrc`, `.yarnrc.yml`, `.pnpmfile.cjs`, `.pnpmfile.mjs` | npm, yarn and pnpm load them without a prompt: an edited one can run code on the host | Read-only mount, when present |
| `.irbrc`, `irbrc`, `_irbrc`, `.pryrc` | irb and pry load them without a prompt: an edited one can run code on the host | Read-only mount, when present |
| `mise.toml`, `.mise.toml`, `mise.local.toml`, `.mise.local.toml`, `.tool-versions` | mise loads them without a prompt: an edited one can run code on the host | Read-only mount, when present |

A path marked "when present" is protected only when it exists at session start. Coi does not create an absent one, so the container can create it. For the other rows, [How It Works](#how-it-works) says which absent paths Coi creates.

The host tool configs (the rows from `.claude/hooks` on) are run or loaded by host tools without a prompt. In the container, `git checkout` and `git pull` cannot update a tracked one. Change it on the host after the session stops (with `host_immutable`, the default, it is [immutable on the host](#host-side-immutable-protection) while a session runs), or remove it from the protected list with `writable_paths` in `~/.coi/config.toml` or `$COI_CONFIG`.

In addition to this static list, Coi dynamically discovers and protects the per-worktree git config file (`.git/worktrees/<name>/config.worktree`) of each linked worktree at session setup, since those are config sinks too when `extensions.worktreeConfig` is enabled. An absent one is created empty, so it is protected too. `writable_paths` and `disable_protection` apply to these files as to the static list, but a file listed in `writable_paths` is still created empty when absent. It also protects each existing `.git/worktrees/<name>/commondir`, which names the dir git reads config and hooks from in that worktree.

### Submodules and Nested Repositories

Host git also reads the git dirs of submodules: a plain `git status` in the superproject recurses into them, so a writable submodule `config` could run a command on the host (`core.fsmonitor`). At launch Coi therefore also finds:

- the git dirs of submodules (`.git/modules/**`, nested submodules included), also those git creates for a linked worktree (`.git/worktrees/<name>/modules/**`)
- the git dirs of repositories nested up to 3 levels below the workspace root

For each of them it mounts `hooks`, `config`, `config.worktree`, `info/attributes` and `commondir` read-only, plus the `.git` file of each submodule checkout when it exists. For each linked worktree of such a git dir it also mounts `worktrees/<name>/config.worktree` and, when it exists, `worktrees/<name>/commondir`. When its parent dir exists, Coi first creates these absent entries as at the workspace root (see [How It Works](#how-it-works)): `hooks` as an empty dir; `config`, `config.worktree`, `info/attributes`, `commondir` and `worktrees/<name>/config.worktree` as placeholder files. A symlinked entry, and anything below a symlinked dir, is skipped. `disable_protection` applies to these paths as to the defaults. When `writable_paths` lists one of the entries Coi creates, it is still created when absent, but not protected. With `[git] writable_hooks = true` their `hooks` are not created and stay writable. Discovery runs only at launch: a submodule or repository added during a session is protected from the next launch.

### How It Works

When you start a session, Coi:
1. Finds the protected paths in your workspace and creates the absent ones it can (see below)
2. Mounts them as separate read-only devices over the workspace mount, except those covered by a `secret_paths` mask (see below)
3. Reports how many paths were protected in the startup output

When Incus refuses to mount an existing protected path read-only (for example because a `[[mounts]]` entry uses the same container path), `coi shell` and `coi run` stop with an error instead of starting the session with that path writable. The error contains `cannot protect protected paths` and names each path that could not be protected with Incus's reason. This also covers the protected paths in the git common dir of a linked worktree workspace. An invalid entry of `protected_paths` or `additional_protected_paths` (empty, absolute, containing a `..` segment, or outside the workspace), a symlinked one, one below a symlinked dir, a workspace `.git` whose indirection coi cannot handle (see [Symlink Security](#symlink-security)), or an absent one whose placeholder cannot be created due to workspace permissions or a read-only filesystem gives a warning instead and the session starts without that path protected. Among the git entries coi discovers in the workspace (submodules, nested repositories and the workspace's own `.git/worktrees/<name>/`), a symlinked entry or an absent one whose placeholder cannot be created is skipped without a warning (see [Submodules and Nested Repositories](#submodules-and-nested-repositories)). Entries naming the same path (`.vscode`, `./.vscode/`) are protected once.

An absent entry of `protected_paths` or `additional_protected_paths` is created only when its name is one of these:

- `.git/hooks`, `.husky` and `.vscode`: created as empty dirs.
- `.git/config`, `.git/config.worktree`, `.git/info/attributes`, `.git/commondir`, `.claude/settings.json`, `.claude/settings.local.json` and `.codex/config.toml`: created as empty placeholder files, only when the parent dir exists. For the `.claude` and `.codex` files Coi creates the parent dir first. An absent `.git/commondir` gets the content `./`.

Coi skips any other absent path (for example `.coi`, `.npmrc` or `Makefile`). It never creates `.git`, so in a workspace that is not a git repository it skips the `.git/...` paths. It does not create or protect an entry that `writable_paths` also lists. With `[git] writable_hooks = true` it does not create or protect `.git/hooks`. With `disable_protection = true` it creates and protects no path.

A protected path at or below a `secret_paths` mask is not mounted as its own device: the read-only mask covers it and hides its content. Coi does not create it when absent. When it exists, it still counts in the `Protected paths (mounted read-only):` number (the count skips symlinks), and with `host_immutable` it still gets the host-side immutable attribute. An absent `.git/hooks` counts too, as long as `.git` exists as a directory. Example: `.npmrc` is in the default `protected_paths` and, with `--profile hardened`, in `secret_paths`.

A default run in a git repository that has a `.git/info` dir, none of the other default `protected_paths` entries (such as `.coi`, `.idea`, `.npmrc` or `mise.toml`) and no submodules, nested repositories or linked worktrees protects `.git/hooks`, `.git/config`, `.git/config.worktree`, `.git/info/attributes`, `.git/commondir`, `.husky`, `.vscode`, `.claude/settings.json`, `.claude/settings.local.json` and `.codex/config.toml`, and reports their number:

```text
Protected paths (mounted read-only): 10
```

The `Protected paths (mounted read-only):`, `Protected git common-dir paths (read-only):` and `Host-side immutable protection applied:` lines give counts only. To see each protected path, use `coi shell --json` (the `protected` list, see [Container Lifecycle and Sessions - JSON Output](Container-Lifecycle-and-Sessions#json-output---json)). A protected path that a `secret_paths` mask covers has no device of its own, so it is not in `protected`; its mask is in `masked`. When `devices_unread` is `true`, the lists show the config instead: such a path, if it exists, is also in `protected`.

If a protected `commondir` file names a dir other than its own git dir, Coi keeps the file as it is and warns about it at launch:

```text
Warning: unexpected git commondir, kept as it is; check it: .git/commondir -> /home/you/elsewhere/.git
```

`coi run` prints this line as it is; `coi shell` prefixes it with `[setup] `. Several findings are joined into one line with `, `. The file is shown relative to the workspace, or as an absolute path when it sits in the git common dir of a linked worktree workspace. The dir shown is the resolved target; when it does not resolve (for example it does not exist), it is shown unresolved, a relative one with the git dir's path in front. Coi checks the `commondir` of the root `.git`, of each submodule or nested git dir it finds at launch, and, when the workspace is a linked worktree, of its git common dir and the submodule git dirs under it. A `commondir` that is not in the protected list is not checked — for example one listed in `writable_paths`, or any `commondir` when `disable_protection = true`. It skips `worktrees/<name>/commondir` of a linked worktree: git writes that file there and it normally names another dir. It also skips a file that is absent, empty, Coi's `./` placeholder, one Coi cannot read, or one naming the git dir itself, also through a symlink. The session starts normally; the warning only asks you to check the file.

### Parent Dirs Are Pinned

Each dir between the workspace root and a protected path, and between a worktree's git common dir and its protected paths, is mounted over itself. Examples: `.git`, `.git/info`, `.claude`, `.codex`, a submodule checkout dir. Otherwise the container could rename such a dir, create it again and write the protected path in the new copy.

In the container, a pinned dir:

- cannot be renamed or removed (`Device or resource busy`)
- keeps its contents writable
- is a mount boundary: `rename(2)` of a file between it and the rest of the workspace fails with `EXDEV` (`Invalid cross-device link`)

Exceptions:

- A dir at or below a `secret_paths` mask is not pinned.
- A dir that another device already mounts (for example a `[[mounts]]` entry at `/workspace/.claude`) is not pinned, because that mount already blocks the rename. Each start logs `parent dir <path> not pinned`.

What to do when a rename fails: [Troubleshooting - Parent Dir of a Protected Path Cannot Be Renamed or Removed](Troubleshooting#parent-dir-of-a-protected-path-cannot-be-renamed-or-removed).

### Host-Side Immutable Protection

In addition to read-only mounts, Coi applies the Linux immutable attribute (`chattr +i`) on protected paths on the host during sessions. This prevents the `unshare -m` + `umount` bypass where a container process could remount a read-only path as writable.

**Key points:**

- Session cleanup clears the immutable bits, and so does a `coi shell` launch whose setup fails or is interrupted (Ctrl+C or `SIGTERM`): see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally). A path whose bit coi cannot clear stays immutable, and coi prints `Warning: Failed to clear immutable on ...`: see [Troubleshooting - Leftover Container After a Failed or Interrupted Launch](Troubleshooting#leftover-container-after-a-failed-or-interrupted-launch)
- Requires `CAP_LINUX_IMMUTABLE` on the `coi` binary (granted by `install.sh`)
- Manual install: `sudo setcap cap_linux_immutable=ep "$(readlink -f "$(which coi)")"`
- macOS/Colima/Lima: Graceful degradation (shared filesystems do not support immutable)
- Opt out: `[security] host_immutable = false`

### Guest API Disabled

The Incus guest API (`/dev/incus`) is disabled on all Coi containers via `security.guestapi=false`. This prevents container processes from querying host source paths via the device topology API, which would leak the host username and workspace layout.

### Opting Out

If you need the AI to manage git hooks or other protected paths:

```toml
# Via trusted-scope config: ~/.coi/config.toml (or the file $COI_CONFIG points at)
[git]
writable_hooks = true
```

Protection-weakening settings are honored only from trusted-scope config. A project config (`.coi/config.toml` inside the workspace) cannot weaken protections: Coi's untrusted-config sanitizer strips keys like `writable_hooks = true` from it with a warning, since a cloned repo must not be able to disable its own read-only protection. The same holds for security monitoring and the runtime limit: a `[monitoring]` value that would weaken monitoring by the rules listed in [Configuration](Configuration#what-you-can-set-in-coiconfigtoml), and a `[limits.runtime]` value that would lengthen `max_duration`, switch off `auto_stop`, delay the runtime limit's stop, raise `max_processes` or switch on `restart_on_max_duration`, are ignored from a project config or project profile.

A `.coi` in the current directory that belongs to neither the current user nor root is not read, so nothing in it reaches the sanitizer: coi skips its `config.toml`, its `profiles/` and its `[container] alias`. The same check covers the `.coi` of a `-w <dir>` or alias workspace: its `config.toml` is not applied. `$COI_CONFIG` is the exception: a file it names inside that `.coi`, and the profiles next to that file, load as trusted. The check reads the `.coi` by path, so in a directory another user can write that has no sticky bit, they could replace the `.coi` after the check; a sticky shared directory such as `/tmp` cannot be rewritten by them, so the common case is closed. A `.coi` created after the check is not covered: a missing `.coi` passes it. See [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration).

## Configuring Protected Paths

You can customize which paths are protected via the `[security]` config section.

### Add Additional Paths

Protect additional paths without replacing the defaults:

```toml
# ~/.coi/config.toml or .coi/config.toml
[security]
additional_protected_paths = ["Makefile", ".gradle"]
```

### Replace Default Paths

Replace the default list entirely (use with caution):

```toml
[security]
protected_paths = [".git/hooks"]  # Only protect .git/hooks
```

**Scope note:** because replacing the list can drop defaults, `protected_paths` is honored only from trusted-scope config (`~/.coi/config.toml` or `$COI_CONFIG`). It is stripped, with a warning, from a cloned repo's `.coi/config.toml`; project configs can only extend protection via `additional_protected_paths`.

### Disable Protection

> **Warning:** Disabling protection removes the read-only enforcement of every protected path, such as `.git/hooks`, `.vscode` and `.husky`. An AI tool operating in a compromised project can then modify your git hooks to execute arbitrary code on every commit. Only use this if you fully understand and accept the supply-chain risk.

Not recommended, but available if needed:

```toml
[security]
disable_protection = true
```

**Scope note:** `disable_protection` is honored only from trusted-scope config (`~/.coi/config.toml` or `$COI_CONFIG`). It is stripped, with a warning, from a cloned repo's `.coi/config.toml`.

## Committing AI-Generated Code

Even with automatic protection, it is good practice to disable hooks when committing AI-generated code as an extra safety layer:

```bash
# Commit with hooks disabled
git -c core.hooksPath=/dev/null commit --no-verify -m "your message"

# Create an alias for convenience
alias gcs='git -c core.hooksPath=/dev/null commit --no-verify'
```

### Why This Extra Step?

- **Belt and suspenders**: Multiple layers of protection are better than one
- **Covers edge cases**: Protects against scenarios where protection might be disabled
- **Good habit**: Useful even outside of Coi when reviewing AI-generated code

### Full Protection Command

Disable both hooks and git attribute filters:

```bash
git -c core.hooksPath=/dev/null -c core.attributesFile=/dev/null commit --no-verify -m "msg"

# As a shell function
safe_commit() {
    git -c core.hooksPath=/dev/null -c core.attributesFile=/dev/null commit --no-verify "$@"
}
```

## Attack Vectors Coi Protects Against

### Git Hooks Injection

**Risk**: AI modifies `.git/hooks/pre-commit` to execute malicious code on your next commit.

**Protection**: `.git/hooks` is mounted read-only by default.

### Git Config core.hooksPath Bypass

**Risk**: AI sets `core.hooksPath` in `.git/config` to point to a malicious hooks directory elsewhere in the workspace.

**Protection**: `.git/config` is mounted read-only by default.

### Husky Hooks Manipulation

**Risk**: AI modifies `.husky/pre-commit` or other husky hooks.

**Protection**: `.husky` directory is mounted read-only by default.

### VS Code Task Injection

**Risk**: AI creates/modifies `.vscode/tasks.json` with tasks that auto-execute when you open the project in VS Code.

**Protection**: `.vscode` directory is mounted read-only by default.

### VS Code Settings Injection

**Risk**: AI modifies `.vscode/settings.json` to inject malicious shell arguments via `terminal.integrated.shellArgs`.

**Protection**: `.vscode` directory is mounted read-only by default.

## Git Identity Guard

Containers set `git config --global user.useConfigOnly true` during setup, which forces git to refuse commits until `user.name` and `user.email` are explicitly configured. This prevents AI tools from accidentally committing as the container's default "code" user.

Coi then seeds a real identity up front: it reads the host's global `git config --global user.name` / `user.email` (never project-local config) and writes that identity into the container's global git config. On macOS, where coi runs inside a Colima/Lima/OrbStack VM, the host is your Mac: the identity comes from the Mac's gitconfig in the shared home, falling back to the VM's (see [macOS Setup Guide](macOS-Setup-Guide#git-identity-on-macos)). This is configurable via the `[git]` block — `name` / `email` pin an explicit container identity that overrides the host git config, and `seed_host_identity = false` disables the seeding (keeping only the fail-closed guard). All these keys are trusted-scope only — they are stripped from a project's `.coi/config.toml`, so an untrusted checkout cannot choose the commit author.

**Locking the identity (`readonly = true`).** The seeded identity lives in the container's writable `~/.gitconfig`, and a config file alone loses to three override paths: rewriting the file (`git config --global`), `git -c user.name=… commit` / `git commit --author=…`, and an agent exporting its own `GIT_AUTHOR_*`. So `readonly = true` locks the identity with three layers:

- **Read-only mount** — the identity is mounted read-only at `~/.gitconfig`, so `git config --global` fails (a rename over a mount point cannot replace it — which is how `git config`'s lock-file + rename write is blocked).
- **Pinned environment** — `GIT_AUTHOR_*`/`GIT_COMMITTER_*` are set as container-level env, which takes precedence over `user.*` config and so defeats `git -c user.*`.
- **Post-commit re-stamp** — a root-owned `post-commit` hook rewrites any commit whose author or committer name/email is not the locked identity, correcting `git commit --author=…` and agent-exported `GIT_*`. Being a post-commit hook (not a verify hook), it also survives `git commit --no-verify`.

Notes:

- It locks the whole global gitconfig, so any `git config --global …` fails; use per-repo `--local` config for other settings.
- Only takes effect with a resolvable identity (explicit `name`/`email`, or a seeded host identity). If it cannot be applied, the session fails closed rather than silently falling back to a writable identity.
- Trusted-scope only, like the rest of `[git]`; default `false`.
- **Residual gaps** (documented, accepted): a repo whose local config sets `core.hooksPath` (e.g. husky) replaces the global hooks dir, so the re-stamp does not run there; and an agent that exports `GIT_CONFIG_GLOBAL` bypasses the mounted gitconfig entirely (the env layer still forces the committer). Full enforcement against a deliberately adversarial agent is not achievable in-container.

When no identity was seeded (the host has none configured, or seeding is disabled), the sandbox context file (`~/SANDBOX_CONTEXT.md`) tells the AI tool to first check whether Coi already configured `user.name`/`user.email`, and only then fall back to a priority-ordered discovery sequence:

1. **SSH agent** - parse the username from the SSH greeting, look up via platform API
2. **GitHub CLI** - `gh api user` for name/email
3. **Git log** - reuse the most recent commit's author
4. **Ask the user** - if none of the above works

This ensures commits always carry the real developer's identity, not a fabricated one.

### Clean Commit Authorship (`strip_attribution`)

AI agents commonly auto-inject attribution into commit messages — a `Co-Authored-By: <tool bot>` trailer and/or a "Generated with …" footer. Git has no setting that forbids a trailer, and per-tool opt-outs are easy to miss, so Coi enforces clean authorship tool-agnostically (on by default, `[git] strip_attribution = false` to opt out):

- A global `commit-msg` hook (`core.hooksPath` → `/etc/coi/git-hooks`, root-owned so the sandboxed agent cannot rewrite its own policy) strips matching lines from every commit message, whichever tool made the commit. It strips, never rejects — an autonomous session cannot break over a cosmetic trailer — and then delegates to the repository's own hooks, so husky/lint pre-commit flows keep working (a repo hook's rejection still rejects).
- For Claude Code the policy is additionally enforced at the source: `"attribution": {"commit": "", "pr": ""}` and the older `"includeCoAuthoredBy": false` in the managed-settings tier that no in-session setting can override. So Claude also leaves its "Generated with Claude Code" line out of pull request descriptions.
- The default patterns cover Claude/Codex/Copilot/Gemini/aider/Cursor trailers, `[bot]`/noreply identities, and "Generated with/by" footers — a human `Co-Authored-By: Jane Doe <jane@corp.example>` is untouched. `strip_attribution_patterns` replaces the list wholesale (grep -E, matched per line).
- Trusted-scope only, in both directions: a cloned repo can neither re-enable attribution you strip nor choose arbitrary line-deletion patterns for your commit messages.

**Known limitations** (accepted and pinned by an integration test): a repo whose local git config sets `core.hooksPath` — husky writes `core.hooksPath = .husky` into `.git/config` — overrides the global hook (local beats global in git's config precedence), so the strip does not run in such repos; and `git commit --no-verify` skips `commit-msg` hooks entirely. Both cases are still covered for Claude Code by the managed-settings layer.

### Protected Branches (`protected_branches`)

By default the agent can't commit on, or push to, `main` or `master`: it works on a feature branch and opens a pull request, so its changes always get reviewed. Root-owned git hooks refuse commits on a protected branch, moving the branch to a commit the remote doesn't already have (cherry-pick, merge, rebase, reset, …), and pushes to it; `git pull` keeps working. Configure or disable the list with `[git] protected_branches` in your own config — a cloned repo can't change it. The hooks catch accidents, not a determined workaround (`--no-verify`, a repo-local hooks path, and a few git commands get around them), so keep server-side branch protection on as well. Details: [Configuration → Protected Branches](Configuration#protected-branches).

## Symlink Security

Coi rejects symlinked protected paths to prevent attacks where a symlink could trick Coi into mounting arbitrary host paths as read-only (or failing to protect the real path).

- Linked git worktrees (`.git` as a file pointing at git internals outside the workspace) are supported: Coi resolves the external gitdir and common dir, mounts the common dir so git works, and re-covers its auto-executing subpaths (`hooks`, `config`, `info/attributes`, `commondir`, `worktrees/*/config.worktree`, each existing `worktrees/*/commondir`, and, for each submodule git dir under `modules/**` and `worktrees/*/modules/**`, those same entries plus its own `config.worktree`) with the same read-only protection a normal repo's `.git` gets — synthesizing empty read-only placeholders for absent ones (for an absent `commondir`, a file with the content `./`, so it names the git dir itself), except in a submodule git dir, where Coi creates an absent entry only when its parent dir exists ([Submodules and Nested Repositories](#submodules-and-nested-repositories))
- A bidirectional-link guard rejects malicious `gitdir:` pointers (e.g. an untrusted repo pointing at `~/.ssh`): the external dir is mounted only if its `gitdir` back-pointer resolves to this workspace and it is a real object store; on any guard failure Coi fails closed (nothing mounted)
- When the workspace's own `.git` indirection still cannot be handled (e.g. the workspace's `.git` is a symlink, or a file because the workspace is itself a submodule checkout), Coi surfaces a setup warning instead of silently skipping git path protection, and continues protecting unrelated paths like `.vscode`
- Symlinked protected paths like `.vscode -> /etc/passwd` are rejected

## Permission Mode

By default, Coi bypasses the permission prompts of Claude Code, opencode, opencode2, codex and [goose](Supported-Tools#goose) so sessions run autonomously. For higher-security workflows, you can enable interactive mode so the tool asks before running commands:

```toml
# .coi/config.toml or ~/.coi/config.toml
[tool]
permission_mode = "interactive"
```

See the [Supported Tools](Supported-Tools#permission-mode) page for details on how each tool behaves in interactive mode, including what still runs without asking.

## SSH Agent and Environment Variable Forwarding

Coi provides opt-in mechanisms to selectively share host resources with containers:

- **SSH agent forwarding** (`[ssh] forward_agent = true`) - Bridges the host's SSH agent socket into the container. The container can use your SSH keys for git operations without the keys themselves being copied. Disabled by default. Trusted-scope only: ignored (with a warning) in a project config or project profile.
- **Environment variable forwarding** (`forward_env` in config) - Forwards specific host env vars by name. Values are read at session start and never stored in config. Trusted-scope only: ignored (with a warning) in a project config or project profile.

**Security considerations:**

- Only enable SSH agent forwarding when you need git-over-SSH inside the container
- Only forward the minimum set of environment variables needed (e.g., API keys for the AI tool)
- The AI tool and every process it starts can read forwarded env vars and the env vars that `[defaults.env_commands]` or profile `[env_commands]` set ([Configuration](Configuration#full-config-reference), [Profiles → Available Fields](Profiles#available-fields))
- The tool's config and credential files that Coi copies in are readable by the AI tool and every process it starts too (see [Limits and Non-Goals](Limits-and-Non-Goals#copied-tool-credentials-are-readable-by-the-agents-processes))

## Network Isolation

In addition to path protection, Coi provides [network isolation](Network-Isolation) to prevent data exfiltration:

- **Restricted mode** (default): Blocks access to private networks (RFC1918, 100.64.0.0/10) and the cloud metadata range (169.254.0.0/16) by default; settings change this (see [Restricted Mode](Network-Isolation#restricted-mode-default))
- **Allowlist mode**: Allows only specific domains, IP or CIDR entries, `[[network.hosts]]` hosts, and the gateway's DHCP and ping by default; settings change this (see [Allowlist Mode](Network-Isolation#allowlist-mode))
- **None mode**: Allowlist mode that opens nothing: no outbound network beyond the gateway's DHCP and ping (see [None Mode](Network-Isolation#none-mode))
- **Open mode**: No egress filtering except the cloud metadata endpoint, blocked by default. The block needs nftables plus passwordless sudo for `nft`; without them, open mode does not start unless `[network] block_metadata_endpoint = false` (see [Open Mode](Network-Isolation#open-mode)). Use only for trusted projects
- **Learn mode**: Runs as open mode and needs nftables plus passwordless sudo for `nft`. When `coi shell` returns or `coi run` finishes, it suggests an `allowed_domains` list for allowlist mode from the public destinations reached; review it before use (see [Learn Mode](Network-Isolation#learn-mode))

## Real-Time Security Monitoring

In addition to passive protections, Coi includes active [Security Monitoring](Security-Monitoring). It is off by default; once enabled, it:

- **Detects threats in real-time**: Reverse shells, credential scanning, data exfiltration
- **Responds automatically**: Pause or kill containers based on threat severity (with `auto_pause_on_high` and `auto_kill_on_critical` enabled, both on by default)
- **Keeps an audit log**: Threat events and periodic snapshots in JSON Lines format for post-session review; the nftables monitor records only the connections it flags (see [Audit Log](Audit-Log))

Enable monitoring in your own config (`~/.coi/config.toml` or the file `$COI_CONFIG` points at):

```toml
[monitoring]
enabled = true
```

A project's own `.coi/config.toml` or project profile can turn monitoring on but neither can turn it off or loosen its thresholds: coi ignores such values from them.

See the [Security Monitoring](Security-Monitoring) page for full details.

## Summary

Coi's defense-in-depth approach:

1. **Container isolation**: AI runs in an isolated Incus container
2. **Privileged container guard**: Coi refuses to start when `security.privileged=true` is detected - this setting silently defeats all container isolation (seccomp, AppArmor, UID mapping)
3. **Security posture verification**: `coi health` checks that seccomp and AppArmor are active and warns on custom overrides (`raw.seccomp`, `raw.apparmor`)
4. **Kernel version enforcement**: Warns on host kernels below 5.15 that may lack security features for safe container isolation
5. **Path protection**: Security-sensitive paths mounted read-only
6. **Host-side immutable protection**: Protected paths locked with `chattr +i` to prevent `unshare -m` + `umount` bypass
7. **Guest API disabled**: Incus guest API (`/dev/incus`) disabled to prevent host topology leaks
8. **Git identity guard**: `user.useConfigOnly=true` prevents commits without a real identity
9. **Credential isolation**: SSH keys and env vars (except `TERM`) stay out unless opted in; the AI tool and every process it starts can read the AI tool's copied credentials ([Limits and Non-Goals](Limits-and-Non-Goals#copied-tool-credentials-are-readable-by-the-agents-processes))
10. **Permission mode**: Optional human-in-the-loop approval for tool commands
11. **Network isolation**: Prevents unauthorized network access
12. **Security monitoring**: Optional (off by default) real-time threat detection and automated response
13. **Sandbox context**: AI tools know their constraints via `~/SANDBOX_CONTEXT.md`
14. **Safe commit practices**: Extra protection when committing changes

These layers work together to minimize the blast radius if an AI tool is compromised or generates malicious code.

## See Also

- [Security Monitoring](Security-Monitoring) - Real-time threat detection and automated response
- [Network Isolation](Network-Isolation) - Configuring container network restrictions
- [FAQ](FAQ) - Common security questions and comparisons with other tools
- [Configuration](Configuration) - Security-related configuration options
