# Updating Coi

`coi update` keeps two things current: the `coi` binary and the threat-detection databases (GTFOBins + Sigma) that the security monitor loads. Running it with no subcommand does both, in sequence: the databases are updated only when the binary step ends without an error. "already on the latest version", a declined confirmation prompt, and a dev build without `--force` are not errors: the databases are still updated.

```bash
coi update            # update the binary AND the detection databases
coi update core       # update the binary only
coi update patterns   # update the GTFOBins + Sigma databases only
```

| Command | Updates | Common flags |
|---------|---------|--------------|
| `coi update` | binary + detection databases | `--force` (skip binary confirmation) |
| `coi update core` | `coi` binary only | `--check`, `--force` |
| `coi update patterns` | GTFOBins + Sigma rules | `--dry-run` |

```bash
coi update core --check   # check for a newer release without installing
coi update core --force   # skip the confirmation prompt
coi update --force        # same, when running the combined update
coi update patterns --dry-run  # print the git commands without running them
```

## Updating the Binary (`coi update core`)

### How It Works

1. Queries the GitHub releases API for the latest release.
2. Compares the current version against the latest semantic version.
3. Downloads the platform-appropriate binary (e.g. `coi-linux-amd64`).
4. Verifies the SHA256 checksum against the release's `checksums.txt`, when the release has one.
5. Atomically replaces the current binary (temp file + rename).

- **Checksum verification**: when the release has `checksums.txt`, the downloaded binary is verified against its SHA256 checksum before the current binary is replaced; a failed `checksums.txt` download, a hash mismatch, or a missing line for the binary stops the update. When the release has no `checksums.txt`, coi prints `Warning: No checksums.txt found in release, skipping verification.` and installs the binary unverified.
- **Symlink-aware**: if `coi` is a symlink, the symlink target is resolved before replacement so existing symlinks keep working.
- **Unwritable install directory**: when a release is about to be installed (a newer release, or the latest release on a dev build with `--force`), the install is confirmed (prompt or `--force`), and the binary directory is not writable by the current user (e.g. `/usr/local/bin`), Coi stops with an error and prints the exact command to re-run with `sudo` (`sudo coi update core --force --version <tag>`). Under the combined `coi update` this stops the run before the databases, and the printed command updates only the binary: run `coi update patterns` afterwards to update them.
- **Dev build safety**: development builds (no version tag) cannot be version-compared. `coi update core` refuses to proceed and prints a warning; pass `--force` to install the latest release anyway.

## Updating the Detection Databases (`coi update patterns`)

The combined `coi update` also refreshes the two databases the security monitor loads when a container starts (the monitor runs only with `[monitoring] enabled = true`, see [Enabling Security Monitoring](Security-Monitoring#enabling-security-monitoring)):

- **GTFOBins**: the reverse-shell / privilege-escalation binary database.
- **Sigma**: the `rules/linux/process_creation/` rule subtree (pulled as a sparse, blobless checkout, ~300 KB).

On first run each repository is cloned from its configured source; on later runs coi fetches the latest upstream commit (`git fetch --depth=1 origin HEAD`) and resets the clone to it (`git reset --hard FETCH_HEAD`), so local changes in the clone are discarded. Source URLs and local directories live in `~/.coi/config.toml`:

```toml
[detection]
gtfobins_source = "https://github.com/GTFOBins/GTFOBins.github.io.git"
gtfobins_dir    = "~/.coi/gtfobins"
sigma_source    = "https://github.com/SigmaHQ/sigma.git"
sigma_dir       = "~/.coi/sigma"
```

`gtfobins_dir` and `sigma_dir` are honored from trusted config only (`~/.coi/config.toml` or the file `$COI_CONFIG` points at): a project's `.coi/config.toml` cannot point the monitor's rule databases at a directory of its choice.

> **With the security monitor enabled, containers started after the update use the updated databases.** Running containers, and new sessions that reuse them, keep the previous ones until they stop: to apply the update to a running container, [stop it](Container-Lifecycle-and-Sessions#stopping-containers) and relaunch it. Use `coi update patterns --dry-run` to preview the exact `git` commands without running them.

## After Updating

Run a health check to confirm the environment is still correctly configured:

```bash
coi health
```

If the release notes mention image changes, rebuild the container image:

```bash
coi build --force
```

## Troubleshooting

### `git fetch` or `git reset` Fails When Updating Patterns (GTFOBins or Sigma)

`coi update patterns` fetches into the existing clone and resets it, so it fails if the local database repo has a broken/partial checkout or was interrupted mid-clone. The fix is to remove the affected clone and let Coi re-clone it fresh:

```bash
# For Sigma (adjust the path if you customized sigma_dir):
rm -rf ~/.coi/sigma
coi update patterns

# For GTFOBins:
rm -rf ~/.coi/gtfobins
coi update patterns
```

If the directory exists but is not a git repository, Coi reports exactly that and asks you to remove it and re-run — the same fix applies.

### `coi update core` Says "already on the latest version" When It Is Not

> A release binary that prints a doubled version prefix (`coi vv…`) also compares versions wrongly, so `coi update` reports "already on the latest version" even when a newer release exists. If you are on such a binary, update once via `install.sh` (or download the release binary directly): the updated binary strips a leading `v` from both versions before comparing them, and `coi --version` matches `coi version`.

## See Also

- [System Health Check](System-Health-Check) — verify the environment after updating
- [Image Management](Image-Management) — rebuilding the container image after a Coi update
- [Security Monitoring](Security-Monitoring) — the security monitor that uses the GTFOBins + Sigma databases
- [Migration Guide](Migration-Guide) — version-to-version upgrade notes
