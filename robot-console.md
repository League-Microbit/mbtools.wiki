# Robot-console compatibility

> How robot-console uses mbregistry: the native client (watch, stream, spawn), and the relay pool (7444) and /names API (7445) it still uses for relays.

<!-- meta: {"order":70,"tags":["robot-console","relay","mbrelay","mdns","http","compatibility"],"updated":"2026-11-01"} -->

# Robot-console compatibility

Robot-console talks to `mbregistry` in two ways.

| For | Robot-console uses | mbregistry side |
|---|---|---|
| USB boards, local and on peers | the **native protocol**: `list`, `watch`, `lock`, `stream`, `flash` | local socket, and each owning host's remote API (7440) |
| Radio relays | the legacy **relay pool** over `_mbrelay._tcp` | pool on 7444, advertised over mDNS |
| Robot radio names | the legacy **`/names` HTTP API** | 7445, from the `_mbrelay._tcp` TXT `registry=` |

So **keep the relay pool on** on any host whose relays robot-console
should use. Both compat listeners will default to off once nothing needs
them.

## The native client

Current robot-console needs **mbregistry `0.20260924.7` or newer**: the
release that added `watch`, lock labels, `stream` on the local socket and
`--version`. It checks `mbregistry --version` and refuses an older one.

- **Finding a registry.** It tries `$ROBOT_CONSOLE_MBREGISTRY`, then the
  standard client sockets (your own, then the system one), then a registry
  it spawned earlier. If none answers, it **spawns its own** private
  instance (`--ready-json --exit-with-parent --no-peering` on its own
  socket), which exits when robot-console does. See
  [Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration).
  On a board host, run the real service so robot-console shares it instead
  of starting a second one.
- **Locks are labelled** `<machine> / robot-console`, so `mbregistry list`
  shows the machine in the LOCKED column, and the journal's lock lines
  name it. A stale robot-console lock can be cleared with `mbregistry
  unlock <board> --force`.
- **Flashing** goes through the registry's flash op, which uses the same
  self-recovering logic as `mbdeploy` (retry on a transient probe error,
  mass erase on a read-protected board, a named holder when a browser tab
  has the probe).
- A stream on a board that is unplugged, or whose port now belongs to
  another board, is closed by the registry within about a second; it is
  never fed the new board's bytes.

## The relay pool (TCP 7444)

On each new TCP connection:

1. The pool picks a **free local relay**: role contains RELAY or BRIDGE,
   connected, unlocked. It takes a `relay` lock on it.
2. It resets and normalizes the relay to factory defaults and verifies it.
   It then sends the board's announcement line (e.g.
   `DEVICE:RADIOBRIDGE:relay:<name>:<id>`) followed by `\r\n`.
3. After that the connection is a **raw, transparent byte pipe** to the
   relay until the client disconnects.
4. On disconnect it restores the relay's stored defaults and releases the
   lock. **Reconnecting resets the relay.** Pool connections have no
   BREAK, and clients rely on this behaviour instead.

The pool only serves **this host's own** relays, never a peer's. If no
relay is free, the client gets one comment line and the connection closes:

```text
# ERROR: no relay available (3 devices, 3 in use)
```

`_mbrelay._tcp` carries **every LAN address** of the host, like
`_mbregistry._tcp`, so robot-console on another subnet picks the one it
can reach. Hosts without relays should run `--no-relay-pool`, which also
stops them advertising `_mbrelay._tcp`.

| | Legacy `mbrelay.service` | `mbregistry` |
|---|---|---|
| mDNS | `_mbrelay._tcp` | `_mbrelay._tcp` (same) |
| Pool port (SRV) | 8760 | **7444** (`--pool-port`) |
| Names API (TXT `registry=`) | 8761 | **7445** (`--names-port`) |

## The names API (HTTP 7445)

Maps a robot name to its radio `(channel, group)`. Always on, **no
authentication**.

| Request | Effect | Response |
|---|---|---|
| `GET /names/<name>` | Look up. **If the name is unknown, derives and stores it**. There is no read-only peek over HTTP | `200 {"channel": n, "group": n, "source": "derived"\|"registry"}` |
| `PUT /names/<name>` with body `{"channel": 12, "group": 4}` | Explicit assignment | `200`, same shape |
| `DELETE /names/<name>` | Drop the explicit entry; re-derives | `200`, same shape (the fresh derived value) |

- Names must be five letters, `[zvgpt][uoiea][zvgpt][uoiea][zvgpt]`.
  Anything else gets `400`.
- `PUT` accepts channel `0-83` and group `0-255`, the range the relay's
  `!CG` accepts. Out of range gets `400`, never a silent clamp.
- Every write (including the first derive-on-GET) **replicates to all
  peered hosts**.
- `mbrelay names get/set/clear/list` edit the same registry through the
  local daemon, not over HTTP. Native clients use `names_get`, which
  doesn't create a row.

## Checking a host

From another machine on the LAN:

```sh
avahi-browse -rt _mbrelay._tcp            # expect port 7444, TXT registry=7445, every LAN address
curl -s http://<host>:7445/names/<name>   # {"channel": ..., "group": ..., "source": ...}
nc <host> 7444                            # expect a DEVICE:RADIOBRIDGE:... banner, then type ? for status
mbregistry list -H                        # boards robot-console can see through this host
```

Every new `nc` connection should show a fresh banner and factory-default
tuning.

If robot-console was running during a host's cutover and its relay link
seems stuck on the old port, restart robot-console. That forces a fresh
mDNS discovery.
