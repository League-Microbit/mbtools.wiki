# Networking and peering

> Ports, mDNS services, multi-address advertising, how peers drop and recover, --peer, the auth token and its gap, and firewall rules.

<!-- meta: {"order":60,"tags":["networking","mdns","zeroconf","zeromq","peering","firewall","auth"],"updated":"2026-11-01"} -->

# Networking and peering

## Ports

All listeners bind **all interfaces**. All ports are unprivileged.

| Port | Proto | Purpose | Override |
|---|---|---|---|
| (local) | Unix socket / Windows named pipe | Local query/control API for clients on the same host | `--socket`, `MBREGISTRY_SOCKET` |
| **7440** | TCP | Remote API: peers, remote `mbdeploy`/`mbserial`/`mbrelay`, and robot-console reach this host's boards here | `--remote-port`, `MBREGISTRY_REMOTE_PORT` |
| **7442** | TCP | Peering event bus (ZeroMQ PUB) | `--peer-pub-port`, `MBREGISTRY_PEER_PUB_PORT` |
| **7443** | TCP | Peering snapshot (ZeroMQ REQ/REP) | `--peer-snapshot-port`, `MBREGISTRY_PEER_SNAPSHOT_PORT` |
| **7444** | TCP | Robot-console relay pool (compat) | `--pool-port`, `MBREGISTRY_POOL_PORT`; `--no-relay-pool` disables it |
| **7445** | HTTP | Robot-console `/names` API (compat) | `--names-port`, `MBREGISTRY_NAMES_PORT`; always on |
| 5353 | UDP | mDNS | n/a |

`--no-peering` turns off 7442/7443 and mDNS altogether (for a private,
spawned instance). Any port can be `0` for an ephemeral port; the mDNS
records always carry the port actually bound.

Keep **every host on the same port numbers**. Explicit `--peer` links
assume the peer uses this host's 7442/7443.

## mDNS services

| Service | Instance | Advertised by |
|---|---|---|
| `_mbregistry._tcp` | `--instance`, else host name | every `mbregistry` (unless `--no-peering`). TXT carries its remote/peering ports and `addrs` |
| `_mbrelay._tcp` | `--instance`, else host name | the relay pool (unless `--no-relay-pool`). SRV port = pool port (7444), TXT `registry=<names port>` (7445) |

mDNS is built in (python-zeroconf). It doesn't need Avahi or Bonjour and
coexists with both. To inspect:

```sh
avahi-browse -rt _mbregistry._tcp        # Linux, package avahi-utils
avahi-browse -rt _mbrelay._tcp
dns-sd -B _mbregistry._tcp               # macOS
dns-sd -L <instance> _mbregistry._tcp    # macOS: resolve one
```

## Which addresses a host advertises

A host advertises **every real LAN IPv4 address** it has, on both
`_mbregistry._tcp` and `_mbrelay._tcp`, wired interfaces before Wi-Fi.
The preference order is also in the `addrs` TXT key. A browsing peer (and
robot-console) connects to the first advertised address that is on one of
**its own** subnets, so a multi-homed host (a Pi with `eth0` and `wlan0`,
or a laptop on two networks) is reached on the network the peer can
actually route to.

Skipped:

- loopback, link-local, and carrier-grade NAT (`100.64.0.0/10`, i.e.
  Tailscale-style overlays);
- interfaces named `docker*`, `br-*`, `veth*`, `virbr*`, `vmnet*`,
  `bridge*`, `utun*`, `tun*`, `tap*`, `tailscale*`, `wg*`, `zt*`.

It never advertises the `127.0.1.1` that Debian maps the hostname to.

**Addresses are re-read every 15 s.** When they change (Wi-Fi roams, DHCP
hands out a new lease), the daemon re-announces both services with the new
addresses and logs a WARNING `this host's addresses changed (old -> new)`.
A moment with no LAN address at all (Wi-Fi reconnecting) keeps the old
list. The start-up log line ends `advertising <addrs>`.

## How peering works

1. Each daemon advertises `_mbregistry._tcp` and browses for others.
2. For each peer found, it subscribes to the peer's event bus (7442), then
   requests a full snapshot (7443) of the peer's local boards and robot
   names.
