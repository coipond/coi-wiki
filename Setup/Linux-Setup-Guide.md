# Linux Setup Guide

Coi's install script (`install.sh`) works across Linux distributions, but Incus itself requires some distro-specific setup. This guide covers what you need beyond the standard install.

## Universal Steps

These apply to all distributions:

```bash
# 1. Install Coi
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash
```

**2. Activate the `incus-admin` group.** If the installer added you to the group, the membership takes effect only in a new login session: log out and back in, or run `newgrp incus-admin` in the current shell. A new terminal window in the same login session is not enough. `newgrp` opens a new shell with the group active, so run it on its own and continue from that shell.

Coi can work around an inactive group itself: when your user is already in the group, Incus is unreachable because the group is not active, and passwordless `sudo -u <your-user>` works, Coi re-runs itself through sudo with the group active (Linux only). The passwordless `nft` sudo rule Coi installs does not cover this: it allows only `nft`. The workaround never applies to `coi health`, `coi version`, `coi help` and shell completion — `coi health` reports the inactive group instead — and it does not help plain `incus` commands.

```bash
# 3. Build the Coi image
coi build

# 4. Start coding
coi shell
```

The install script sets up Incus initialization, idmap configuration, nftables installation (with the passwordless-sudo `nft` rule), and copy-on-write storage (ZFS with btrfs fallback; ZFS is auto-installed only on apt systems, and OrbStack guests and Lima or Colima VMs with a virtiofs share use btrfs). In a terminal it asks before system changes such as installing Incus or nftables, adding you to `incus-admin`, or adding the sudo rule; in non-interactive mode it cannot ask — see [Unattended Install](#unattended-install) for what it does then. It checks the downloaded binary against the release `checksums.txt` and stops without installing on a mismatch or a missing checksum. The sections below cover manual setup for cases where the script cannot auto-detect your environment.

## Unattended Install

In a terminal the installer asks before it installs or upgrades Incus, adds you to `incus-admin`, installs nftables or `git`, installs build tools, adds missing subuid/subgid ranges, or adds the passwordless-sudo `nft` rule, and it asks whether to download a binary or build from source. It runs non-interactive when `NONINTERACTIVE=1` or `CI=true` is set, or when no terminal is attached; `curl | bash` in a terminal still asks, because the prompts read the terminal directly.

In non-interactive mode the script cannot ask. With `COI_ASSUME_YES=1` it installs or upgrades Incus from the Zabbly repository (apt-based systems only, and only where Zabbly has a build for the release), adds your user to `incus-admin`, adds the passwordless-sudo `nft` rule, installs `git` for the detection databases, and installs build tools when it builds from source; Go is not installed, so a source build needs it already present. Without the flag it declines those changes. It stops with exit 1 when Incus is missing, or a running Incus is older than 6.1 and was not upgraded — on non-apt distributions, and on apt releases with no Zabbly build, it stops even with the flag, so install Incus >= 6.1 first. The script runs its system changes through `sudo`; without a terminal, sudo cannot ask for a password.

Two consent-gated changes run in non-interactive mode even without the flag: installing a missing nftables and adding missing subuid/subgid ranges. Incus startup, initialization, the storage pool and the NetworkManager veth file are set up without asking in any mode; the storage step also installs the ZFS or btrfs packages it needs, and the NetworkManager file is written only when `/etc/NetworkManager/conf.d` exists and no active rule there already covers veths (skip it with `COI_SKIP_NM_UNMANAGED=1`).

In a pipe, put the variables before `bash`, not before `curl`. From a terminal, `COI_ASSUME_YES=1` alone changes nothing — the script is interactive there and still asks; add `NONINTERACTIVE=1` to skip the prompts:

```bash
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | NONINTERACTIVE=1 COI_ASSUME_YES=1 bash
```

| Variable | Default | Effect |
|---|---|---|
| `VERSION` | `latest` | Release to download: the tag with its leading `v`. If that release has no binary for your platform, the script builds the default branch from source instead, not that version; that build needs Go. |
| `INSTALL_DIR` | `/usr/local/bin` | Where the binary is installed. The script does not create the directory; if it is not on `PATH`, the detection databases are not fetched. |
| `COI_SKIP_NM_UNMANAGED` | unset | `1` skips writing the NetworkManager veth file. |

## Arch Linux / CachyOS / Manjaro

Incus is available in the official Arch repositories.

### Install Incus

```bash
sudo pacman -S incus
```

### Enable the Service

```bash
sudo systemctl enable --now incus.service
```

### Add User to Groups

```bash
sudo usermod -aG incus-admin $USER
```

> **Important:** You must log out and back in for the group change to take effect. Coi runs `incus` directly and requires the `incus-admin` group to be active in your session. Alternatively, run `newgrp incus-admin` to activate the group in your current shell without logging out. You can verify with: `groups | grep incus-admin`. Coi can also work around an inactive group itself when passwordless `sudo -u <your-user>` works (see [Universal Steps](#universal-steps)). The group is root-equivalent on the host; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group).

Some Arch-based distributions may also require the `incus` group (in addition to `incus-admin`). If you get permission errors, try: `sudo usermod -aG incus,incus-admin $USER`.

### Initialize Incus

```bash
sudo incus admin init --auto
```

This creates the default bridge network (`incusbr0`), storage pool, and profile devices. If you need more control:

```bash
# Manual setup (equivalent to --auto)
incus network create incusbr0 ipv4.address=auto ipv4.nat=true ipv6.address=none
incus storage create default btrfs size=50GiB   # CoW driver; a `dir` pool re-unpacks the whole image on every launch (~5-6s/GB) and `coi health` warns about it
incus profile device add default root disk path=/ pool=default
incus profile device add default eth0 nic name=eth0 network=incusbr0
```

### Fix Subordinate UID/GID Mapping

Arch does not ship with subordinate UID/GID ranges for root by default. Without this, Incus cannot create unprivileged containers and you will see:

> "System doesn't have a functional idmap setup"

```bash
# Add subordinate ranges for root
echo "root:1000000:1000000000" | sudo tee -a /etc/subuid
echo "root:1000000:1000000000" | sudo tee -a /etc/subgid

# Restart Incus to pick up the changes
sudo systemctl restart incus.service
```

The Coi install script detects and offers to fix this automatically.

### Set Up Nftables

Nftables (`nft`) plus passwordless sudo for it is required for Coi's network isolation modes (`restricted`, `allowlist`, `none`), for learn mode, and for open mode's cloud metadata block. Without it, only `[network] mode = "open"` with `block_metadata_endpoint = false` works.

```bash
sudo pacman -S nftables

# Allow Coi to manage firewall rules (passwordless sudo for nft)
echo "$USER ALL=(ALL) NOPASSWD: $(command -v nft)" | sudo tee /etc/sudoers.d/coi-nft
sudo chmod 0440 /etc/sudoers.d/coi-nft
```

Alternatively, re-run `install.sh` — it installs nftables and creates the sudoers rule (in a terminal it asks first; in non-interactive mode the sudo rule needs `COI_ASSUME_YES=1`).

### Verify Setup

```bash
coi health
```

## Fedora / RHEL / Rocky Linux

### Install Incus

On Fedora, Incus is in Fedora's own repositories (the [Zabbly repository](https://github.com/zabbly/incus) builds packages for Ubuntu and Debian only):

```bash
sudo dnf install incus
sudo systemctl enable --now incus.service
sudo usermod -aG incus-admin $USER
```

> **Important:** You must log out and back in (or run `newgrp incus-admin`) for the group change to take effect before proceeding. Verify with: `groups | grep incus-admin`. Coi can also work around an inactive group itself when passwordless `sudo -u <your-user>` works (see [Universal Steps](#universal-steps)). The group is root-equivalent on the host; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group).

```bash
sudo incus admin init --auto
```

On RHEL and Rocky Linux 9 and 10, Incus is not in EPEL; the community [COPR `neelc/incus`](https://copr.fedorainfracloud.org/coprs/neelc/incus/) provides the packages. The [Incus installation guide](https://linuxcontainers.org/incus/docs/main/installing/) has the setup steps for Rocky Linux, the COPR page the ones for RHEL. The COPR is not an official project of Incus nor of Rocky Linux.

### Nftables and Firewalld

Coi's network isolation needs `nft` with passwordless sudo (`nft` is already present on Fedora; the install script or the sudoers rule from the Arch section above sets up the rest).

Fedora also ships with firewalld enabled by default, which can block traffic on the Incus bridge. If containers cannot get IP addresses or reach the internet, add the bridge to the trusted zone:

```bash
sudo firewall-cmd --zone=trusted --add-interface=incusbr0 --permanent
sudo firewall-cmd --reload
```

On firewalld hosts, also stop NetworkManager from enrolling container veths into firewalld zones — leaked registrations grow the firewall ruleset quadratically with every container launched ([#695](https://github.com/coipond/coi/issues/695); the install script does this automatically; manual installs should add it):

```ini
# /etc/NetworkManager/conf.d/99-coi-unmanaged.conf
[keyfile]
unmanaged-devices+=interface-name:veth*
```

```bash
sudo systemctl reload NetworkManager
```


### Idmap

Fedora typically ships with correct `/etc/subuid` and `/etc/subgid` entries. Verify:

```bash
grep root /etc/subuid /etc/subgid
```

If empty, add the ranges as shown in the Arch section above.

## openSUSE

```bash
sudo zypper install incus
sudo systemctl enable --now incus.service
sudo usermod -aG incus-admin $USER
```

> **Important:** You must log out and back in (or run `newgrp incus-admin`) for the group change to take effect before proceeding. Verify with: `groups | grep incus-admin`. Coi can also work around an inactive group itself when passwordless `sudo -u <your-user>` works (see [Universal Steps](#universal-steps)). The group is root-equivalent on the host; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group).

```bash
sudo incus admin init --auto
```

Coi's network isolation needs `nft` with passwordless sudo (see the Arch section above, or re-run `install.sh`).

Firewalld is the default firewall on openSUSE and can block traffic on the Incus bridge. If containers cannot get IP addresses, add the bridge to the trusted zone:

```bash
sudo firewall-cmd --zone=trusted --add-interface=incusbr0 --permanent
sudo firewall-cmd --reload
```

On firewalld hosts, also stop NetworkManager from enrolling container veths into firewalld zones — leaked registrations grow the firewall ruleset quadratically with every container launched ([#695](https://github.com/coipond/coi/issues/695); the install script does this automatically; manual installs should add it):

```ini
# /etc/NetworkManager/conf.d/99-coi-unmanaged.conf
[keyfile]
unmanaged-devices+=interface-name:veth*
```

```bash
sudo systemctl reload NetworkManager
```


## Ubuntu / Debian

Ubuntu and Debian are the primary target for Coi. On a release with a Zabbly build, or where Incus >= 6.1 is already installed, the install script does the Incus and network setup for you; in a terminal it asks before system changes such as installing or upgrading Incus, adding you to `incus-admin`, installing nftables or adding the sudo rule (see [Unattended Install](#unattended-install)).

Ubuntu 24.04 LTS and 26.04 LTS ship Incus 6.0.x, which is below Coi's required minimum of 6.1: `coi shell`/`coi run`/`coi build` refuse to start on it. Install Incus >= 6.1 from the [Zabbly repository](https://github.com/zabbly/incus) (7.6+ recommended). On Incus 6.1 or newer but older than 7.6, `coi shell`, `coi run` and `coi build` print a warning at startup and still run. Separately, when a start fails with `idmapping abilities are required but aren't supported on system`, Coi converts the container to `raw.idmap` and retries automatically on every start path.

```bash
# After adding the Zabbly repository (see https://github.com/zabbly/incus):
sudo apt install -y incus
sudo systemctl enable --now incus.service
sudo usermod -aG incus-admin $USER
```

> **Important:** You must log out and back in (or run `newgrp incus-admin`) for the group change to take effect before proceeding. Verify with: `groups | grep incus-admin`. Coi can also work around an inactive group itself when passwordless `sudo -u <your-user>` works (see [Universal Steps](#universal-steps)). The group is root-equivalent on the host; see [Why Does Coi Need the `incus-admin` Group?](FAQ-Security-and-Trust#why-does-coi-need-the-incus-admin-group).

```bash
sudo incus admin init --auto
```

The install script installs nftables and sets up the passwordless-sudo `nft` rule that Coi requires for network isolation (in a terminal it asks first; in non-interactive mode the sudo rule needs `COI_ASSUME_YES=1`). ufw (Ubuntu's default firewall) can stay enabled; `coi health` warns if ufw's FORWARD policy (DROP) conflicts with container traffic (the `ufw_conflict` check), in which case Coi adds its iptables bridge rules if sudo allows `iptables` (see [nftables Setup → Bridge Forwarding Rules at Launch](nftables-Setup#bridge-forwarding-rules-at-launch)).

## Common Issues Across Distros

### "System doesn't have a functional idmap setup"

Add subordinate UID/GID ranges for root and restart Incus:

```bash
echo "root:1000000:1000000000" | sudo tee -a /etc/subuid
echo "root:1000000:1000000000" | sudo tee -a /etc/subgid
sudo systemctl restart incus.service
```

### Containers Cannot Get IP Addresses

If your distro runs firewalld (Fedora, openSUSE), ensure the Incus bridge is in the trusted zone:

```bash
sudo firewall-cmd --zone=trusted --add-interface=incusbr0 --permanent
sudo firewall-cmd --reload
```

On firewalld hosts, also stop NetworkManager from enrolling container veths into firewalld zones — leaked registrations grow the firewall ruleset quadratically with every container launched ([#695](https://github.com/coipond/coi/issues/695); the install script does this automatically; manual installs should add it):

```ini
# /etc/NetworkManager/conf.d/99-coi-unmanaged.conf
[keyfile]
unmanaged-devices+=interface-name:veth*
```

```bash
sudo systemctl reload NetworkManager
```


### "nft is not available or passwordless sudo is not configured"

Either install nftables and configure passwordless sudo for `nft` (see distro-specific sections above, or re-run `install.sh`):

```bash
echo "$USER ALL=(ALL) NOPASSWD: $(command -v nft)" | sudo tee /etc/sudoers.d/coi-nft
sudo chmod 0440 /etc/sudoers.d/coi-nft
```

Or use open network mode without the cloud metadata block (add `[network] use_sudo = false` if you want Coi to never invoke sudo):

```toml
# ~/.coi/config.toml
[network]
mode = "open"
block_metadata_endpoint = false
```

### Verify Everything

```bash
coi health --verbose
```

This checks Incus setup, permissions, security posture, network configuration and the monitoring setup. The nftables monitoring prerequisites are checked only when `[monitoring.nft] enabled = true`. `--verbose` adds DNS resolution and process monitoring checks.

## Uninstall

There is no uninstall command on Linux. Remove Coi's pieces in this order:

1. Delete the containers:

   ```bash
   coi kill --all
   ```

   This force-stops and deletes every container with the Coi prefix, persistent ones included. A delete-protected container is stopped and kept: run `coi container unprotect <name>` first to delete it too.

2. Clear leftover state, before you remove the binary or `~/.coi`:

   ```bash
   coi clean --all
   ```

   Answer `y` at every prompt, or add `--force`: the immutable bits are cleared last, and a declined prompt returns before them. This clears the host-side immutable bits left on protected paths of deleted containers; their records live in `~/.coi/immutable-locks` and `coi kill` does not clear them (see [Host-Side Immutable Protection](Security-Best-Practices#host-side-immutable-protection)). It also deletes the configured tool's saved sessions and removes leftover firewall rules.

3. Delete the Coi image:

   ```bash
   coi image delete coi-default
   ```

   `coi image list --all` lists all local images, including custom ones and images of other tools.

4. Remove the storage pool the installer created (`zfs-pool` or `btrfs-pool`). The installer also points the `default` profile's root disk at it, and Incus refuses to delete a pool that is in use, so point the profile elsewhere first:

   ```bash
   incus profile device set default root pool=<other-pool>
   incus storage delete zfs-pool
   ```

   The `default` pool exists when `incus admin init --auto` ran; delete it only if no other containers use it.

5. Remove the files the installer wrote:

   ```bash
   sudo rm /etc/sudoers.d/coi-nft
   sudo rm /etc/sudoers.d/coi-iptables   # only if you added it by hand; coi health --fix only prints the command for it, never runs it
   sudo rm /etc/NetworkManager/conf.d/99-coi-unmanaged.conf
   sudo systemctl reload NetworkManager
   ```

6. Remove the binary: `/usr/local/bin/coi`, or `$INSTALL_DIR/coi` if you set `INSTALL_DIR`.

7. Remove `~/.coi`: Coi's per-user state — config, profiles, saved sessions and logs. Deleting it deletes your settings.

These steps leave Incus and its data, the Zabbly apt source and key, the nftables and ZFS/btrfs packages, the subuid/subgid ranges, your `incus-admin` membership and each project's own `.coi/` directory in place. Removing Incus itself is out of scope here; see the [Incus documentation](https://linuxcontainers.org/incus/docs/main/installing/).

## See Also

- [macOS Setup Guide](macOS-Setup-Guide) - macOS-specific installation via Colima/Lima
- [Configuration](Configuration) - Post-install configuration reference
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - Starting your first session
