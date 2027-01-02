# Image Management

Advanced image operations for creating and managing custom Coi images.

## List Images

```bash
# List Coi images (the text output reports only coi-default)
coi image list

# List all local images
coi image list --all

# Filter by prefix
coi image list --prefix claudeyard-

# JSON output
coi image list --format json
coi image list --json          # shorthand for --format json
```

In text mode, `coi image list` without `--all` or `--prefix` lists only `coi-default`: custom images appear only with `--all` or a matching `--prefix`.

`--format json` (or `--json`) prints an indented JSON array of objects with `fingerprint` (string), `aliases` (array of alias names), `size` (bytes) and `created_at` (RFC 3339 string). JSON mode lists every local image that has at least one alias, not only Coi images; `--prefix` keeps only the aliases starting with it and drops images left with no matching alias. With no matching image the output is `null`. `--all` has no effect in JSON mode.

## Show Image Details

`coi image info <alias>` prints what `incus image info` reports for that image alias:

```bash
# Show details of one image
coi image info coi-default
```

## Publish Containers as Images

Convert a container into a reusable image. After a successful publish, Coi deletes the source container.

```bash
# Publish container as image
coi image publish my-container my-custom-image

# With description
coi image publish my-container my-custom-image --description "Custom build with Python 3.11"

# Skip compression for faster publishing
coi image publish my-container my-custom-image --compression none

# Create image from container with installed tools
coi image publish coi-abc12345-1 coi-rust --description "Coi with Rust toolchain"
```

A running container is stopped first. A container Incus would delete on stop (`coi run` without persistent, or `coi container launch --ephemeral`) is kept through that stop, published, and deleted after the publish; a `coi run` still using it ends without deleting it. If the publish fails, the container stays, stopped, no longer ephemeral and marked persistent, and the error names it. If only the delete after the publish fails, the image exists and the error says the container was not deleted; a container a new session has started again by then is not deleted either. A delete-protected container is never deleted: the image is created and the command ends with an error.

> **Warning:** A published image is the container's whole filesystem as it is, so it carries every login the container holds: tool credential files and `[[credentials]]` files Coi copied into it (when that happens: [Architecture and Security Model - Credential Handling](Architecture-and-Security-Model#credential-handling)), and any login made inside it. Everyone who can use the image can read them. A `[container.build]` build copies no host credentials or logins, so prefer a build script for images you share (see [Team Images](#team-images)). A `base` image that itself holds logins still passes them on.

## Delete Images

```bash
# Delete specific image
coi image delete my-custom-image

# Delete old image
coi image delete my-old-image
```

`coi image delete` removes the whole image the alias points to, not only the alias: the image's other aliases go with it.

## Check Image Existence

```bash
# Check if image exists
coi image exists coi-default

# Use in scripts
if coi image exists my-custom-image; then
  echo "Image exists"
fi
```

## Clean Up Old Versions

```bash
# Keep only 3 most recent versions, delete older ones
coi image cleanup claudeyard-node-42- --keep 3

# Clean up all old images (keep latest only)
coi image cleanup my-project- --keep 1
```

Cleanup orders versions by a `-YYYYMMDD-HHMMSS` suffix on the alias (e.g. `myproject-20260526-143022`); aliases without it are ordered alphabetically, so "most recent" is only reliable with timestamped names. The prefix is a plain string match on the alias, so `node-` also matches `node-lts-20260201-000000`, and `--keep` counts the images the prefix matches, not the aliases. Cleanup deletes an old version by fingerprint, so the image goes with all its aliases, including an alias outside the prefix; the `Deleted` output lists only the aliases that match the prefix.

## Creating Custom Images

### Workflow 1: Install Tools in Container

