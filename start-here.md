# Start here

> What mbtools is, its four programs, which page answers what, and the known gaps.

<!-- meta: {"order":0,"tags":["micro:bit","registry","daemon","mdns","agents"],"updated":"2026-11-01"} -->

# mbtools

`mbtools` finds, flashes and talks to BBC micro:bits attached to any host in
a fleet. Each host runs one daemon, `mbregistry`. The daemon watches USB,
identifies each board by what its firmware announces (or, for a board that
says nothing, by its chip ID over SWD), and keeps a SQLite device database.
It grants exclusive locks so two tools never use one board at once, and it
peers with the other hosts' daemons over mDNS and ZeroMQ. The client
programs then address a board **by name**, wherever it is plugged in.

Source: <https://github.com/League-Microbit/mbtools>. The repo's
`docs/service.md` holds most of the same operational material on a single
page; `docs/docker.md` covers the container; `docs/design/registry-api.md`
is the wire protocol.

It replaces the older `mbdeploy serve` daemon and the standalone `mbrelay`
relay server. Robot-console is now a native `mbregistry` client, and the
old relay-pool / `/names` contract is still served for anything that hasn't
moved (see [Robot-console compatibility](https://github.com/League-Microbit/mbtools/wiki/robot-console)).

> **The machines are documented elsewhere.** This wiki contains no
> hostnames, IP addresses, SSH details or per-host install state. Those
> are on the internal **Robot Garage wiki** at
> **<http://robot-garage.home/>**, which is reachable **only from the garage
> LAN**.

## The four programs

| Program | What it does | Typical command |
|---|---|---|
| `mbregistry` | The daemon (`service run`), its service manager (`service install/start/stop/status`), and the operator tools `list`, `unlock --force`, `rescan` | `mbregistry list` |
| `mbdeploy` | Flash firmware to a board by name, from a GitHub release or a local `.hex` (plain or Universal Hex) | `mbdeploy deploy <name> --repo OWNER/REPO` |
| `mbserial` | Raw serial session (or one-shot message) to a board by name; falls back to a radio relay for a robot that isn't plugged in | `mbserial <name> HELLO` |
| `mbrelay` | Talk to a robot through a micro:bit radio relay; manage robot names | `mbrelay connect <robot>[@host]` |

Run **one** `mbregistry` per host. (Several can share a host if each gets
its own ports, socket and `--instance`; see
[Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration).)
The clients find the daemon on their own: first the running user's own
daemon, then the system (root) one.

## Which page answers what

| Question | Page |
|---|---|
| How do I install it? Why not `pip install mbtools`? | [Installing mbtools](https://github.com/League-Microbit/mbtools/wiki/install) |
| How do I run the daemon at boot on a Pi / Ubuntu box? | [Service on Linux](https://github.com/League-Microbit/mbtools/wiki/service-linux) |
| ...on a Mac? | [Service on macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos) |
| ...on Windows? | [Service on Windows](https://github.com/League-Microbit/mbtools/wiki/service-windows) |
| ...in a container? | [Running in Docker](https://github.com/League-Microbit/mbtools/wiki/docker) |
| Where are the database and socket? What flags and env vars exist? | [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands) |
| What does each command do? What are the exit codes? | [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands) |
| Which ports? How do hosts find each other? Firewall? Auth? | [Networking and peering](https://github.com/League-Microbit/mbtools/wiki/networking) |
| How does robot-console find relays and boards? | [Robot-console compatibility](https://github.com/League-Microbit/mbtools/wiki/robot-console) |
| I'm writing a program (or simulator) that talks to the registry | [Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration) |
| Something is broken | [Troubleshooting](https://github.com/League-Microbit/mbtools/wiki/troubleshooting) |

## Quick orientation for agents

```sh
mbregistry --version            # e.g. "mbregistry 0.20261024.2"
mbregistry service status       # venv installs: both scopes, installed? running? (.deb: systemctl status mbregistry)
mbregistry list                 # every board this host and its reachable peers know about
mbregistry list --all --json    # also boards on unreachable peers, machine-readable
echo $?                         # 3 = no daemon reachable, see Troubleshooting
journalctl -u mbregistry -f     # Linux service log (INFO, including every lock)
```

`<program> --help` and `<program> <subcommand> --help` are always
authoritative. **The code is normative.** Where this wiki and the source
disagree, the source wins.

## Known gaps

1. **Clients cannot send the auth token.** `mbregistry service run
   --auth-token` (or `MBREGISTRY_TOKEN`) protects the remote API and
   peering snapshots. `mbdeploy`, `mbserial` and `mbrelay` have no way to
   present a token, so on a token-protected host **remote**
   deploy/serial/relay fail as unauthorized. The token is unset by default.
   Leave it that way unless you only need peer-to-peer sync.
2. **Windows is not hardware-verified**, and `mbregistry service ...` is
   not supported there; `mbregistry install-service` is still the Windows
   install path.
3. **A flash over the local socket isn't re-probed.** After `mbdeploy
   deploy` to a board on *this* host, `mbregistry list` can keep showing
   the old state (e.g. `no-firmware`) for minutes, and the journal has no
   flash-lock lines for it. Flashes through the remote API (from a peer, or
   from robot-console) are re-probed normally. Replugging the board fixes
   the row.
4. **`service start`/`stop` without root can claim success on macOS.** Run
   against the system LaunchDaemon without `sudo`, `stop`/`start` have been
   seen to print "stopped/started the system service" while doing nothing.
   Use `sudo` for the system scope.
5. **`rescan` can orphan a peer's rows.** If `rescan` purges a peer while
   its link is down, the peer's boards can come back listed as `peer
   unreachable` after the link recovers. Restarting the daemon clears it.
6. **`mbregistry service ...` doesn't see the `.deb`'s unit.** The package
   installs into `/usr/lib/systemd/system`; `service status` looks only in
   `/etc`, so it says `not installed` and `start/stop/restart` refuse. Use
   `systemctl` on `.deb` hosts, and don't run `service install --system`
   there.
7. **The relay pool and `/names` API are still on by default.** They're
   compatibility shims; they will default to off once nothing depends on
   them.

## Notes for whoever edits this next

- **No machine specifics here, ever.** Hostnames, IPs, users and per-host
  paths belong on the Robot Garage wiki. This wiki is world-readable.
- Each page starts with `# Title`, a `> blurb` line and a `<!-- meta: -->`
  comment. Update `updated` when you change a page, and add new pages to
  `Home.md`. Don't create a page named `index`.
