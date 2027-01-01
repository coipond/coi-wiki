# macOS Setup Guide

Coi can run on macOS by using Incus inside a [Colima](https://github.com/abiosoft/colima), [Lima](https://github.com/lima-vm/lima), or [OrbStack](https://orbstack.dev) Linux VM. All three provide Linux VMs on macOS that can run Incus.

**Automatic Environment Detection**: Coi automatically detects when running inside a Colima, Lima, or OrbStack VM and adjusts its UID-mapping configuration accordingly. No UID-mapping configuration is needed in the normal case — including when your Mac user's UID is not 1000. The rare exception is a start that still fails on idmapped mounts after Coi's automatic `raw.idmap` fallback, or a workspace that mounts but stays unwritable; see [Manual Override](#manual-override).

## One-Command Install (`install-macos.sh`)

`install-macos.sh` sets up Coi in a Lima VM and installs a `coi` command on the Mac that runs Coi in the VM, in the current folder:

```bash
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install-macos.sh | bash
```

It needs macOS 13 or later, and [Homebrew](https://brew.sh) when Lima is not installed yet. It shows its plan and waits for RETURN (`--yes` skips this), then:

1. checks free disk space when it creates the VM, and installs Lima with Homebrew when it is missing,
2. creates (or reuses) a Lima VM named `coi`: Ubuntu 24.04, the Mac's CPU architecture, Apple's Virtualization.framework (`vz`), with your home folder (or `COI_VM_SHARE`) shared read-write at the same path over virtiofs,
3. runs the Linux `install.sh` inside the VM, unattended (it sets up a btrfs storage pool, see [Storage on Lima and Colima](#storage-on-lima-and-colima)),
4. restarts the VM once so the `incus-admin` group applies, and builds the Coi image,
5. installs the `coi` command on the Mac (in `/usr/local/bin` by default).

The full output goes to `~/Library/Logs/coi-install-macos.log`. Running the script again reuses the VM and updates Coi in it.

Your projects must be under the shared folder: from a folder outside it, the Mac's `coi` command stops with an error. The VM can read and write everything in the shared folder; it is not an extra security boundary, the container is, as on Linux.

When it creates the VM, the script does not start with less than 15 GiB free on the Mac (`COI_SKIP_DISK_CHECK=1` skips this check). While it runs, it stops the install and exits when the Mac drops below 2 GiB free, with `Error: Your Mac is almost out of disk space (<N> GiB free), so the install stopped before the VM's disk filled up and broke.` Free some space, then run the script again: it reuses the VM and picks up where it stopped. A VM it was still creating is deleted.

| Argument or option | Effect |
|---|---|
| `install` (default) | Set up or update |
| `status` | Show the VM and the `coi` command |
| `uninstall` | Delete the VM — with all Coi containers, images, and the VM's `~/.coi` (config, profiles, saved sessions) and any `~/.aws` made in it — and the `coi` command; files in your Mac home and Lima itself stay |
| `-y`, `--yes` | Do not stop to confirm the plan, e.g. `curl -fsSL <url> \| bash -s -- --yes` |
| `--skip-build` | Do not run `coi build` at the end |
| `-v`, `--verbose` | Show every command's output instead of spinners |
| `-h`, `--help` | List every option and variable |

`COI_VM_NAME` (default `coi`) names the VM that the script and the Mac's `coi` command use. These variables apply when the VM is created:

| Variable | Default |
|---|---|
| `COI_VM_CPUS` | half the Mac's CPUs, 2 to 8 |
| `COI_VM_MEMORY` | a quarter of the Mac's memory in GiB, 4 to 16 |
| `COI_VM_DISK` | 60 (GiB) |
| `COI_VM_SHARE` | your home folder |

`COI_VERSION` picks the Coi release installed in the VM (default: the latest), `COI_BIN_DIR` where the Mac's `coi` command goes, and `COI_LOG_FILE` the log file.

> **Note: Coi's own files live in the VM.** The Mac's `coi` command runs Coi inside the VM, so Coi's user config is `~/.coi/config.toml` in the VM, not the one in your Mac home, and it saves sessions under `~/.coi/sessions-*` there. To edit the config, open a shell in the VM: `limactl shell coi` (the default VM name; `COI_VM_NAME` changes it), `colima ssh` (Colima), or `orb shell -m coi-vm` (OrbStack).

To set up the VM by hand instead, see [Setup Instructions](#setup-instructions) (Colima) or [OrbStack](#orbstack).

## How It Works

Coi makes workspace ownership come out right on a Mac VM automatically. Three checks decide the UID mapping — before a container's first start, and again when a stopped persistent container is started again (a `raw.idmap` the container already carries wins over the checks) — in the order below; the first one that matches wins. If none matches, Coi uses Incus's idmapped (`shift=true`) mounts, or a `raw.idmap` mapping when `[incus] disable_shift = true` is set (see [Manual Override](#manual-override)). A `raw.idmap` fallback underneath recovers a start that still fails on idmapped mounts:

1. **Mismatched UIDs are remapped automatically** - When the VM-side user's UID differs from the container's `code` user (e.g. your Mac's primary user is UID 501), Coi applies a `raw.idmap` mapping at container creation, before first boot — so workspace files stay writable on both sides with no config. This wins on every VM, Colima/Lima included.
2. **VM detection (Colima/Lima)** - When the UIDs match and Coi detects a Colima/Lima guest (virtiofs mounts in `/proc/mounts`, the `lima` user), that VM maps UIDs at the VM level itself, so Coi disables shifting and lets the VM's own mapping stand — no `raw.idmap`.
3. **The filesystem check** - When the UIDs match and no Colima/Lima guest is detected, Coi `statfs`'s the host source of every disk device it will mount — the workspace, any configured `[[mounts]]` entries, and a git worktree's external git dir. A source on a FUSE-family filesystem (what OrbStack's macOS share reports) or 9p (Lima's `mountType: 9p`) cannot be relied on for Incus's idmapped (`shift=true`) mounts, so Coi skips shift for that container and applies a `raw.idmap` UID mapping instead — decided before first boot, no error, no config. One such source decides for the whole container. A path that does not exist yet is judged by its nearest existing ancestor (that is the filesystem it would be created on).
4. **The `raw.idmap` fallback** - If a container start still fails with `idmapping abilities are required but aren't supported on system` (a kernel/filesystem that cannot do idmapped mounts and that the checks above did not catch), Coi converts the container to `raw.idmap` and retries automatically — on every start path, including reused persistent containers.

> **Note:** UID mapping on these VMs does not need `[incus] code_uid = <your uid>` — the automatic mapping covers it.
>
> CI verifies this environment shape: every PR runs a lima-smoke lane (Coi inside a Lima VM, virtiofs mount, non-1000 guest UID).

## Network Mode on macOS

Network isolation modes (`restricted`, `allowlist`, `none`) work inside Colima/Lima/OrbStack VMs: they are enforced with nftables, and `nft` is a standard Incus dependency on common VM images — no extra setup. Verified on an OrbStack Ubuntu 24.04 VM with Incus from the Zabbly repo: `restricted` mode blocks private networks while still allowing internet out.

> Prefer keeping `restricted` (the safer default) unless it demonstrably fails on your image.

To confirm enforcement works on your VM image (kernel netfilter modules can vary by base image):

```bash
coi health   # the "Network restriction" check must pass
```

If — and only if — that check fails on your image, fall back to open mode. Without working nftables, open mode also needs `[network] block_metadata_endpoint = false`, which lets the container reach the cloud metadata range 169.254.0.0/16 (see [Open Mode](Network-Isolation#open-mode)):

```toml
# ~/.coi/config.toml (inside the VM)
[network]
mode = "open"
block_metadata_endpoint = false
```

## AWS Bedrock on macOS

This guide uses IAM Identity Center (SSO): you sign in with the AWS CLI **inside the VM**, which saves credentials in the VM's `~/.aws`, and you mount that folder into the container so Claude Code can use it. To use a Bedrock API key instead of SSO credentials — `AWS_BEARER_TOKEN_BEDROCK`, which needs no `~/.aws` — see [Configuration](Configuration#full-config-reference).

### Set It Up

1. Turn on Bedrock for Claude Code in its `settings.json`. Coi copies one `settings.json` into the container — pick the right one:

   - Your Mac home is shared into the VM (the default) and the VM's `~/.claude` holds none of Claude's config files (`.credentials.json`, `config.yml`, `settings.json`, `CLAUDE.md`): edit your Mac's `~/.claude/settings.json`. Don't create the file in the VM instead — that makes Coi use the VM's Claude config and stop copying your Mac's other Claude settings and `~/.claude.json`.
   - Otherwise: edit the VM's `~/.claude/settings.json`.

   Add an `env` block with `CLAUDE_CODE_USE_BEDROCK` and `AWS_REGION`:

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-west-2"
     }
   }
   ```

2. Open a shell in the VM (the commands are in [One-Command Install](#one-command-install-install-macossh)). Install the AWS CLI if it is not there ([install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)), then create an SSO profile and sign in. Pass `--use-device-code` to both commands (the VM has no browser), and name the profile `default` when the wizard asks, so the credentials work without a `--profile` option:

   ```bash
   aws configure sso --use-device-code
   aws sso login --use-device-code
   ```

   `aws configure sso` creates the profile and signs you in; `aws sso login` refreshes that sign-in when it expires.

   In a VM Coi detects as Lima or Colima, `aws sso login` can leave the SSO cache files readable only by you, and Coi's [Bedrock check](#cois-bedrock-check) then stops `coi shell`. Make them readable by group or others:

   ```bash
   chmod 644 ~/.aws/sso/cache/*.json
   ```

3. Mount the VM's `~/.aws` into the container. In the VM's `~/.coi/config.toml` (`~` is the VM home):

   ```toml
   # ~/.coi/config.toml (inside the VM)
   [[mounts.default]]
   host = "~/.aws"
   container = "/home/code/.aws"
   ```

4. Start a session:

   ```bash
   coi shell
   ```

   If a persistent container already exists for this workspace, recreate it: a plain `coi shell` reuses it and does not pick up the new mount (see [Mounting Additional Files](Configuration#mounting-additional-files)).

### Coi's Bedrock Check

Separately from the setup above, Coi runs its own Bedrock check that can stop `coi shell` with an error. It runs when the `settings.json` Coi reads (the same file step 1 edits) turns Bedrock on: its `env` block sets `CLAUDE_CODE_USE_BEDROCK` to `1`, `true`, `yes` or `on` (any case), or `anthropic.apiProvider` is `"bedrock"`. Only that file turns the check on — the same variable in Coi's own config does not. So the setup above triggers the check wherever Coi detects a Lima or Colima VM (not OrbStack). It runs before the container starts and only on `coi shell` (not `coi run`).

A sign-in that needs no `~/.aws` skips the check. It skips when any of these is set:

- a Bedrock API key (`AWS_BEARER_TOKEN_BEDROCK`),
- an access key pair (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, both),
- a gateway that signs requests (`CLAUDE_CODE_SKIP_BEDROCK_AUTH` set to one of the same on values), or
- an `awsCredentialExport` command.

The first three count from the settings `env` or from Coi's config — `[defaults.environment]`, `forward_env` (only when set where Coi starts), or `[defaults.env_commands]`, where a name alone counts because the check never runs the command. `awsCredentialExport` counts only as a top-level key of `settings.json`, not from Coi's config. For the gateway flag, the settings `env` value decides when it is set; otherwise an `env_commands` name counts as on; otherwise the config value decides.

Otherwise the check runs inside the VM as the VM user and refuses to start unless:

- the `aws` command is installed in the VM,
- `~/.aws` exists in the VM user's home (the Mac's `/Users/<you>/.aws` does not count),
- every `.json` file in the VM's `~/.aws/sso/cache` is readable by group or others (step 2 shows the `chmod` fix),
- `aws sts get-caller-identity` succeeds in the VM, and
- the host path of a configured `[[mounts]]` or `[[credentials]]` entry contains `.aws`.

The `aws sts get-caller-identity` test uses the `AWS_PROFILE` from the settings `env`. If that is unset and `[defaults.env_commands]` names `AWS_PROFILE`, the check cannot know the value the command mints and skips this test — even when `[defaults.environment]` or `forward_env` also set it — while the other requirements still apply. Otherwise it uses the `[defaults.environment]` or `forward_env` value, or, when none is set, the environment Coi starts with (its `AWS_PROFILE` or credentials, else the `default` profile).

If `.aws` exists in both the VM home and the Mac home, Coi only warns that the two can drift out of sync. The warning names both paths, recommends the VM path (`<VM home>/.aws`), and tells you to run `aws sso login` inside the VM. It appears only when the VM home is under `/home/lima`.

## Claude Auth on macOS (Keychain)

If `coi shell` drops you into a brand-new Claude Code session — the theme/onboarding prompt and a login flow — even though you are already signed in on your Mac, this is expected and fixable. Two things combine on macOS:

1. **coi runs inside the Linux VM.** `coi` is installed and runs inside the Colima/Lima/OrbStack guest, so from its point of view "home" is the VM's home (e.g. `/home/lima`), not your Mac home. Your Mac home is shared into the VM under `/Users`. coi automatically reads your tool config from the shared Mac home (`/Users/<you>/.claude`) when the VM home has none — so settings and the `~/.claude.json` onboarding state come across on their own.

2. **The login token is in the macOS Keychain, not a file.** Claude Code on macOS stores its OAuth token in the login Keychain (item `Claude Code-credentials`), not in `~/.claude/.credentials.json` (the Linux location coi seeds from). coi runs in the Linux VM and cannot read the Mac Keychain, so there is no credential file to bring across — hence the login flow.

When coi detects this situation it prints a hint with the exact command. To fix it, materialize the token into a file on your Mac, then start coi again:

```bash
# Run these on the Mac (Terminal.app), NOT inside Colima/Lima.
# Confirm the Keychain item exists (name can vary by Claude Code version):
security find-generic-password -s "Claude Code-credentials"
# If the name differs: security dump-keychain | grep -i claude

# Write it to the file coi seeds from:
security find-generic-password -s "Claude Code-credentials" -w > ~/.claude/.credentials.json
head -c1 ~/.claude/.credentials.json   # sanity: should print "{"
```

Then run `coi shell` again. coi picks up `~/.claude/.credentials.json` (plus your settings and `~/.claude.json`) from the shared Mac home and you land in an authenticated session.

A reused persistent container is the exception: the launch that showed the login flow already left Claude's config files in it (coi writes `settings.json` even without a login). Once the container has any of Claude's config files, a plain `coi shell` copies none of its host config or credential files; a host login added later reaches the container through `coi shell --resume`, which needs a saved Claude session.

> The token refreshes periodically, so if you get logged out again, re-run the `security … > ~/.claude/.credentials.json` command. In a reused persistent container, `coi shell --resume` copies the new file in; it needs a saved Claude session.

### Alternative: Long-Lived Token (`claude setup-token`)

To keep using your Pro/Max subscription without re-exporting the Keychain token when it refreshes, create a long-lived token once and forward it:

```bash
# On the Mac:
claude setup-token          # prints a long-lived OAuth token
export CLAUDE_CODE_OAUTH_TOKEN=…
```

```toml
# ~/.coi/config.toml (inside the VM)
[defaults]
forward_env = ["CLAUDE_CODE_OAUTH_TOKEN"]
```

Make sure the variable is set in the shell that starts coi (inside the VM). When `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` is set, forwarded, or set in `[defaults.environment]`, coi does not show the Keychain hint.

### Alternative: Use an API Key

If you would rather not touch the Keychain, forward an API key instead — this sidesteps OAuth entirely:

```toml
# ~/.coi/config.toml (inside the VM)
[defaults]
forward_env = ["ANTHROPIC_API_KEY"]
```

Then `export ANTHROPIC_API_KEY=…` on the Mac (or inside the VM) before starting coi. API-key usage bills separately from a Pro/Max subscription, so subscription users usually prefer the Keychain or long-lived token approach above.

### Custom Layouts / Whole-`/Users` Shares

If the automatic shared-home pickup does not fire (e.g. a custom mount that shares all of `/Users`, or a non-standard home path), point coi at the file explicitly with a credential entry:

```toml
# ~/.coi/config.toml (inside the VM)
[[credentials]]
host = "/Users/<you>/.claude/.credentials.json"
container = "/home/code/.claude/.credentials.json"
mode = "0600"

[[credentials]]
host = "/Users/<you>/.claude.json"
container = "/home/code/.claude.json"
```

A `coi shell` that creates a container copies these entries in, and so does `coi shell --resume` (which needs a saved Claude session). A plain `coi shell` that reuses a container copies none of them, so a credential you add to the config after the container exists does not reach it on the next plain `coi shell`.

## Git Identity on macOS

Coi seeds the container's git `user.name` / `user.email` from your host git config. Inside a Colima/Lima/OrbStack VM, "host" means your **Mac**: coi reads `~/.gitconfig` and `~/.config/git/config` from the shared Mac home (including files pulled in with `include.path`), not the VM's own gitconfig. If the Mac config has no complete identity, coi falls back to the VM's global git config. Name and email always come from the same source.

On a Mac with several users whose homes are all shared into the VM, coi only uses your own home (the VM user mirrors your Mac username) and never guesses. `[git] name` / `email` and `seed_host_identity = false` work as on Linux — see [Configuration](Configuration).

## Setup Instructions

> **Note: Ubuntu Template Assumed**
> The commands below use `apt` and assume the default Colima/Lima Ubuntu template. If you started Colima with a different distro (e.g., `colima start --image debian`), substitute your distro's package manager. The Ubuntu template is recommended for Coi — it is the most tested and matches the base image Coi builds on.

The Colima setup below and the [OrbStack](#orbstack) setup both add your VM user to the `incus-admin` group. The group is root-equivalent on the machine that runs Incus, here the VM; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group).

```bash
# Install Colima (example)
brew install colima

# Start Colima with the Ubuntu template (default) and sufficient resources
colima start --cpu 4 --memory 8 --disk 50

# SSH into the VM
colima ssh

# Inside the VM, install Incus from the Zabbly repository
# (Ubuntu 24.04 LTS and 26.04 LTS ship Incus 6.0.x: Coi accepts 6.0, but
#  7.6+ is recommended for security fixes; follow the repo setup at
#  https://github.com/zabbly/incus, then:)
sudo apt update && sudo apt install -y incus
sudo incus admin init --auto
sudo usermod -aG incus-admin $USER
newgrp incus-admin

# Install Coi
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash

# Build image and start a session
coi build
coi shell
```

### Storage on Lima and Colima

In a Lima or Colima VM that shares folders over virtiofs (the installer checks `/proc/mounts`), Coi's installer sets up a btrfs storage pool instead of ZFS: ZFS's cache can take up to half of the VM's memory. `install-macos.sh` creates such a VM.

## OrbStack

[OrbStack](https://orbstack.dev) is a popular fast alternative to Colima/Lima and is fully supported. Create an Ubuntu machine, install Incus in it, and run Coi inside — your macOS files are available in the machine under `/mnt/mac`.

```bash
# On the Mac
brew install orbstack
orb create ubuntu:24.04 coi-vm
orb shell -m coi-vm     # or: ssh coi-vm@orb

# Inside the machine, install Incus from the Zabbly repository
# (follow https://github.com/zabbly/incus, then:)
sudo apt update && sudo apt install -y incus
sudo incus admin init --auto
sudo usermod -aG incus-admin $USER
newgrp incus-admin

# Install Coi, build the image, start a session
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash
coi build
coi shell
```

### How Coi Handles OrbStack's macOS Share

Unlike Colima/Lima, OrbStack's VM does not map UIDs at the VM level, and its macOS share (a FUSE filesystem — `fuseblk`) cannot be relied on for Incus's idmapped (`shift=true`) mounts. Without Coi's check, asking for a shift mount on the share ends in one of two ways:

- The container start fails outright.
- The share accepts the shift mount but maps ownership wrongly — the container starts clean and every write into `/workspace` fails with `Permission denied`, with nothing explaining why (upstream report: [orbstack/orbstack#2530 (comment)](https://github.com/orbstack/orbstack/issues/2530#issuecomment-5185864125)).

Coi handles either case automatically: it detects the FUSE-backed source before start and uses a `raw.idmap` UID mapping instead of shift — for the workspace, any `[[mounts]]` entries from the share, and a git worktree whose main repository lives on the share. No `disable_shift` configuration is needed (it is available as a manual override). A persistent container started again after a stop is re-checked: the mapping is re-decided, and when the new decision is `raw.idmap`, creation-time shift devices are converted.

### Storage on OrbStack

The OrbStack VM kernel has no ZFS tooling, so Coi's installer sets up a btrfs storage pool instead (still copy-on-write, still fast). A pool created another way (e.g. by a plain `incus admin init`) may be on the slow `dir` driver — every session then re-unpacks the whole container image (~5-6s per unpacked GB). `coi health` warns about this; the fix is recreating the pool with btrfs (re-running `install.sh` sets one up when it can).

### Keep Your Workspace Where You Like

Both locations work: a workspace on the guest's own disk (fastest) or on the macOS share under `/mnt/mac` (convenient for editing from the Mac side). Coi decides the right UID mapping per container based on where the workspace and mounts actually live.

## Manual Override

Rarely needed: the checks in [How It Works](#how-it-works) cover the OrbStack/Colima/Lima shares, and even when they miss, a start failing on idmapped mounts auto-recovers via the `raw.idmap` fallback. Keep it for a source the checks clear but that still cannot do idmapped mounts — symptoms are the start error `idmapping abilities are required but aren't supported on system` without recovery, or a workspace that mounts but is unwritable:

```toml
# ~/.coi/config.toml (inside the VM)
[incus]
disable_shift = true
```

## See Also

- [Linux Setup Guide](Linux-Setup-Guide) - Linux-specific installation
- [Configuration](Configuration) - Post-install configuration reference
- [Network Isolation](Network-Isolation) - Network mode limitations on macOS
