# Networking and peering

> Ports, mDNS services, --peer, the auth token and its gap, advertised addresses, and firewall rules.

<!-- meta: {"order":60,"tags":["networking","mdns","zeroconf","zeromq","peering","firewall","auth"],"updated":"2026-09-24"} -->

# Networking and peering

## Ports

All listeners bind **all interfaces**. All ports are unprivileged. None can
be switched off, except the relay pool (`--no-relay-pool`).

| Port | Proto | Purpose | Override |
|---|---|---|---|
| (local) | Unix socket / Windows named pipe | Local query/control API for clients on the same host | `--socket`, `MBREGISTRY_SOCKET` |
| **7440** | TCP | Remote API: peers and remote `mbdeploy`/`mbserial`/`mbrelay` reach this host's boards here | `--remote-port`, `MBREGISTRY_REMOTE_PORT` |
| **7442** | TCP | Peering event bus (ZeroMQ PUB) | `--peer-pub-port`, `MBREGISTRY_PEER_PUB_PORT` |
| **7443** | TCP | Peering snapshot (ZeroMQ REQ/REP) | `--peer-snapshot-port`, `MBREGISTRY_PEER_SNAPSHOT_PORT` |
| **7444** | TCP | Robot-console relay pool | none; `--no-relay-pool` disables it |
| **7445** | HTTP | Robot-console `/names` API | none; always on |
| 5353 | UDP | mDNS | n/a |

Keep **every host on the same port numbers**. Explicit `--peer` links
assume the peer uses this host's 7442/7443.

## mDNS services

| Service | Instance | Advertised by |
|---|---|---|
| `_mbregistry._tcp` | host name | every `mbregistry`. TXT carries its remote/peering ports |
| `_mbrelay._tcp` | host name | the relay pool (unless `--no-relay-pool`). SRV port 7444, TXT `registry=7445` |

mDNS is built in (python-zeroconf). It doesn't need Avahi or Bonjour and
coexists with both. To inspect:

```sh
avahi-browse -rt _mbregistry._tcp        # Linux, package avahi-utils
avahi-browse -rt _mbrelay._tcp
dns-sd -B _mbregistry._tcp               # macOS
dns-sd -L <instance> _mbregistry._tcp    # macOS: resolve one
```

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
5. If a peer's link drops, its boards show **`peer unreachable`**. The
   rows are kept, never deleted. On reconnect the snapshot is fetched
   again.

Every pair of hosts needs two-way reachability on 7440/7442/7443, plus
multicast UDP 5353 for discovery.

## `--peer`: when mDNS can't reach

When multicast doesn't cross between hosts (VLANs, VPNs, Wi-Fi client
isolation), add explicit peers:

```sh
mbregistry run --peer host-a --peer host-b.example.org:7440
```

- `PORT` is the peer's **remote API** port. The default is 7440.
- The peer's 7442/7443 are **assumed to equal this host's own**. A peer
  on different peering ports can only be found through mDNS.
- `--peer` adds to mDNS; it doesn't replace it. It is repeatable.
- For a service, set it through a systemd drop-in or the launchd plist.
  See the service pages.

## Which address a host advertises

The daemon advertises the IPv4 address its **default route** would use.
It finds this with a UDP `connect`, which sends no packets. A host with
**no default route** advertises its first real interface address instead,
skipping:

- loopback and link-local addresses;
- interfaces named `docker*`, `br-*`, `veth*`, `virbr*`, `vmnet*`,
  `bridge*`, `utun*`, `tun*`, `tap*`.

It never advertises the `127.0.1.1` that Debian maps the hostname to. That
was a real failure mode on hosts without a default route, fixed in builds
after `v0.20260924.2`.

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
socket is mode `0666`, so any local user can do the same.

## Firewall

Inbound on each board host: TCP **7440, 7442, 7443**. Add TCP **7444,
7445** if robot-console uses this host's relays. Allow UDP **5353**.

```sh
# ufw (Ubuntu/Debian)
sudo ufw allow 7440/tcp && sudo ufw allow 7442:7445/tcp && sudo ufw allow 5353/udp

# firewalld
sudo firewall-cmd --permanent --add-port=7440/tcp --add-port=7442-7445/tcp --add-service=mdns
sudo firewall-cmd --reload

# macOS Application Firewall (only if enabled)
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add /opt/mbtools/bin/python
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp /opt/mbtools/bin/python
#   (the venv python is a symlink; if needed, also add: realpath /opt/mbtools/bin/python)
```

```powershell
# Windows, Administrator
New-NetFirewallRule -DisplayName "mbregistry TCP" -Direction Inbound -Protocol TCP -LocalPort 7440,7442,7443,7444,7445 -Action Allow
New-NetFirewallRule -DisplayName "mbregistry mDNS" -Direction Inbound -Protocol UDP -LocalPort 5353 -Action Allow
```

To test from another host: `nc -vz <host> 7440` (and 7442, 7443).
