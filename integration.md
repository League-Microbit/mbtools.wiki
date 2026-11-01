# Programmatic clients

> For programs that talk to mbregistry: the JSON-lines API, watch and stream, spawning a private instance, running several instances on one host, and registering simulated boards.

<!-- meta: {"order":75,"tags":["api","json","watch","stream","spawn","multi-instance","simulator","register_board"],"updated":"2026-11-01"} -->

# Programmatic clients

The full wire protocol is `docs/design/registry-api.md` in the repo. This
page is the map.

## The API

Newline-delimited JSON: one request object per line, one response per line.
Every request has an `"op"`.

| Transport | Where | Who |
|---|---|---|
| Local socket | Unix socket (paths on [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands)) or the Windows pipe `\\.\pipe\mbregistry` | clients on this host; identified by peer PID |
| Remote API | TCP 7440 | peers and remote clients; identified by session. Sees **only this host's own** boards |

| op | Local | Remote | What |
|---|---|---|---|
| `list`, `get`/`find` | ✓ | ✓ | devices; resolve by uid, short uid or name |
| `lock`, `unlock` | ✓ | ✓ | exclusive lock of kind `serial`/`relay`/`flash`/`debug`, held for the life of the connection |
| `flash` | ✓ | ✓ (via `send_hex`) | flash a hex; needs a `flash` lock on the same connection |
| `stream` | ✓ | ✓ | turn the connection into a framed byte stream to the board; needs a `serial`/`relay` lock on the same connection |
| `watch` | ✓ | ✓ | after `{"ok": true}`, one JSON line per event until the connection closes |
| `names_get/set/clear/list` | ✓ | | robot radio names; `names_get` doesn't create a row |
| `force_unlock`, `rescan` | ✓ | | operator overrides (`mbregistry unlock --force`, `mbregistry rescan`) |
| `register_board` | Unix socket only | | register a simulated board (below) |

A lock lives exactly as long as the connection that took it, so it can
never go stale after a crash. Send a `label` with `lock` (convention:
`"<machine> / <program>"`); it appears in `mbregistry list`'s LOCKED column
and in the journal.

**`watch`** is change-only: no replay on connect. Call `list`, then
`watch`, and apply events (`attach`, `detach`, `identity`, `lock_state`,
...) on top. It works the same on the local socket and on 7440, so a
client gets live updates without ZeroMQ.

## Spawning a private instance

A program that needs a registry when none is running (robot-console does
this) can start its own as a child:

```sh
mbregistry service run \
  --socket /tmp/myapp/api.sock --db /tmp/myapp/devices.db \
  --instance myapp-1234 \
  --ready-json --exit-with-parent --no-peering
```

- `--ready-json` prints exactly one line on **stdout** once every listener
  is bound; everything else goes to stderr:

  ```json
  {"ready": true, "instance": "myapp-1234", "version": "0.20261024.2",
   "socket": "/tmp/myapp/api.sock", "ports": {"remote": 7440, "pool": 7444, "names": 7445}}
  ```

  `ports` lists only what is running (`peer_pub`/`peer_snapshot` appear
  without `--no-peering`; `pool` disappears with `--no-relay-pool`). Use
  `version` (or `mbregistry --version`) for a minimum-version check.
- `--exit-with-parent` shuts down cleanly when stdin reaches EOF, i.e.
  when the parent closes its end of the pipe or dies.
- `--no-peering` keeps the instance out of the fleet entirely: no mDNS, no
  ZeroMQ. Add `--no-relay-pool` if it shouldn't advertise relays either.
- If the default TCP ports are taken (a real service is running), pass
  `--remote-port 0 --pool-port 0 --names-port 0` and read the bound ports
  from the ready line. But first prefer connecting to the running service.

## Several instances on one host

Two daemons on one host collide unless every instance gets:

- its own `--socket` (and `--db`);
- its own ports (`--remote-port`, `--peer-pub-port`, `--peer-snapshot-port`,
  `--pool-port`, `--names-port`; or `0`, or `--no-relay-pool`);
- its own `--instance` name, so they don't collide in mDNS or overwrite
  each other's rows on peers.

They still share the physical boards. Before an instance treats a USB
board as its own, it takes a same-host **claim** on its uid (a `flock` in
`<tmpdir>/mbtools/claims/`, plus `TIOCEXCL` on the serial port). The loser
skips that board and doesn't list it. Claims are released on detach or
when the process exits, so a crash leaves nothing behind. To split boards
deliberately, use `--only-uid UID` / `--exclude-uid UID` (repeatable).

## Simulated boards: `register_board`

A simulator can make a board that has no USB port look like one more local
robot to every client (`mbregistry list`, `mbdeploy`, `mbserial`,
robot-console). On the **local Unix socket only**:

```json
{"op": "register_board", "name": "tinybot", "endpoint": "127.0.0.1:41234",
 "role": "NEZHA2", "serial": "1198504156", "simulated": true}
```

- The reply carries uid `sim-<name>` and the device row
  (`port: "virtual:<name>"`, `vid_pid: "virtual"`, `simulated: true`).
- **The registering connection is the board's lifetime.** Keep it open and
  send nothing more on it; when it closes or the process dies, the board
  detaches (its lock is released and its row deleted). A registry restart
  drops every registration; re-register after reconnecting.
- Names: 2–32 characters, a letter first, then letters, digits or `-`.
  Real robot names (the five-letter CVCVC pattern) are refused
  (`name_reserved`), as is a name already registered (`name_in_use`).
- The registry routes `stream` and `flash` for the board to `endpoint`,
  which must speak the remote API's `lock`/`send_hex`/`flash` ops plus
  `stream` for uid `sim-<name>`. A stream becomes a raw byte splice; flash
  log lines and the result are relayed verbatim.
- Simulated boards **never leave the host**: they aren't sent to peers or
  shown on the remote API (7440).
