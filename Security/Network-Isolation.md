# Network Isolation

Coi provides network isolation to protect your host and private networks from container access.

**Requirements:** Network isolation (restricted, allowlist and none modes), learn mode (see [Learn Mode](#learn-mode)), and open mode's cloud metadata block require nftables (`nft`) plus the passwordless-sudo rule that `install.sh` creates (`/etc/sudoers.d/coi-nft`). Coi uses nftables rules to filter container traffic in the FORWARD chain, and traffic to the host itself in an input chain. If nftables or passwordless sudo is not available, set `[network] mode = "open"` and `block_metadata_endpoint = false` in config (optionally with `use_sudo = false` to disable sudo entirely), or install nftables and configure the sudoers rule.

## Network Modes

### Restricted Mode (Default)

Blocks local networks, allows internet:

```bash
coi shell  # Default behavior
```

- Blocks by default: RFC1918 private networks (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) and 100.64.0.0/10 (RFC 6598 shared address space: CGNAT, and Tailscale, Headscale or NetBird tailnets; to reach one peer, see [Mode-Aware Reachability](Static-Host-Entries#mode-aware-reachability)). `[network] allow_local_network_access = true` accepts them instead (only on the `allowed_ports` if set); `block_private_networks = false` treats them as public internet traffic, so the limits on the Allows line below apply. A [pinned resolver](#dns-resolver-pinning-dns_servers) there stays reachable on port 53
- Blocks by default: Cloud metadata endpoints (169.254.0.0/16); `[network] block_metadata_endpoint = false` treats them as public internet traffic, so the limits on the Allows line below apply
- A project `./.coi/config.toml` or project profile cannot make these three changes: Coi ignores them with a warning. For the settings, see the [Full Config Reference](Configuration#full-config-reference)
- Allows: All public internet (npm, pypi, GitHub, APIs, etc.), only on the [`[network] allowed_ports`](#egress-port-allowlist-allowed_ports) if set, and port 53 only to the [`dns_servers`](#dns-resolver-pinning-dns_servers) if set
- Blocks: Services on the host itself, except DHCP, ping and DNS to the gateway, unless `[network] allow_host_access` is set (see [Container Access to Host Services](#container-access-to-host-services))
- IPv6 egress blocked host-side, at the container's veth, to every destination including the host (plus disabled inside the container as root-reversible defense-in-depth), so it cannot bypass the IPv4 firewall rules
- A container's rules are installed (and replaced, e.g. when attaching to a running container) as one atomic firewall transaction, so it is never left briefly unfiltered
- A blocked IPv4 TCP connection fails at once with "connection refused" (a TCP reset); other blocked IPv4 traffic gets ICMP port-unreachable. Allowlist mode rejects the same way. Blocked IPv6 traffic is dropped, with no reply

### Allowlist Mode

By default, only specific domains, IP or CIDR entries, `[[network.hosts]]` hosts, and the gateway's DHCP and ping are allowed:

```toml
[network]
mode = "allowlist"
```

- Requires configuration with `[network] allowed_domains` list. An explicit `allowed_domains = []` is valid and opens no outbound destination: for a container that needs no network, or only a LAN service opened with a `[[network.hosts]]` entry with ports (see [Static Host Entries - A LAN Service in Allowlist Mode](Static-Host-Entries#a-lan-service-in-allowlist-mode)). `allowed_domains` not set at all fails setup with `allowlist mode requires network.allowed_domains; set allowed_domains = [] to allow no outbound destination`
- **TTL-aware DNS refresh**: Domain IPs are re-resolved based on actual DNS TTL values, not a fixed interval. Domains with short TTLs (e.g., CDNs, cloud services) refresh more frequently, preventing allowed domains from becoming unreachable when their IPs rotate. The `[network] refresh_interval_minutes` config acts as a maximum cap; the actual interval is the minimum TTL across all resolved domains (with a 60-second floor to prevent excessive queries)
- Blocks private networks (RFC1918 and 100.64.0.0/10) and 169.254.0.0/16 (cloud metadata) by default, even when an allowlisted name resolves there; a private [`[[network.hosts]]`](Static-Host-Entries) entry is still reachable on its ports (but not a container on the agent's own bridge — see [Container Access to Other Containers](#container-access-to-other-containers)). With `[network] allow_local_network_access = true`, the private networks are accepted instead (only on the `allowed_ports` if set; the address or range of a private `allowed_domains` entry is also reachable on that entry's own ports, see [Per-Destination Ports](#per-destination-ports-allowed_domains-with-ports)), and 169.254.0.0/16 stays rejected unless `block_metadata_endpoint = false`, which makes an allowlisted address there, or an allowlisted name that resolves there, reachable. `block_private_networks` has no effect in this mode, and `block_metadata_endpoint = false` has an effect only together with `allow_local_network_access = true`
- A literal IP or CIDR `[network] allowed_domains` entry that these rules block gets a warning naming the entry when coi applies the rules (`coi shell`, `coi run`, `coi container launch`, `coi container start`): an entry in RFC1918 or 100.64.0.0/10 without `allow_local_network_access`, and an entry in 169.254.0.0/16 unless `allow_local_network_access = true` and `block_metadata_endpoint = false`. No such warning for an address of the host itself or for an address whose ports a private `[[network.hosts]]` entry opens. An entry naming an address of the host gets a different warning when it opens no port on it (see [Container Access to Host Services](#container-access-to-host-services)): the entry opens its own ports, else the global `allowed_ports`, in both cases without 53 and 853, so the warning comes when the entry has no ports and `allowed_ports` is unset or holds only 53 and 853, or when its own ports are only 53 and 853 (`allowed_ports` then does not apply). It does not depend on the address range or on `allow_local_network_access`, and only an entry for the exact address (or its /32) counts, not a wider CIDR containing it. The same four commands print it, once per distinct entry; no such warning with `allow_host_access = true`. The `[[network.hosts]]` exemption covers only the private-range warning: each entry is checked alone, so an `allowed_domains` entry that opens no port on a host address gets the warning even when a `[[network.hosts]]` entry opens that address. Hostnames get none of these warnings; for a name that resolves to a host address see [Container Access to Host Services](#container-access-to-host-services)
- Blocks services on the host itself, except DHCP and ping to the gateway, unless `[network] allow_host_access` is set (see [Container Access to Host Services](#container-access-to-host-services))
- IP caching for DNS failure resilience

### None Mode

No outbound network beyond the gateway's DHCP and ping — allowlist mode that opens nothing:

```toml
[network]
mode = "none"
```

- `[network] allowed_domains` (including a repo's approved list, see [Project Network Settings](#project-network-settings)), `[[network.hosts]]`, `allowed_ports`, `dns_servers`, `allow_local_network_access` and `allow_host_access` are all ignored: Coi drops them before it sets up the firewall, so the container reaches nothing beyond the gateway's DHCP and rate-limited ping, and DNS is blocked
- The boot block, the IPv6 drop and the bridge isolation are the same as in allowlist mode, and the mode needs usable nftables the same way (see [nftables Setup](nftables-Setup))
- The [startup grants](Container-Lifecycle-and-Sessions#effective-grants-at-startup) show the network as `none: no outbound network`
- A project `./.coi/config.toml` or project profile can set `none` over any mode, but cannot replace `none` with `allowlist` or `restricted`: that setting is ignored with a warning (see [Project Network Settings](#project-network-settings))
- `coi hosts add` is refused on a `none` container, whatever `[network] mode` the caller's config names (see [Static Host Entries - Adding Entries at Runtime](Static-Host-Entries#adding-entries-at-runtime-coi-hosts))
- [Security Monitoring](Security-Monitoring) runs its allowlist check in none mode too: every address counts as outside the allowlist
- To reach one LAN service and nothing else, use `mode = "allowlist"` with `allowed_domains = []` and a `[[network.hosts]]` entry with `ports` (see [Static Host Entries - A LAN Service in Allowlist Mode](Static-Host-Entries#a-lan-service-in-allowlist-mode))

### Open Mode

No egress filtering except the cloud metadata endpoint (trusted projects only):

```toml
[network]
mode = "open"
```

- Blocks 169.254.0.0/16 (cloud metadata) by default; set `[network] block_metadata_endpoint = false` to reach it
- Coi also drops a container's IPv4 packets that the host routes back onto its own bridge; Coi installs this drop only when it can (see [nftables Setup](nftables-Setup#key-points))
- With `[network] block_metadata_endpoint = true` (the default), open mode needs nftables plus passwordless sudo for `nft` to block it. When `nft` is not usable (not installed, no passwordless sudo for it, or `[network] use_sudo = false`), or when coi cannot add the nft rules, `coi shell` and `coi run` fail with the reason and the fix; `coi container start` and `coi container launch` do the same only for a coi container (a container outside coi's naming scheme gets no rules and is left alone). What happens to the container depends on the command: `coi shell` deletes a container this launch created (a delete-protected one is stopped and kept) and stops and keeps one it restarted or attached to unless it is ephemeral (see [Container Lifecycle and Sessions - How It Works Internally](Container-Lifecycle-and-Sessions#how-it-works-internally)); `coi run` deletes a non-persistent container and stops a persistent one; `coi container start` and `coi container launch` stop the container. Incus deletes an ephemeral container when it stops
- To fix it, set up nftables as in [nftables Setup](nftables-Setup#option-2-install-and-configure-nftables-recommended) and do not set `[network] use_sudo = false`, or set `block_metadata_endpoint = false` in `~/.coi/config.toml` or a profile under `~/.coi/profiles` (a project `.coi/config.toml` cannot turn the block off)
- With `[network] block_metadata_endpoint = false`, the [startup grants](Container-Lifecycle-and-Sessions#effective-grants-at-startup) show the network as `open (no egress filtering)` (JSON: `"metadata_endpoint": "not_blocked"`)

### Learn Mode

Runs as open mode and suggests a `[network] allowed_domains` list for allowlist mode from the destinations the container reached:

```toml
[network]
mode = "learn"
```

- Filters traffic as [open mode](#open-mode) does: no egress filtering except the cloud metadata block (169.254.0.0/16, unless `[network] block_metadata_endpoint = false`) and the drop of the container's own IPv4 packets that the host routes back onto its bridge; Coi installs this drop only when it can. The [startup grants](Container-Lifecycle-and-Sessions#effective-grants-at-startup) show the network as `open (only the metadata endpoint blocked)`, or `open (no egress filtering)` with `block_metadata_endpoint = false` (JSON: `"mode": "learn"`)
- Needs nftables plus passwordless sudo for `nft`. Without them (also with `[network] use_sudo = false`), a session with `[network] block_metadata_endpoint = true` (the default) does not start: coi prints the reason and the fix. With `block_metadata_endpoint = false` the session starts but records nothing, so coi prints no suggestion
- A project `./.coi/config.toml` or project profile cannot set it: Coi ignores it with a warning, as it does `[network] mode = "open"`
- Records, on the host, the address, protocol and port of each new IPv4 TCP or UDP connection the container opens, up to 65535 distinct address, protocol and port combinations per session. Each session starts with an empty record, also in a reused container
- When `coi shell` returns or `coi run` finishes, coi prints the suggestion on stderr (see the example below). `coi shell` also saves it to `~/.coi/logs/<container>.allowed-domains.toml`, next to the [session log](Session-Logs)
- The suggestion covers only what the container reached until `coi shell` returned. When the container keeps running (detached, `--background`, or kept running after `exit`), coi keeps recording, but never prints or saves those later destinations
- Leaves out private (RFC1918, 100.64.0.0/10), link-local (169.254.0.0/16), loopback and multicast addresses. With nothing left, coi prints nothing
- coi never applies the list: review every entry before you paste it under `[network]` with `mode = "allowlist"` (see [Allowlist Mode](#allowlist-mode)). The entries are addresses, not names, and an address behind a CDN can change: where you know the name, list the name instead. To keep only the ports seen, add a [`:ports` suffix](#per-destination-ports-allowed_domains-with-ports)

Example output:

```text
# Suggested by coi network learn mode from the destinations this session
# reached. The agent in the container chose them: review every entry before
# you use it. Paste under [network] with mode = "allowlist".
allowed_domains = [
  "198.51.100.7", # 198.51.100.7 tcp/22, 198.51.100.7 tcp/443
  "203.0.113.10", # 203.0.113.10 tcp/443
]
```

## Running Without Sudo (`use_sudo = false`)

Restricted, allowlist and none enforcement and learn mode require Coi to run `nft` via
passwordless sudo (the installer adds `/etc/sudoers.d/coi-nft`). If you decline
that sudoers rule, set:

```toml
[network]
mode = "open"
use_sudo = false
block_metadata_endpoint = false
```

With `[network] use_sudo = false`, Coi never invokes `sudo` for network operations:

- **`open` mode** runs only with `[network] block_metadata_endpoint = false`. Otherwise it fails to start, because Coi cannot block 169.254.0.0/16 (see [Open Mode](#open-mode)).
- **`learn` mode** runs only with `[network] block_metadata_endpoint = false`, and then records nothing (see [Learn Mode](#learn-mode)).
- **`restricted` / `allowlist` / `none`** modes fail fast with a clear error — they
  cannot be enforced without sudo, and Coi does not silently downgrade to
  open (fail-closed). Switch to `[network] mode = "open"` with
  `block_metadata_endpoint = false` to proceed.
- **`coi health`** reports the nft check as OK in open or learn mode with
  `[network] block_metadata_endpoint = false`, and as a warning (not a hard failure)
  if you pair `use_sudo = false` with a mode or setting that needs nft:
  restricted, allowlist, none, or open or learn mode with
  `block_metadata_endpoint = true`.
- **nft network monitoring** is skipped (it requires `sudo nft`).

The setting can only make Coi do less — it never weakens isolation. It is the
supported way to run Coi with no sudoers modification at all. A project
`./.coi/config.toml` or project profile cannot set it: Coi ignores it there
with a warning (see [Project Network Settings](#project-network-settings)).

## Configuration

```toml
# ~/.coi/config.toml
[network]
mode = "restricted"  # restricted | open | allowlist | learn | none

# Allowlist mode configuration
# Supports both domain names and raw IPv4 addresses
allowed_domains = [
    "registry.npmjs.org",  # npm package registry
    "api.anthropic.com",   # Claude API
    "platform.claude.com", # Claude Platform
]
refresh_interval_minutes = 30  # Maximum IP refresh interval; actual interval uses DNS TTL if shorter (0 to disable)
```

### Important for Allowlist Mode

- **Gateway handling**: Coi reads the gateway IP from the network that the container's `eth0` is attached to, so a container on a network other than the default one gets that network's gateway. In allowlist mode the firewall accepts it only for DHCP and a rate-limited ping, plus the ports of `[[network.hosts]]` and `[network] allowed_domains` entries that name it, unless `allow_host_access` is set (see [Container Access to Host Services](#container-access-to-host-services)); DNS to it is blocked like all DNS. The security monitor does not flag the gateway's DNS and DHCP ports (see [Security Monitoring](Security-Monitoring#process-level-threats)). You do not need to add the gateway IP to `allowed_domains`.
- **No DNS servers needed**: allowlist mode blocks all DNS from the container. Coi resolves each allowed hostname on the host and writes the addresses into the container's `/etc/hosts`, so listing `8.8.8.8`/`1.1.1.1` buys nothing. If the container runs systemd-resolved, Coi stops it until the container's next boot, so `resolvectl` does not work: names in `/etc/hosts` still resolve, and a lookup of any other name fails at once. Coi also puts `files [!SUCCESS=return]` in front of the `hosts:` modules in the container's `/etc/nsswitch.conf` (or adds a `hosts:` line if there is none), so a name not in `/etc/hosts` fails without a DNS query. When a running container that an allowlist session left this way is set up in restricted or open mode, Coi starts systemd-resolved again and removes the prefix. On a container with systemd, `coi-nss-restore.service` also removes the prefix at the next boot. Changes that packages make to the `hosts:` line meanwhile (for example `libnss-mdns`, `libnss-myhostname`) are kept.
- **Firewall rule ordering**: port-scoped accepts for private `[[network.hosts]]` entries → DNS reject → gateway DHCP accept → 169.254.0.0/16 reject (with `[network] block_metadata_endpoint`, the default) → RFC1918 + 100.64.0.0/10 reject (or private-network accept with `allow_local_network_access`) → 169.254.0.0/16 reject (with `block_metadata_endpoint = false` and without `allow_local_network_access`) → port-scoped accepts for allowlisted addresses → rate-limited ICMP echo → default reject. Traffic to the host itself goes through the input chain instead: port-scoped accepts for `[[network.hosts]]` host-address entries → DNS reject → replies on existing connections → gateway DHCP accept → rate-limited ping to the gateway → port-scoped accepts for `allowed_domains` host-address entries → reject. In both chains, each reject has a TCP reset rule ahead of it.
- Supports both domain names (`github.com`) and raw IPv4 addresses (`8.8.8.8`)
- Subdomains must be listed explicitly (`github.com` ≠ `api.github.com`)
- Domains behind CDNs may have many IPs that change frequently
- DNS failures use cached IPs from previous successful resolution
- **goose**: add the API host of your goose provider to `[network] allowed_domains` in your coi config. That is the provider's default host, unless your goose config or an env var sets another one. For a provider on another machine in a private range (such as an Ollama server on your LAN), use a `[[network.hosts]]` entry instead (see [Static Host Entries - A LAN Service in Allowlist Mode](Static-Host-Entries#a-lan-service-in-allowlist-mode)). For a provider on the host itself, see [Container Access to Host Services](#container-access-to-host-services). `models.dev` does not need an `allowed_domains` entry (see [goose](Supported-Tools#goose)).

## Project Network Settings

A project `./.coi/config.toml` or a profile under `.coi/profiles/` is untrusted (a cloned repo can supply it), so its `[network]` settings cannot weaken your setup:

- `allowed_domains` is not applied until you approve it with `coi trust` (`coi trust --profile <name>` for a profile under `.coi/profiles/`). Until then it is held, and in allowlist mode ignored with a warning naming the file and the entry count (`Warning: ignoring 3 allowed_domains entries from /repo/.coi/config.toml (not approved; run 'coi trust' or set COI_TRUST_ALL=1)`).
  - An approved list is ADDED to your own `allowed_domains`, never replacing it, and only in allowlist mode.
  - `coi trust` prints every entry and marks the literal ones that are an address of this host, in a private or link-local range, or a range wider than a /16; hostnames are not marked, because where a name points is not known from its text.
  - Adding, removing or changing an entry needs approval again; reordering does not. `coi untrust` revokes the approval (`coi untrust --profile <name>` for a profile's), `coi trust --list` shows it, and `COI_TRUST_ALL=1` approves every project's list without showing it.
  - The project's list is dropped, and not offered for approval, when a trusted source read after the project config sets `allowed_domains` itself: the file `$COI_CONFIG` points at, or one of your own profiles (such as `hardened`).
- `mode` may only match or strengthen the mode in force: `none` applies over any mode, but a project's `allowlist` or `restricted` over `none`, or its `restricted` when the mode in force is `allowlist`, is ignored with a warning. `open` and `learn` are never accepted from a project config.
- `refresh_interval_minutes` and `use_sudo` are trusted-scope only, as `allowed_ports`, `dns_servers` and `[[network.hosts]]` are: a project value is ignored with a warning.

## Egress Hardening: DNS Pinning and Port Scoping

Beyond the coarse mode choice, three composable controls narrow what a container can reach. `[network] dns_servers` and `allowed_ports` are trusted-scope only (honored from `~/.coi/config.toml` / `$COI_CONFIG`, stripped from a project `./.coi/config.toml`); a project's `allowed_domains` entries, including their `:ports` suffixes, are applied only after you approve them with `coi trust` (see [Project Network Settings](#project-network-settings)).

### DNS Resolver Pinning (`dns_servers`)

In restricted mode, pin the resolvers a container may reach on port 53, so a compromised container cannot bypass your resolver by talking straight to a public one (e.g. `8.8.8.8`):

```toml
[network]
mode        = "restricted"
dns_servers = ["192.168.1.2"]   # e.g. your Pi-hole
```

Coi accepts `:53` only to the listed IPv4 addresses and rejects every other off-box DNS query. The bridge's own resolver (the container's normal DHCP-provided DNS) travels a different path and is left untouched, so ordinary resolution keeps working with no `resolv.conf` changes. A pinned LAN resolver stays reachable on `:53` even when private networks are otherwise blocked - but on port 53 only.

- IPv4 addresses only.
- **Not valid in allowlist mode** (which blocks all DNS by design and resolves via `/etc/hosts`); Coi fails closed if you set both.
- **Caveat:** pinning `:53` only bites when port 443 is also constrained (allowlist mode, or `[network] allowed_ports`), otherwise malware can still tunnel DNS-over-HTTPS on 443.
- **Caveat:** pinning does not filter queries to the bridge's own resolver. `dig TXT example.com @1.1.1.1` is rejected, but `dig TXT example.com` goes through the container's normal DNS and still resolves, so data in a DNS record still reaches the container.

### Egress Port Allowlist (`allowed_ports`)

Restrict which destination ports the container may reach. In restricted mode this caps the otherwise-open internet egress. In allowlist mode it is the default for `[network] allowed_domains` and [`[[network.hosts]]`](Static-Host-Entries) entries that name no port: an entry with its own ports uses those instead (see [Per-Destination Ports](#per-destination-ports-allowed_domains-with-ports)). In both modes it also caps the local network opened by `allow_local_network_access` (see below). Everything else is rejected (ICMP echo still works, so `ping`/health checks are fine):

```toml
[network]
mode          = "restricted"
allowed_ports = [80, 443]   # web only; blocks SSH (22), DB ports, IoT panels, ...
```

This turns "installed a malicious package that now scans the LAN" into a far smaller problem: even reachable hosts are reachable only on the ports they legitimately need. The cap applies to the LAN too - even with `[network] allow_local_network_access = true`, the local network is reachable only on these ports (in allowlist mode, the address or range of a private `allowed_domains` entry is also reachable on that entry's own ports, see [Per-Destination Ports](#per-destination-ports-allowed_domains-with-ports)), so enabling local access does not silently reopen SSH/DB ports. Bridge-provided DNS is unaffected; add `53` if the container resolves via an off-box resolver.

### Per-Destination Ports (`allowed_domains` with `:ports`)

When destinations legitimately need different ports, scope each `[network] allowed_domains` entry individually with a `:ports` suffix - a single port, a comma list, or a `lo-hi` range:

```toml
[network]
mode = "allowlist"
allowed_domains = [
    "github.com:443",            # git/HTTPS only
    "registry.npmjs.org:80,443", # a port list
    "203.0.113.50:5000",         # one web UI, and nothing else on that host
    "198.51.100.0/24:22",        # SSH into a subnet, but only SSH
    "svc.internal:8000-8100",    # a port range
    "api.anthropic.com",         # no port -> inherits allowed_ports (else all)
]
```

Each destination is then reachable only on its own ports, which `[network] allowed_ports` neither widens nor narrows. An entry with no `:ports` inherits the global `allowed_ports` (else all ports), so existing allowlists behave unchanged. IPv4 only; a malformed port fails the session closed at startup.

A port suffix does not open a private address: an entry in a private range stays blocked as described in [Allowlist Mode](#allowlist-mode). With `[network] allow_local_network_access = true`, a suffix on an RFC1918 or 100.64.0.0/10 entry does not limit it either: local access accepts those ranges on every port, or on the global `allowed_ports` if set, and the entry's own ports are reachable as well; port 53 stays blocked in every case. To reach one LAN service only on its ports, keep local access off and use a `[[network.hosts]]` entry with `ports` (see [Static Host Entries - A LAN Service in Allowlist Mode](Static-Host-Entries#a-lan-service-in-allowlist-mode)). A 169.254.0.0/16 entry keeps its ports: when it is reachable (`allow_local_network_access = true` and `block_metadata_endpoint = false`), only its own ports are open. An entry that names an address of the host itself is the exception: the host opens it on its ports, within the limits in [Container Access to Host Services](#container-access-to-host-services).

> **Note:** With [Security Monitoring](Security-Monitoring) enabled, connections to common C2/backdoor ports (1234, 4444, 5555, 6666, 6667, 6697, 8080, 12345, 31337) are flagged even when the firewall allows them, so avoid those ports for allowlisted services. A `[network] allowed_domains` entry with a port suffix is the exception, for an address (such as `"203.0.113.5:8080"`) and for a hostname (such as `"ci.example.com:8080"`): that destination on those ports is not flagged (see [Security Monitoring → Network-Level Threats](Security-Monitoring#network-level-threats-nftables)).

### The "Internet Open, LAN Only `git.internal.example:443`" Recipe

Combined with per-host `ports` on `[[network.hosts]]` (see [Static Host Entries](Static-Host-Entries)), restricted mode can express "all internet open, and on the LAN reach only `git.internal.example:443`, resolved by my Pi-hole":

```toml
[network]
mode        = "restricted"
dns_servers = ["192.168.1.2"]

[[network.hosts]]
ip        = "192.168.1.50"
hostnames = ["git.internal.example"]
ports     = [443]
```

The allowlist-mode version - "only GitHub and Anthropic on the internet, and on the LAN only `git.internal.example:443`" - needs no `[network] dns_servers` (allowlist mode resolves names on the host and blocks DNS from the container), and `ports` is required for the LAN host:

```toml
[network]
mode            = "allowlist"
allowed_domains = ["github.com", "api.github.com", "api.anthropic.com"]

[[network.hosts]]
ip        = "192.168.1.50"
hostnames = ["git.internal.example"]
ports     = [443]
```

See [Static Host Entries - A LAN Service in Allowlist Mode](Static-Host-Entries#a-lan-service-in-allowlist-mode).

## Container Access to Host Services

In `restricted`, `allowlist` and `none` mode, Coi also filters traffic from the container to the host itself: the bridge gateway and the host's other IPv4 addresses. The host accepts from the container only:

- Replies on connections the host opened
- DHCP (UDP 67) to the gateway
- Ping to the gateway, rate-limited
- DNS (UDP/TCP 53) to the gateway, in `restricted` mode only (allowlist and none modes block all DNS)
- The ports of `[[network.hosts]]` and `[network] allowed_domains` entries that name a host address (none mode drops these entries, so it opens nothing here)

A database or dev server that listens on the host is therefore not reachable from the container. `open` mode does not filter this traffic. If Coi cannot detect the gateway, restricted, allowlist and none modes stop with a detection error and install no rules for the mode.

To reach one host service, list the host address with its ports. In allowlist mode it can be a `[network] allowed_domains` entry:

```toml
[network]
mode            = "allowlist"
allowed_domains = ["github.com", "192.168.1.10:5432"]   # 192.168.1.10 is an address of this host
```

In either mode it can be a `[[network.hosts]]` entry with `ports` (see [Static Host Entries](Static-Host-Entries)). An entry with no ports uses the global `[network] allowed_ports`; with neither, the address stays closed. In allowlist mode with `allow_local_network_access` off (the default), a private `[[network.hosts]]` address with neither is refused at setup with an explanation instead. In allowlist mode a `[[network.hosts]]` entry whose ports (or, without them, the global `allowed_ports`) include 53 or 853 is refused at setup. An `allowed_domains` entry opens its ports (or, without them, the global `allowed_ports`) except 53 and 853; if no port is left, the address stays closed. An `allowed_domains` name that resolves to a host address also stays closed: list the address itself.

Coi prints a warning for a host address that stays closed, and each of `coi shell`, `coi run`, `coi container start` and `coi container launch` prints it as it applies the rules:

- An entry that names the address and opens no port on it. The ports that count are the entry's own, else the global `allowed_ports`; in allowlist mode 53 and 853 never count. Each entry is judged on its own.
- An `allowed_domains` name that resolves to the address. Coi warns once per host address, and not at all when another entry already opens the address on at least one port. Such an entry is a literal `allowed_domains` entry for the exact address or its /32 - a wider CIDR does not count - or a `[[network.hosts]]` entry, on the ports that count above.

With `[network] allow_host_access = true` neither warning is printed: the host then answers the container whatever the entries say (allowlist mode still blocks DNS to it). `coi shell` also keeps a printed warning in the [session log](Session-Logs). A warning from a later DNS refresh is never printed: `coi shell` logs it to the session log, and the other three commands log it nowhere.

To let the container reach every service on the host, set `[network] allow_host_access` in trusted-scope config (`~/.coi/config.toml` or `$COI_CONFIG`):

```toml
[network]
allow_host_access = true   # default false
```

With `[network] allow_host_access` on, allowlist mode still blocks DNS (port 53) to the host. From a project `./.coi/config.toml` or a project profile it is ignored with a warning. When it is on in restricted or allowlist mode, the Network row of the [startup grants](Container-Lifecycle-and-Sessions#effective-grants-at-startup) shows `host services allowed (allow_host_access)`.

## Container Access to Other Containers

In `restricted`, `allowlist` and `none` mode, a container cannot reach another container on the same Incus bridge. Coi drops every frame the bridge switches to or from the container's veth, so neither container can send a frame directly to the other, and it drops a packet the host routes back onto that bridge carrying the container's own address, so routing to a sibling through the gateway does not open a path either. Both drops fail closed: if Coi cannot install them, setup aborts.

A `[[network.hosts]]` entry for the other container's address and `[network] allow_local_network_access = true` do not reopen it: they widen the routed egress rules, and these drops act at the bridge layer, which those rules do not reach. The drops cover only the container's own bridge: reaching a container on a *different* Incus bridge or subnet is left to the normal egress rules (a private `[[network.hosts]]` entry, or `allow_local_network_access`, each subject to its own limits). Containers nested inside the agent's own container (for example Docker-in-Docker) are unaffected, because that traffic never reaches the host firewall.

These drops add what `security.port_isolation` on the container's `eth0` does not cover (see [Container Operations](Container-Operations#startstopdelete)): a bridge port that does not have it, and the container's own routed path back onto the bridge.

## Host Access to Container Services

### Accessing Services from the Host

By default, Coi allows the host machine to access services running in containers. In restricted, allowlist and none mode the input chain accepts the container's replies on connections the host opened; in open mode Coi adds no input rules. Connections the container opens to the host are filtered as described in [Container Access to Host Services](#container-access-to-host-services).

For example, if a web server runs on port 3000 in the container:

```bash
# Inside container: Puma/Rails server listening on 0.0.0.0:3000
# From host: Access via container IP
curl http://<container-ip>:3000
```

### Publishing Ports on the Host's localhost

Reaching services via `<container-ip>:<port>` works, but requires looking up the IP and does not tell the agent which ports you can reach. The `[ports]` config section publishes container ports at `localhost:<port>` on the host via Incus proxy devices — and because that uses the userspace forkproxy (`bind=host`), NOT NAT rules, the nftables isolation described on this page is completely untouched: the container gains no new outbound capability. See [Port Publishing](Port-Publishing).

### Allowing Access from Entire Local Network

For development environments where you want machines on your local network to access container services (e.g., accessing containers via tmux from multiple machines), add this to your config:

```toml
[network]
allow_local_network_access = true  # Allow all RFC1918 and 100.64.0.0/10, not just gateway
```

> **Warning:** When `[network] allow_local_network_access = true`, private network traffic (RFC1918 and 100.64.0.0/10) is allowed in restricted and allowlist mode, only on the `allowed_ports` if you set them (see [Egress Port Allowlist](#egress-port-allowlist-allowed_ports)); in allowlist mode, the address or range of a private `allowed_domains` entry is also reachable on that entry's own ports. DNS (port 53) stays blocked in allowlist mode; in restricted mode with `dns_servers` set, it goes only to the pinned resolvers. A compromised AI tool can reach any machine on your local network, including internal services, NAS devices, and other development machines, and every tailnet peer (Tailscale, Headscale, NetBird) or CGNAT address in 100.64.0.0/10, wherever it is, but not another container on the agent's own Incus bridge (see [Container Access to Other Containers](#container-access-to-other-containers)). Only enable this in fully trusted environments where cross-machine access is genuinely required.

**Default behavior:** Only the host (gateway IP) can access container services. Other machines on your local network cannot, even if they are on the same subnet.

### Troubleshooting Container Access

If you see "Connection refused" when trying to access container services:

1. Verify container service is listening: `coi container exec <name> -- netstat -tlnp`
2. Check container IP: `coi list` (shows IPv4 for running containers)
3. Ensure firewall allows traffic to the bridge network

## Static Host Entries (`[[network.hosts]]`)

Need a fixed name→address mapping (a DB at `10.0.0.5`, an internal service reachable only by IP) that resolves the same way on every launch — and is reachable in a way that matches the active network mode?

**→ See [Static Host Entries](Static-Host-Entries)** for the `[[network.hosts]]` config, per-host `ports`, the per-mode reachability table, trusted-scope rules, and the runtime `coi hosts` command.

## nftables Setup

Restricted, allowlist and none modes, learn mode and open mode's cloud metadata block need nftables plus a passwordless-sudo rule for `nft`. If you hit "nft is not available or passwordless sudo is not configured":

**→ See [nftables Setup](nftables-Setup)** for the quick open-mode workaround, the install + sudoers steps, how the FORWARD-chain rules work, and orphaned-rule cleanup.

## Best Practices

1. **Use `restricted` mode by default** - It is the right balance for most work: full internet access for packages and APIs, no access to your internal network. Only switch away from it when you have a specific reason.

2. **Use `allowlist` mode for untrusted codebases** - When working in a repo you did not write or have not fully audited, constrain egress to only the services the project legitimately needs (npm, PyPI, GitHub, the project's own API). This limits what a malicious or prompted AI tool can contact.

3. **Do not add DNS servers to the allowlist** - allowlist mode resolves names on the host and blocks container DNS, so public resolvers like `8.8.8.8` and `1.1.1.1` are unnecessary.

4. **Do not use `[network] allow_local_network_access = true` without understanding the risk** - This opens all RFC1918 ranges and 100.64.0.0/10 (only on the `allowed_ports`, if set; in allowlist mode, the address or range of a private `allowed_domains` entry is also reachable on that entry's own ports). It is appropriate when running services on other machines in your network that the AI needs to reach, but it removes the lateral movement protection (except toward a container on the agent's own Incus bridge, which stays unreachable — see [Container Access to Other Containers](#container-access-to-other-containers)).

5. **Combine with security monitoring** - Network isolation is a preventive control; [Security Monitoring](Security-Monitoring) is a detective control. Use both together. Monitoring logs network events even in open mode.

6. **Clean up orphaned rules periodically** - If containers exit abnormally, nftables rules can accumulate. Run `coi clean --orphans` or add a cron job to keep rules tidy. The command asks before deleting: first about stopped containers when it finds any to delete, then about the orphaned rules when it finds any. Cron cannot answer, so a cron job removes no rules and no containers without `--force` — which deletes those stopped containers without asking (see [Container Operations → Clean Up](Container-Operations#clean-up)).

## See Also

- [Security Best Practices](Security-Best-Practices) - Recommended network settings for different risk levels
- [Security Monitoring](Security-Monitoring) - How network threats are detected and responded to
- [Configuration](Configuration) - Full network configuration reference
- [Profiles](Profiles) - Per-profile network mode settings
- [Port Publishing](Port-Publishing) - Reaching container services at `localhost:<port>` without weakening isolation
- [Static Host Entries](Static-Host-Entries) - custom `/etc/hosts` name→IP mappings with mode-aware firewall reachability
- [nftables Setup](nftables-Setup) - installing nftables + the sudoers rule for restricted, allowlist and none modes, learn mode and open mode's cloud metadata block