3. After that, attach/detach, identity, lock and name changes stream over
   the event bus. `mbregistry list` shows peer boards with HOST = the
   peer's name.
4. A client acting on a peer's board opens TCP to **that peer's 7440**.
   The peer's root daemon does the USB work, so the client needs no local
   USB permissions.

### When a peer drops, and how it comes back

- A link that drops, or a **snapshot request that times out** (a peer
  that was already down when this daemon started), marks the peer
  unreachable. Its boards show `peer unreachable` and are hidden from
  `mbregistry list` unless you pass `--all`.
- When ZeroMQ reconnects on its own, the daemon re-fetches the snapshot and
  marks the peer reachable. As a backstop it retries every dropped link
  every 30 s, so a peer whose mDNS record never changed still comes back.
- A fresh snapshot marks that peer's boards that are missing from it as
  `gone`, so a board unplugged or moved during an outage doesn't stay
  listed on its old host.
- Rows of a dead peer are kept until you run `mbregistry rescan`, which
  removes them (and `gone` boards).

Every pair of hosts needs two-way reachability on 7440/7442/7443, plus
multicast UDP 5353 for discovery.

## `--peer`: when mDNS can't reach

When multicast doesn't cross between hosts (VLANs, VPNs, Wi-Fi client
isolation), add explicit peers:

```sh
mbregistry service run --peer host-a --peer host-b.example.org:7440
```

- `PORT` is the peer's **remote API** port. The default is 7440.
- The peer's 7442/7443 are **assumed to equal this host's own**. A peer
  on different peering ports can only be found through mDNS.
- `--peer` adds to mDNS; it doesn't replace it. It is repeatable.
- For a service, set it through a systemd drop-in or the launchd plist.
  See the service pages.

## Auth token

`--auth-token SECRET` (or `MBREGISTRY_TOKEN`) requires the secret on:

- remote API connections (7440);
- peering snapshot requests (7443).

It is **not** checked on the event bus (7442), the relay pool (7444) or the
`/names` API (7445). It is unset by default.

> **Known gap:** `mbdeploy`, `mbserial` and `mbrelay` cannot send a token.
> On a token-protected host, **remote** deploy/serial/relay fail as
> `unauthorized`. Local use and `mbregistry list` still work. Every peer
> must share the same token, or snapshots are refused and peers silently
> don't sync. Leave the token unset unless you only need host-to-host
> sync.

Without a token, **the LAN is the trust boundary**. Anyone who can reach
7440 can lock, flash and open serial on that host's boards. The local
socket is mode `0666`, so any local user can do the same, including
`unlock --force`, `rescan` and `register_board`, which exist only on the
local socket.

## Firewall

Inbound on each board host: TCP **7440, 7442, 7443**. Add TCP **7444,
7445** if anything still uses this host's relay pool or `/names` API. Allow
UDP **5353**. A client-only host that doesn't peer needs no inbound ports.

```sh
# ufw (Ubuntu/Debian)
sudo ufw allow 7440/tcp && sudo ufw allow 7442:7445/tcp && sudo ufw allow 5353/udp

# firewalld
sudo firewall-cmd --permanent --add-port=7440/tcp --add-port=7442-7445/tcp --add-service=mdns
sudo firewall-cmd --reload

# macOS Application Firewall (only if enabled): allow the daemon's interpreter
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add /opt/mbtools/venv/bin/python
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp /opt/mbtools/venv/bin/python
#   (the venv python is a symlink; if needed, also add: realpath /opt/mbtools/venv/bin/python)
```

```powershell
# Windows, Administrator
New-NetFirewallRule -DisplayName "mbregistry TCP" -Direction Inbound -Protocol TCP -LocalPort 7440,7442,7443,7444,7445 -Action Allow
New-NetFirewallRule -DisplayName "mbregistry mDNS" -Direction Inbound -Protocol UDP -LocalPort 5353 -Action Allow
```

To test from another host: `nc -vz <host> 7440` (and 7442, 7443).

A Mac LaunchAgent can't peer at all because of Local Network privacy,
whatever the firewall says. See
[Service on macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos).