```bash
# Start a persistent session ([container] persistent = true in your
# project config or profile — there is no --persistent flag)
coi shell

# Inside container: install your tools
sudo apt update
sudo apt install -y rust-all python3.11 golang
cargo install ripgrep
exit

# exit leaves the container running; coi image publish stops a running
# container automatically before publishing, so stopping it first is optional
coi container stop coi-abc12345-1

# Publish the container as an image (this deletes the container)
coi image publish coi-abc12345-1 coi-dev-full
```

Then select the custom image in config (or a profile):

```toml
# ./.coi/config.toml
[container]
image = "coi-dev-full"
```

### Workflow 2: Profile with Build Script

Create a profile directory, then declare the image and a `[container.build]` section in its config:

```bash
coi profile create my-custom
coi profile edit my-custom
```

Edit `~/.coi/profiles/my-custom/config.toml`:

```toml
[container]
image = "my-custom-image"

[container.build]
base = "coi-default"
script = "build.sh"    # resolved relative to this config.toml
```

Create `~/.coi/profiles/my-custom/build.sh`:

```bash
#!/bin/bash
apt update
apt install -y your-tools
pip install your-packages
```

> **Note:** Coi pushes only the script file into the build container, as `/tmp/build.sh`, and runs it as root. Other files in the profile directory (helper scripts, data, version lists) are not copied, so a script that sources or reads them fails. The script also gets no environment from coi: variables such as `COI_APT_MIRROR` are not forwarded to it. Keep the script self-contained: embed the data in it, or generate one bundled script before you run `coi build`.

Build and use:

```bash
coi build --profile my-custom
coi shell --profile my-custom
```

