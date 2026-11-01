# Command reference

> All four programs, their flags, common flows, and the exit-code contract.

<!-- meta: {"order":50,"tags":["cli","reference","exit-codes","mbregistry","mbdeploy","mbserial","mbrelay"],"updated":"2026-11-01"} -->

# Command reference

`<program> --help` and `<program> <subcommand> --help` are authoritative.
This page writes the same surface out in one place. The `--help` text
prints default paths for *the user running it*.

**Targets.** Wherever a command takes a `target`, it accepts a board's
**name**, its full **uid**, or a **short-uid** token. The client asks the
local daemon, which knows local and peer boards, and then goes to whichever
host owns the board. If a name is ambiguous, add `@host`
(`mbserial vitut@hostb`).

**Every client needs a local daemon.** `mbregistry list/unlock/rescan`,
`mbdeploy deploy/list/debug`, `mbserial` and `mbrelay` fail with exit 3 if
no `mbregistry` runs on this host. The one exception is `mbdeploy build`.

## `mbregistry`

```text
mbregistry --version
mbregistry list [--json] [--all] [-s | -n | -f | -H] [--socket PATH]
mbregistry unlock <target> --force [--socket PATH]
mbregistry rescan [--dry-run] [--json] [--socket PATH]
mbregistry service run [flags below]
mbregistry service install   (--user | --system) [--dry-run]
mbregistry service uninstall (--user | --system) [--purge] [--dry-run]
mbregistry service start|stop|restart [--user | --system] [--dry-run]
mbregistry service status
```

Deprecated, hidden from `--help`, still working: `mbregistry run` (=
`service run`) and `mbregistry install-service` (= `service install
--system` on Linux/macOS; still *the* install path on Windows).

### `list`

```text
STATE   LOCKED  NAME   UID       FIRMWARE  HOST   PORT
-----   ------  ----   ---       --------  ----   ----
free    -       tovez  9d2f8820  robot     local  /dev/ttyACM0
locked  laptop  vevav  1a2b3c4d  relay     hostb  /dev/ttyACM1
```

HOST is `local` or the owning peer's name. LOCKED is `-`, or the machine
holding the lock (the machine part of the client's lock label, e.g.
`laptop` from `laptop / robot-console`; else the owning host). The full
lock detail (kind, pid or session, label, age) is in `--json`.

| STATE | Meaning |
|---|---|
| `free` | present and unlocked |
| `locked` | someone holds it (flash, serial, relay, debug); see LOCKED |
| `no-answer` | present, but nothing announced when it was probed. Not known to be blank |
| `no-firmware` | confirmed blank: still silent after a flash-triggered re-probe |
| `gone` | unplugged / not currently enumerated |
| `peer unreachable` | owned by a peer whose daemon can't be reached right now (shown only with `--all`) |

A board that doesn't announce itself is still **named**: the daemon reads
its chip ID over SWD and derives the same five-letter name CODAL would
(e.g. `tovez`).

- `--all` also shows boards on unreachable peers. They are hidden by
  default, because you can't act on them.
- `-s/--by-state`, `-n/--by-name`, `-f/--by-firmware`, `-H/--by-host`
  sort the table and the JSON by that column (case-insensitive; UID breaks
  ties; `--by-host` puts `local` first). Default order is by UID.
- `--json` is the same data, machine-readable, including a `simulated`
  flag on every entry (see
  [Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration)).
  Use it from scripts.

### `unlock --force`

