# Limits and Non-Goals

Coi isolates an AI coding agent from your host. Inside that boundary, the agent can still act, and an allowed action is a real action. This page lists what Coi does not protect with its default settings, and what it does not try to do at all. Use it to decide whether Coi alone is enough for your threat model.

For the shared-kernel risk, see [Threat Model: Containment Limits](Threat-Model-Containment-Limits). For prompt injection, API key misuse, insecure code and workspace reads, see [What Coi Does Not Protect Against](Architecture-and-Security-Model#what-coi-does-not-protect-against).

## Non-Goals

Coi does not try to:

- **Prevent prompt injection.** Coi limits what a tricked agent can do; it cannot tell that an instruction is malicious ([Architecture and Security Model](Architecture-and-Security-Model#what-coi-does-not-protect-against)).
- **Resist kernel exploits.** `reduce_kernel_surface` shrinks the reachable kernel surface, but a kernel 0-day still defeats containment ([Threat Model: Containment Limits](Threat-Model-Containment-Limits#what-reduce_kernel_surface-does--and-does-not)).

## Allowed Actions Can Still Cause Harm

### Writes to the Workspace Are Real

The workspace is mounted read-write. Coi mounts read-only the paths it finds at session start in `protected_paths` and `additional_protected_paths`, the entries it discovers in submodule and nested git dirs ([Submodules and Nested Repositories](Security-Best-Practices#submodules-and-nested-repositories)), each linked worktree's `.git/worktrees/<name>/config.worktree` and existing `commondir`, and every `secret_paths` match it can mask. An absent path Coi does not create and a symlinked protected path stay writable, as does a `secret_paths` match that is missing or resolves outside the workspace ([How It Works](Security-Best-Practices#how-it-works)). The agent can change or delete every other file, and the change lands on your host.

Files that host tools run on their own are not protected unless `protected_paths`, `additional_protected_paths`, a `secret_paths` mask or the git-dir discovery at launch cover them. Example: `.envrc`. The host tool configs in the default `protected_paths`, such as `.pre-commit-config.yaml`, are protected only when they exist at session start: the agent can create an absent one. To protect more paths, see [Configuring Protected Paths](Security-Best-Practices#configuring-protected-paths).

### An Allowed Destination Can Receive Anything the Agent Can Read

In `restricted` mode (the default), Coi blocks private networks and metadata endpoints and accepts all other traffic unless `dns_servers` or `allowed_ports` limit it. Any public host can receive any file or credential the agent can read. Only `allowlist` and `none` modes limit which hosts the agent can reach. See [Restricted Mode](Network-Isolation#restricted-mode-default), which also lists the settings that change these blocks.

### DNS Still Resolves in `restricted` Mode

`dns_servers` pins off-box DNS to the listed resolvers. It does not filter queries to the bridge's own resolver, so a lookup through the normal container DNS still works. Only `allowlist` and `none` modes block all DNS. See [DNS Resolver Pinning](Network-Isolation#dns-resolver-pinning-dns_servers).

## Protections Coi Does Not Provide by Default

### Copied Tool Credentials Are Readable by the Agent's Processes

Coi does not pass host environment variables into the container (except `TERM`) unless you list them in `forward_env`. But it copies in the credential files of the AI tool the session runs, if they exist on the host (for Claude Code, `~/.claude/.credentials.json`; a plain `coi shell` that reuses a container copies them only while the container has none of the tool's config files yet), and gives them to the user the AI tool runs as (`code` by default, set by `[incus] code_user`; root on an image without that user). The agent, and every command it starts, runs as that user. By default, the `code` user also has passwordless sudo for all commands in the Coi image; the built-in [`hardened` profile](Profiles#built-in-hardened-profile-safe-open-for-untrusted-repos) and `[security] passwordless_sudo = false` remove it. Either way, any process the agent starts can read these credentials, and the same applies to every `forward_env`, `[[credentials]]`, `[defaults.environment]` and profile `[environment]` value, and to the env vars that `[defaults.env_commands]` and profile `[env_commands]` set from host command output.

### Permission Prompts Are Bypassed

The AI tool runs with its permission prompts bypassed by default (`permission_mode = "bypass"`; for Claude Code, `--permission-mode bypassPermissions`). Nobody approves a command before it runs. To approve commands yourself, set `permission_mode = "interactive"` ([Permission Mode](Supported-Tools#permission-mode)). This works for Claude Code, opencode, opencode2, Codex CLI and [goose](Supported-Tools#goose); pi and omp ignore the setting, and a declared tool does not receive it in `coi shell`. The built-in `hardened` profile does not change this setting.

### Monitoring Is Off by Default and Only Matches Patterns

`[monitoring] enabled` is `false` by default, so a default session has no threat detection. When you turn it on, it matches process command lines, file activity and network patterns against known attack shapes. A payload that does not match a pattern is not detected. See [Security Monitoring](Security-Monitoring).

## Checklist

Before you trust Coi with a repository you did not write:

- Use `allowlist` mode, or at least set `allowed_ports`, if the agent must not reach arbitrary hosts.
- Turn on `[monitoring]` (and `[monitoring.nft]` for network detection).
- Assume the tool credentials in the container can leak. Use a short-lived or scoped token where the provider supports it, and a credential you can revoke.
- Add the workspace files your host tools run to `additional_protected_paths`.
- Review workspace changes before you run them on the host.
- If you watch the session and your tool supports it, set `permission_mode = "interactive"` to approve each command. This helps only if you read each command: a command that looks routine is easy to approve.
- For an adversarial agent, put a VM or a dedicated host under Coi ([When a Container Is Not Enough](Threat-Model-Containment-Limits#when-a-container-is-not-enough)).

## See Also

- [Threat Model: Containment Limits](Threat-Model-Containment-Limits) - The shared-kernel residual risk
- [Architecture and Security Model](Architecture-and-Security-Model) - How the isolation layers fit together
- [Network Isolation](Network-Isolation) - `restricted`, `allowlist`, `none`, `open` and `learn` modes, `dns_servers`, `allowed_ports`
- [Security Monitoring](Security-Monitoring) - What monitoring detects and how it responds
- [Security Best Practices](Security-Best-Practices) - Protected paths and safe commit practices
- [Profiles](Profiles) - The built-in `hardened` profile