`coi build` builds the image named by your resolved `[container] image` — the top-level `[container]` with the selected profile applied, the same resolution `coi shell` and `coi run` use. When that image is unset or `coi-default`, coi builds `coi-default` from that resolved config. For `coi-default`, the profile's `[container.build]` merges field by field over the top-level one, so a profile that sets only some of `agents`, `base`, `compression` and `cloud_init` inherits the rest from the top level. A custom image is built from one `[container.build]` only. With `--profile`, the source is the profile's own section — including what it gets through `inherits` — and it must have a `script` or `commands` (a `base` alone does not count). With no profile selected, the source is the `[container.build]` of the top-level and project config files, the project overriding the top level field by field. Even when a trusted `~/.coi/profiles/default` exists, it does not change that. For a custom image, a bare `coi build` reads the project config of the current directory only, prints `Building image '<image>' from the top-level or project config (base: <base>)...`, and fails when that source has no `script` or `commands`: `no [container.build] section in the top-level or project config — add a build script or commands there`. With no `--profile`, the [`[defaults] profile`](Profiles#selecting-the-profile-a-bare-coi-uses-defaults-profile) applies only when the image it resolves to is unset or `coi-default`; otherwise the build uses the top-level config. A bare `coi build`, and `coi build --all`, fail on an unknown `[defaults] profile`; `coi build --profile <name>` without `--all` does not read it.

To build the images of all profiles at once, run `coi build --all` (`-a`). It ignores `--profile` and starts from the same profile a bare `coi build` uses, then takes the `default` profile, then the other profiles in alphabetical order. A profile qualifies if the image it resolves to (the rule above) is unset or `coi-default`, or if its own `[container.build]` has a `script` or `commands`; other profiles are skipped. The `default` profile has one exception: when the image it resolves to is the custom image set in the config, its build comes from the config's own `[container.build]` — not from the profile's own section, even when a trusted `~/.coi/profiles/default` exists. When the config has no `script` or `commands`, the `default` row is skipped; another profile that maps to that image can still build it from its own section. A `default` profile that sets another image builds it from its own section, like any other profile. It sees the profiles in `~/.coi/profiles/`, in `.coi/profiles/` of the current directory, and in `profiles/` next to the `$COI_CONFIG` file, if set. A current-directory `.coi` owned by neither the current user nor root is skipped, so its profiles are not built — unless `$COI_CONFIG` names a file directly inside it (see [Configuration - Per-Repository Configuration](Configuration#per-repository-configuration)). Each image alias is built once, by the first qualifying profile that maps to it: `coi-default` from the resolved config, a custom image from the profile's own `[container.build]`, or the config's own image from the config's `[container.build]` when the `default` row takes it. A later qualifying profile for an already-built alias is skipped; if it is one of your own profiles that sets a `[container.build]` and the build it resolves to differs from the one used, coi warns: `Warning: profile '<name>' sets [container.build] for image '<image>', but '<image>' is built once, from profile '<source>'; set [container] image in '<name>' to build it separately`. An image that already exists is skipped unless you add `--force`; `--force` rebuilds each alias once.

## Use Cases

### Team Images

An image lives in the Incus store of the machine that built it, so committing only `image = "team-dev-2024"` does not hand the image to your teammates. Commit the build instead: the config that names the image and a build script that creates it.

```toml
# ./.coi/config.toml (committed to the repo)
[container]
image = "team-dev-2024"

[container.build]
base = "coi-default"   # set here, so a member's own [container.build] base does not apply
script = "build.sh"    # resolved to ./.coi/build.sh, relative to the config file
```

Commit the script the config names, `./.coi/build.sh`:

```bash
#!/bin/bash
apt-get update
apt-get install -y redis-server
```

Each teammate builds the image on their own machine. On a fresh machine, build the base image first: the team build starts from `coi-default` and does not build it for you. Run it from your home directory, or any directory without its own `.coi/config.toml`:

```bash
coi build
```

That builds `coi-default` unless your user config (`~/.coi/config.toml`) sets another image. If it does, comment out its `image` line and any `[container.build] base` meant for that custom image, run this build, then restore them. A file named by `$COI_CONFIG` overrides the project config, so if you use one, unset the variable for this project (see [Configuration Hierarchy](Configuration#configuration-hierarchy)). Then build the team image from the project directory:

```bash
coi build
```

In the project directory, a bare `coi build` builds the image named by the project config, from its `[container.build]` (the full rules and the build-script limits: [Workflow 2: Profile with Build Script](#workflow-2-profile-with-build-script)).

A teammate who runs `coi shell` or `coi run` before building gets the build from the prompt: an interactive terminal asks `Image 'team-dev-2024' not found. Build it now?` and answering `y` builds the committed image when no profile is selected (with a selected profile, the build comes from the profile's own `[container.build]`: [Build Configuration in Project Config](#build-configuration-in-project-config)). Without a terminal the command fails and names the `coi build` command to run.

A build skips an image that already exists. After you change `build.sh`, teammates rebuild with `coi build --force`; or commit a new image name (`team-dev-2025`) so everyone builds the new one. A persistent container keeps the image it was created from until you recreate it; the recreate steps, including a delete-protected container, are under [No snapd in the Image](#no-snapd-in-the-image).

### Project-Specific Images

```bash
# Create image per project with dependencies pre-installed
coi image publish project-container myapp-v1.0
```

### Version Management

```bash
# Keep multiple versions
coi image publish coi-abc12345-1 myproject-20260101-120000
# Publish deleted the container: run coi shell again, update the new
# container, then publish the next version
coi image publish coi-abc12345-1 myproject-20260201-120000

# Clean up old versions, keep last 3
coi image cleanup myproject- --keep 3
```

Give every version you prune with `cleanup` a timestamp suffix: `cleanup` reliably orders by time only when all names under the prefix carry the suffix, so `myproject-v1.10` sorts before `myproject-v1.8`, and a new `myproject-20260101-120000` sorts before old `myproject-v1.7` images and is deleted first (see [Clean Up Old Versions](#clean-up-old-versions)).

## Image Compression

By default, Incus compresses images with gzip when publishing. For `coi build`, the algorithm is a config key (`coi build` has no `--compression` flag); `coi image publish` sets it with its `--compression` flag:

```toml
# Global, per-project, or per-profile — like all of [container]
[container.build]
compression = "none"   # fastest, larger images — good for iteration
# compression = "xz"   # highest ratio, slowest — good for distribution
```

```bash
coi build                                           # uses [container.build] compression
coi image publish my-container my-image --compression none   # publish keeps the flag
```

**Available values:** `none`, `gzip` (default), `xz`, or any algorithm supported by Incus. The value is passed directly to `incus publish --compression`.

## Build Configuration in Project Config

You can define how to build custom images directly in `.coi/config.toml` using the `[container.build]` section:

```toml
# .coi/config.toml
[container]
image = "coi-myproject"

[container.build]
base = "coi-default"            # Base image (default: "coi-default")
script = "build.sh"             # Path to build script (relative to config file)
# commands = ["apt-get update", "apt-get install -y rustup"]  # Or inline commands
```

When `container.image` is set to a custom name and `[container.build]` is configured:

- `coi build` builds the custom image automatically

**Interactive build prompt:** When `coi shell` or `coi run` is invoked from a terminal and the required image does not exist, Coi prompts:

```text
Image 'coi-default' not found. Build it now? (~5 min) [y/N]:
```

Answering `y` triggers the build inline and continues into the session. A custom image is built from one `[container.build]` only, as `coi build` does. With a profile selected — by `--profile`, a saved alias or a resumed session — the source is the profile's own section, including what it gets through `inherits`; the top-level section does not merge into it directly, and the profile's own `compression` applies. One caveat: a profile with `inherits = "default"` gets the build of its parent `default`. While `default` is the built-in one, that is the build of `~/.coi/config.toml`, the `$COI_CONFIG` file and the current directory's `.coi/config.toml`; the config of a workspace given by `-w` or an alias is not included when that workspace is another directory, unless `$COI_CONFIG` points at that file (see [List Profiles](Profiles#list-profiles)). Once a trusted `~/.coi/profiles/default` exists, that profile is the parent and the child gets its section. A selected profile whose section has no `script` or `commands` fails after `y`: `cannot auto-build '<image>': profile '<profile>' has no [container.build] section — add a build script or commands to the profile, then run 'coi build --profile <profile>'`. A profile applied only through `[defaults] profile` builds a custom image from its own section only when it sets an image, directly or through `inherits`; a resumed session keeps that origin. In every other case — no profile selected, or a `[defaults]` profile that sets no image — the `[container.build]` of the top-level and project config files builds the image, the project overriding the top level field by field. When that source has no `script` or `commands`, the build fails with `cannot auto-build '<image>': no [container.build] section in the top-level or project config — add a build script or commands to the config that sets this image, then run 'coi build' in that project's directory`. Answering `n` (or pressing Enter) exits with an error telling you to run `coi build` manually. In non-interactive use (CI, piped scripts, `coi run` without a TTY) the prompt is skipped and the error is returned immediately.

**Script vs commands:** If both `script` and `commands` are set, `script` takes precedence. Script paths are resolved relative to the config file location.

See also [Profiles - Build Scripts](Profiles#build-scripts) for per-profile build configuration.

## Base Image

`coi build` builds `coi-default` from Ubuntu 26.04 LTS (`ubuntu:26.04`). To build it from another base, set `base`:

```toml
[container.build]
base = "ubuntu:24.04"
```

An existing image keeps the base it was built from: run `coi build --force` to rebuild it from `ubuntu:26.04` or the `base` you set. A custom image builds on `coi-default` unless its `base` names another image (see [Build Configuration in Project Config](#build-configuration-in-project-config)).

Coi imports each Ubuntu base it downloads as a local image with the alias `coi-ubuntu-<version>`, the base cache. After each build that creates an image, coi removes the base caches that no build still needs. This includes the build that `coi shell` or `coi run` starts from its prompt. Coi keeps the base cache for:

- `ubuntu:26.04`, the default base
- each `ubuntu:<version>` set as `[container.build] base` in your config or one of its profiles
- the base recorded in `~/.coi/image-meta.json` for each image coi built, while that image exists

A base cache that an instance was created from is kept. If its image has other aliases too, coi removes only the `coi-ubuntu-<version>` alias and keeps the image. Each removal prints a line such as `Removed unused Ubuntu base image 'coi-ubuntu-24.04'`. `coi build --all` cleans up once, at the end, if it built at least one image. When the cleanup fails, coi prints a warning and the build still succeeds.

## cloud-init

The coi image is built from Ubuntu's cloud image but ships with **cloud-init disabled**: it ran on every container boot, ahead of the network, and slowed every start. Coi containers don't need it — Incus sets the hostname and the image brings its own DHCP network config.

To keep it, set it in config and rebuild:

```toml
[container.build]
cloud_init = true
```

```bash
coi build --force
```

The setting takes effect when an image is built. In an existing persistent container you can toggle it directly: `sudo rm /etc/cloud/cloud-init.disabled` re-enables it, `sudo touch /etc/cloud/cloud-init.disabled` disables it (from the next start).

## AppArmor Inside the Container

The coi image masks the guest's `apparmor.service`, so the profiles in the container's `/etc/apparmor.d` are not loaded. They add nothing to the sandbox's isolation: the container is confined by Incus's host-side AppArmor profile and seccomp either way, and `coi health` still checks that both are active.

Most tools are unaffected. Docker loads its own `docker-default` profile, so `docker run` works and stays confined, and Playwright's headless Chromium launches normally.

The exception is unprivileged user namespaces for a non-root user, on hosts that restrict them (Ubuntu 24.04 and later, `kernel.apparmor_restrict_unprivileged_userns = 1`). There, the guest profiles are what allow specific programs to create one. Without them:

| Tool | Effect | Workaround |
|------|--------|------------|
| Google Chrome / Chromium, own sandbox | Fails to start its sandbox | Run with `--no-sandbox` (the container is the sandbox); Playwright's headless default already does |
| Rootless Podman / Buildah | Cannot set up the user namespace | Run them with `sudo`, or use Docker |
| Flatpak | Cannot start apps | None inside the container |

Root inside the container is unaffected, as are hosts that do not restrict unprivileged user namespaces. To get the mask into an existing image, run `coi build --force`; a persistent container keeps the image it was created from until you recreate it: delete it with [`coi shutdown <name>`](Container-Operations#shut-down-containers) (for a delete-protected container, `coi container unprotect <name>` first — `coi list` shows the name; a protection key set through an Incus profile must be removed from that profile) and start a new session. The new container does not keep the packages and services of the old one (see [What Gets Preserved](Container-Lifecycle-and-Sessions#what-gets-preserved)).

## No snapd in the Image

The Ubuntu base image ships snapd, which contacts the Snap Store as soon as a container starts. In `restricted`, `allowlist` and `none` modes the [security monitor](Security-Monitoring) could flag that connection and pause the container, if security monitoring is on (`[monitoring] enabled = true`, off by default; see [Enabling Security Monitoring](Security-Monitoring#enabling-security-monitoring)). So `coi build` removes snapd and pins it in apt: `snap` is not available, and apt does not install snapd or a package that needs it (such as Ubuntu's `firefox` and `chromium` packages). Install such tools another way (mise, a release binary).

An existing image keeps snapd until you run `coi build --force`, and a persistent container until you recreate it: delete it with [`coi shutdown <name>`](Container-Operations#shut-down-containers) (for a delete-protected container, `coi container unprotect <name>` first — `coi list` shows the name; a protection key set through an Incus profile must be removed from that profile) and start a new session (see [What Gets Preserved](Container-Lifecycle-and-Sessions#what-gets-preserved)).

## SSH Host Keys

The image's `~/.ssh/known_hosts` holds the SSH host keys of github.com, gitlab.com and bitbucket.org. `coi build` gets them over HTTPS, not with `ssh-keyscan`, so the build makes no connection to port 22: the github.com keys from `https://api.github.com/meta`, the bitbucket.org keys from `https://bitbucket.org/site/ssh`, and the gitlab.com keys from the published keys built into coi. When a fetch fails or returns incomplete keys, that host gets the keys built into coi, and the build continues.

## Docker Starts on Demand

In `coi-default`, `docker.service` and `containerd.service` are disabled and `docker.socket` stays enabled: the first `docker` command starts dockerd. Until dockerd runs, `systemctl is-active docker` reports `inactive`: dockerd starts on the first connection to the Docker socket — normally the first `docker` command — or when you start it by hand. See [FAQ - Can I Use Docker and Docker Compose Inside Coi?](FAQ-Setup-and-Operation#can-i-use-docker-and-docker-compose-inside-coi) for the restart-policy consequence, the `daemon.json` addresses and how to start the daemons at every boot.

## Pre-installed Runtime Manager (mise)

The base `coi-default` image includes [mise](https://mise.jdx.dev) - a polyglot runtime manager for installing and managing language runtimes. The following are pre-installed:

| Tool | Notes |
|------|-------|
| **Python 3** | `python3`, `pip`, `venv` |
| **pnpm** | Fast Node.js package manager |
| **TypeScript** | `tsc` compiler |
| **tsx** | TypeScript execution without compilation |

Install additional runtimes inside your container or build script:

```bash
mise use --global go@latest      # Install Go
mise use --global ruby@3         # Install Ruby
mise use node@22                 # Install Node.js 22 (per-project, see below)
```

Create a `.mise.toml` in your project root to pin runtime versions per-project. mise is activated in all shell sessions (interactive and non-interactive), so tools are available to AI agents automatically. Workspaces containing `mise.toml` or `.tool-versions` are automatically trusted inside the container (via `MISE_TRUSTED_CONFIG_PATHS`), so you do not need to run `mise trust` manually. With the default `[security]` settings, a `mise.toml`, `.mise.toml`, `mise.local.toml`, `.mise.local.toml` or `.tool-versions` at the workspace root that exists at session start is read-only in the container, so the per-project `mise use` above cannot change it there. To change it, see [Security Best Practices - Default Protected Paths](Security-Best-Practices#default-protected-paths).

**Note:** System Node.js (v22 LTS) is retained for Claude CLI and core tooling alongside mise-managed runtimes.

## Notes

- Images are stored locally in Incus
- Publishing an image captures the complete container state
- Custom images are selected via `[container] image` in config or a profile
- Image cleanup helps manage disk space
- Use descriptive names and versions for easy identification

## Troubleshooting

### Image Not Found

**Symptom:** `coi shell` or `coi run` fails with "image not found" or prompts to build.

**Cause:** The required image (`coi-default` or a custom image) does not exist in the local Incus image store.

**Fix:**

```bash
# Build the default image (from a directory without its own .coi/config.toml)
coi build

# Build a custom image set in a project config: run it in that project's directory
coi build

# Build a custom image set by a profile
coi build --profile my-profile

# Verify the image now exists (for a custom image, check its own name)
coi image exists coi-default
```

The first command builds `coi-default` only when your user config sets no custom image. If your user config sets one, see [Team Images](#team-images).

If running in a terminal, Coi prompts interactively and builds on confirmation. In non-interactive environments (CI, piped scripts), the error is returned immediately.

When the prompted build fails with `cannot auto-build '<image>': profile '<profile>' has no [container.build] section ...`, add a `script` or `commands` to that profile's `[container.build]` and run `coi build --profile <profile>`. When it fails with `cannot auto-build '<image>': no [container.build] section in the top-level or project config ...`, add a `script` or `commands` to the `[container.build]` of the config file that sets the image and run `coi build` in that project's directory.

### Build Fails Mid-Way

**Symptom:** `coi build` starts but fails during package installation or script execution.

The build output names each step (for example `[coi] Updating package lists...` and `[coi] Downloading and installing base packages...`), so the last lines show where the build stopped. While Incus packs and compresses the finished image, `coi build` prints `Still creating image... (<elapsed>)` every 5 seconds until the publish returns.

**Common causes and fixes:**

- **Network issue during build** - The build runs inside a container with internet access. Check your internet connection and DNS resolution. If using a restrictive firewall, try temporarily switching to open mode.
- **Slow or failing apt mirror** - To speed up builds you can point apt at a nearby Ubuntu mirror by exporting `COI_APT_MIRROR` (e.g. `COI_APT_MIRROR=http://azure.archive.ubuntu.com/ubuntu coi build`). If an apt step fails while a mirror is set, the build switches back to the standard Ubuntu archive for the rest of the build and retries, so a broken mirror slows a build down instead of failing it. A mirror that keeps sending data very slowly counts as failing: while a mirror is set, each package list update and each package download step has a time limit of `COI_APT_MIRROR_TIMEOUT` seconds (default `300`), and past it the build switches to the standard Ubuntu archive. Only the download is limited, not the installation.
- **Full disk or storage pool** - Check available space with `coi health` or `incus storage info default`. Free up space and retry.
- **Custom build script error** - Run the script manually in a persistent container to debug:

```bash
# with [container] persistent = true in config:
coi shell
# run your build.sh steps manually and check for errors
```

### Custom Image Not Applied

**Symptom:** `coi shell` starts but the custom image's tools are not present.

**Cause:** The session used the wrong image. Either the image name in config does not match, or the custom image was not built.

**Fix:**

```bash
# Verify which image is configured
coi health

# Verify the custom image exists (exit 0 = exists, 1 = does not exist,
# 3 = the check failed)
coi image exists your-custom-image

# Re-build it: bare `coi build` in the project directory whose config
# sets the image; add --force if the image already exists
coi build

# When a profile sets the image, build through the profile
coi build --profile your-profile
```

### Old Image After Coi Update

**Symptom:** After running `coi update`, sessions start with a stale environment (missing new tools, old mise version, etc.).

**Cause:** `coi update` updates the Coi binary but does not rebuild the container image. Image changes included in a release require a manual rebuild.

**Fix:**

```bash
coi update          # update the binary
coi build --force   # force rebuild the image named by your resolved [container] image
```

Release notes indicate when `coi build --force` is needed after an update.

## Best Practices

1. **Rebuild after Coi updates that include image changes** - Run `coi build --force` after updates that mention image changes in the release notes. The binary and the image are versioned independently.

2. **Use descriptive image names with versions** - Prefer a timestamped name like `myproject-20260101-120000` over `myproject-latest` so you can roll back if a new image breaks something

3. **Clean up old images regularly** - Use `coi image cleanup myproject- --keep 3` to retain only the last 3 versions and prevent storage pool bloat; see [Clean Up Old Versions](#clean-up-old-versions) for how `cleanup` decides which versions are newest

4. **Publish from stopped containers** - `coi image publish` captures filesystem state, not process memory, and stops a running container automatically before publishing. On a container Incus does not delete on stop, stop it yourself first (`coi container stop <name>`) if you want to control when its processes shut down; on an ephemeral one (`coi run` without persistent, or `coi container launch --ephemeral`) do not: that stop deletes the container before anything is published

5. **Use build scripts for team images** - Checked-in build scripts (`build.sh` in a profile directory or next to the project's `.coi/config.toml`) are reproducible and auditable. Avoid publishing ad-hoc containers as shared team images

## See Also

- [Configuration](Configuration) - Image selection and build configuration
- [Profiles](Profiles) - Per-profile image settings
- [System Health Check](System-Health-Check) - Verifying your environment after image changes
- [Updating Coi](Updating-Coi) - Keeping Coi itself up to date