Drops a stale lock regardless of who holds it, and closes the holder's
connection so it sees EOF instead of silently losing exclusivity.
`--force` is required (there's no polite unlock). Local socket only, never
over the network. An unlocked board reports `not locked` and exits 0.

```text
$ mbregistry unlock tovez --force
mbregistry: 9d2f...: released flash lock (laptop, 12m)
```

### `rescan`

Clears cruft from this host's view and refreshes it:

1. removes local rows showing `gone`, every row of a peer that is `peer
   unreachable`, and a reachable peer's stale `gone` rows;
2. forces an immediate USB poll and asks every reachable peer for a fresh
   snapshot, so anything alive reappears at once;
3. prints what it removed, then a fresh `list`.

Locked rows are skipped and reported. Robot names are never touched. Local
socket only. `--dry-run` reports what would be removed and changes nothing;
`--json` prints one object (the summary, plus the fresh list unless
`--dry-run`).

```text
$ mbregistry rescan
removed 3 devices: 11112222, 33334444, 55556666
removed 1 unreachable peer: oldhost
skipped 1 locked: 77778888

STATE  LOCKED  NAME   UID       FIRMWARE  HOST   PORT
...
```

This replaces hand-editing the SQLite database to forget a retired host.

### `service`

| Subcommand | Does |
|---|---|
| `install (--user \| --system)` | Write the unit/plist (and, Linux `--system`, the udev rule) **and start the service**. Idempotent. `--system` needs root |
| `uninstall (--user \| --system)` | Stop and remove it. Keeps `devices.db` unless `--purge`. Exit 0 if nothing was installed |
| `start` / `stop` / `restart` | Act on the installed service without touching files. No scope flag → whichever scope is installed |
| `status` | Both scopes: installed, running, and the unit/plist path |
| `run` | The daemon itself, in the foreground (flags below) |

`--dry-run` (all but `status`/`run`) prints what would be written and run.
Linux and macOS only. On a `.deb` host use `systemctl` instead (the
package's unit is in `/usr/lib`, which `service` doesn't look at). Details:
[Linux](https://github.com/League-Microbit/mbtools/wiki/service-linux),
[macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos).

### `service run` flags and environment variables

Precedence: **flag > environment variable > default**.

| Flag | Env var | Default |
|---|---|---|
| `--socket PATH` | `MBREGISTRY_SOCKET` | per platform/user (table below) |
| `--db PATH` | `MBREGISTRY_DB` | per platform/user (table below) |
| `--interval SEC` | (none) | `2.0` (USB poll) |
| `--peer HOST[:PORT]` | (none) | none. Repeatable. PORT = peer's remote API, default 7440 |
| `--remote-port N` | `MBREGISTRY_REMOTE_PORT` | `7440` |
| `--peer-pub-port N` | `MBREGISTRY_PEER_PUB_PORT` | `7442` |
| `--peer-snapshot-port N` | `MBREGISTRY_PEER_SNAPSHOT_PORT` | `7443` |
| `--pool-port N` | `MBREGISTRY_POOL_PORT` | `7444` (relay pool; `0` = ephemeral) |
| `--names-port N` | `MBREGISTRY_NAMES_PORT` | `7445` (`/names` HTTP; `0` = ephemeral) |
| `--auth-token SECRET` | `MBREGISTRY_TOKEN` | unset, meaning no auth (see [Networking](https://github.com/League-Microbit/mbtools/wiki/networking) for the gap) |
| `--instance NAME` | `MBREGISTRY_INSTANCE` | short hostname. mDNS instance name and the HOST peers record |
| `--no-relay-pool` | (none) | pool on. Disables 7444 and `_mbrelay._tcp` |
| `--no-peering` | (none) | peering on. Skips mDNS and the ZeroMQ bus entirely |
| `--only-uid UID` / `--exclude-uid UID` | (none) | no restriction. Repeatable; partition boards between instances |
| `--ready-json` | (none) | off. One JSON line on stdout once every listener is bound |
| `--exit-with-parent` | (none) | off. Shut down cleanly when stdin hits EOF |
| `--pipe NAME` | (none) | Windows named-pipe name; ignored elsewhere |
| `--windows-service` | (none) | only for the Windows SCM `binPath=` |
| (none) | `MBREGISTRY_LOG_LEVEL` | `INFO` (`DEBUG`, `WARNING`, ...) |

The multi-instance and spawn flags are explained on
[Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration).

Default database and local API:

| Platform / user | Database | Local API |
|---|---|---|
| Linux, root | `/var/lib/mbregistry/devices.db` | `/run/mbregistry/api.sock` |
| Linux, user | `$XDG_STATE_HOME/mbregistry/devices.db` (`~/.local/state/...`) | `$XDG_RUNTIME_DIR/mbregistry/api.sock`, else `~/.cache/mbregistry/api.sock` |
| macOS, root | `/Library/Application Support/mbregistry/devices.db` | `/var/run/mbregistry/api.sock` |
| macOS, user | `~/Library/Application Support/mbregistry/devices.db` | `~/Library/Application Support/mbregistry/api.sock` |
| Windows | `%ProgramData%\mbregistry\devices.db` | `\\.\pipe\mbregistry` |

Clients look for **their own user's** socket first, then the **system**
one (root looks the other way round). `--socket` or `MBREGISTRY_SOCKET`
overrides the search.

## `mbdeploy`

```text
mbdeploy deploy <target> (--hex FILE | --repo OWNER/REPO[@TAG]) [--asset NAME]
                [--force-relay] [--reprobe-timeout SEC] [--socket PATH]
mbdeploy list [--json] [--socket PATH]
mbdeploy debug [--socket PATH] <target> -- <pyocd args...>
mbdeploy build [--clean] [--verbose] [-j N] [--build-cmd CMD]
```

- `deploy --repo OWNER/REPO` flashes the GitHub **Latest** release's hex.
  `@TAG` pins a release, and `--asset` picks a file when a release has
  several. Downloads are cached in
  `~/.cache/mbtools/hex/<owner>/<repo>/<tag>/`. Set `GITHUB_TOKEN` to
  avoid API rate limits or to reach private repos.
- `deploy --hex FILE` flashes a local `.hex`. **Universal Hex** files
  (e.g. the micro:bit out-of-box firmware) work: the right image for the
  board's MCU (V1 nRF51 or V2 nRF52) is extracted first.
- Flashing is **self-recovering**. A transient probe timeout, or "Unable
  to claim interface", is retried once. A board left read-protected by
  other firmware (CMSIS-DAP fault `0x67`, "flash erase sector failure") is
  mass-erased and reflashed. If the probe stays claimed, the error names
  the holder; on a workstation that is usually a WebUSB browser tab
  (MakeCode, python.microbit.org): close it and flash again. A flash with
  no progress for 60 s is killed.
- After flashing, `deploy` waits up to `--reprobe-timeout` (default 15 s)
  for the board to announce its new firmware.
- `deploy` **refuses** a board whose announced role looks like a
  relay/bridge unless you pass `--force-relay`.
- A board that is `gone` fails fast with `not_found` ("`<uid>` is not
  attached (last seen on `<port>`)"), never by flashing whatever is now on
  its old port.
- `list` is the same table as `mbregistry list`.
- `debug` runs pyOCD against the named board. Give `--socket` **before**
  `<target>`. Everything after `<target>` passes to pyOCD unchanged, e.g.
  `mbdeploy debug tapiz -- commander`.
- `build` runs `<python> build.py` in the current directory. It needs no
  daemon.

## `mbserial`

```text
mbserial <target> [word ...] [--reset] [--baud N] [--timeout SEC] [--socket PATH]
```

- With no words, it opens an **interactive** session.
- With words, it sends them as one line (joined with spaces, newline
  terminated), waits `--timeout` (default 2 s) for the reply, prints it, and
  exits. Example: `mbserial tapiz HELLO`.
- Connecting does **not** reset the board. `--reset` resets it on purpose
  (BREAK on Linux, reopen on macOS).
- `--baud` defaults to `115200`.
- **Radio fallback.** If no attached board answers to `<target>` and it is
  a well-formed robot name, `mbserial` reaches the robot over a free radio
  relay instead (as `mbrelay connect` would). A one-shot message becomes a
  relay `--send` line. So `mbserial vevov HELLO` works for a robot that is
  only on the radio.

## `mbrelay`

```text
mbrelay connect <robot>[@host] [--send LINE]... [--expect REGEX] [--timeout SEC]
                [--no-probe] [--escape CHAR] [--socket PATH]
mbrelay names get <name>
mbrelay names set <name> <channel> <group>
mbrelay names clear <name>
mbrelay names list
```

- `connect` picks a **free relay** (a board whose role contains
  RELAY/BRIDGE), preferring one on this host. It tunes the relay to the
  robot's channel/group and runs a PING liveness probe (skip it with
  `--no-probe`). Then it opens an interactive session; `Ctrl-]` quits
  (change it with `--escape`).
- `<robot>@<host>` pins the session to a relay owned by that peer.
- Script mode: `--send LINE` (repeatable) sends lines, then exits. Without
  `--expect` it waits for a reply (up to `--timeout`, default 8 s,
  stopping once the reply goes quiet) and reports `no response` if
  nothing arrives. `--expect REGEX` waits for a matching reply instead.
- Robot names are five letters, consonant-vowel alternating
  (`[zvgpt][uoiea][zvgpt][uoiea][zvgpt]`, e.g. `tapiz`). A name's
  channel/group is **derived** from the name. `connect` works for any
  well-formed name with no registry entry; `names set` is only needed to
  override the derived pair. `names set/clear` replicate to every peered
  host.

## Exit codes

The same for every client:

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | generic failure |
| 2 | bad command line |
| 3 | no daemon: local API socket/pipe missing or unreachable |
| 4 | no such device |
| 5 | device locked by someone else |
| 6 | a flash ran and failed |
| 7 | `mbregistry service install --user` (Linux) refused: not in `plugdev`, or the system udev rule is missing. Run the printed `sudo` commands |
| 130 | `mbdeploy` interrupted (Ctrl-C) |

## Common flows

```sh
# what's out there?
mbregistry list -n

# flash the latest release of a firmware repo to a board, wherever it is
mbdeploy deploy tapiz --repo OWNER/REPO

# ask a board (or a radio-only robot) who it is
mbserial tapiz HELLO

# drive a robot over the radio from a script
mbrelay connect tapiz --send "<command>" --expect "<reply regex>" --timeout 5

# who has this board? then take it back
mbregistry list --json | jq '.devices[] | select(.device_name=="tapiz")'
mbregistry unlock tapiz --force

# forget dead peers and unplugged boards
mbregistry rescan

# scripts: branch on exit codes, not text
mbdeploy deploy tapiz --hex build/firmware.hex; case $? in 0) ;; 5) echo busy ;; *) echo failed ;; esac
```

(Board and host names above are examples.)
