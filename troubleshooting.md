# Troubleshooting

> Diagnosis steps for agents: daemon unreachable, port in use, failed flashes, stuck locks, stale or missing peers, USB permission denied, macOS service traps.

<!-- meta: {"order":80,"tags":["troubleshooting","operations","agents"],"updated":"2026-11-01"} -->

# Troubleshooting

## First: a health check

Run on the host in question:

```sh
mbregistry --version
mbregistry service status                                        # venv installs (Linux/macOS)
systemctl is-active mbregistry                                   # Linux, any install incl. .deb
mbregistry list --all --json > /dev/null; echo "exit=$?"         # 0 = healthy, 3 = no daemon reachable
journalctl -u mbregistry -n 50                                   # Linux log; macOS: /Library/Logs/mbregistry.log
```

Exit codes: 0 ok · 1 error · 2 usage · **3 no daemon** · 4 no such device
· 5 locked · 6 flash failed · 7 `service install --user` preflight ·
130 interrupted.

The log is at INFO and records every lock acquire, refusal and release,
the advertised addresses, and peering warnings. Read it before guessing.

## Daemon not reachable (exit 3, "is the daemon running?")

1. **Is it running?** If it is in a restart loop, the log's last
   traceback says why. It is usually a port in use (next section). On
   macOS, a `dyld: Library not loaded` line means the interpreter isn't on
   the boot disk (see [Service on macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos)).
2. **Where is the client looking?** The error names the socket path.
   Clients try the **user's own** socket first, then the **system** one:
   - Linux: `$XDG_RUNTIME_DIR/mbregistry/api.sock` or
     `~/.cache/mbregistry/api.sock`, then `/run/mbregistry/api.sock`
   - macOS: `~/Library/Application Support/mbregistry/api.sock`, then
     `/var/run/mbregistry/api.sock`
   - Windows: `\\.\pipe\mbregistry`
3. **Stale per-user socket.** A client uses the first socket file that
   *exists*, even with nothing listening. A leftover per-user socket from
   a killed per-user daemon hides a healthy system daemon. Check that no
   per-user daemon runs (`pgrep -fl "mbregistry.*run"`), delete the stale
   file, and retry.
4. **Environment override.** A leftover `MBREGISTRY_SOCKET` beats
   discovery. Check with `env | grep MBREGISTRY`.
5. **Custom `--socket` on the daemon.** Pass the same `--socket` to the
   client. A private instance spawned by robot-console or a test harness
   has its own socket and is not the host's service.
6. **Socket exists, connection refused or broken pipe.** The daemon died
   uncleanly, or a second daemon replaced its socket. Restart the service;
   it recreates the socket on start.

(The error's hint still says "start it with `mbregistry run`"; the current
command is `mbregistry service run`, or better, start the service.)

## Port already in use

The daemon logs `OSError: [Errno 98] Address already in use` (Linux) or
`[Errno 48]` (macOS), and the service manager keeps restarting it.

```sh
sudo ss -ltnp | grep -E ':(7440|744[2-5])\b'                   # Linux
sudo lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(7440|744[2-5])'   # macOS/Linux
pgrep -fl "mbregistry.*run"
```

- **Usual cause: a second `mbregistry`.** A leftover foreground run, a
  `--user` service next to the `--system` one (`mbregistry service status`
  shows both), a container next to the native service, or a `.deb` next to
  an old `/opt/mbtools` unit. Stop the extra one, **then restart the real
  service.** The second daemon bound its local socket before it failed on
  7440, so it may have replaced the real daemon's socket or left a stale
  per-user one.
- If another program owns the port, move `mbregistry` with the port flags
  (see [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands))
  and do the same on **every** host.

## A flash fails

| Message / symptom | Cause | Fix |
|---|---|---|
| "could not claim the probe -- a browser tab has this board open" / "Unable to claim interface" | A WebUSB editor (MakeCode, python.microbit.org) or another program holds the CMSIS-DAP interface. It's retried once first | Close the tab or program, flash again |
| `0x67`, "flash erase sector failure" | The board is read-protected by its old firmware | Handled automatically: mass erase, then reflash. If it still fails, `mbdeploy debug <board> -- erase --mass --uid <uid>` (pyOCD args pass through unchanged, so give the uid yourself) |
| `not_found`: "`<uid>` is not attached (last seen on `<port>`)" | The board is `gone`. Another board may now be on its old port | Replug it; check `mbregistry list` |
| "pyocd flash failed" after ~60 s | No progress; the watchdog killed it | Replug; check the Nezha/board power; try again |
| Refuses a board | Its role looks like a relay/bridge | `--force-relay`, only if you mean to reflash a relay |
| Flash worked but `list` still shows the old state | Known gap: a flash over the **local** socket isn't re-probed | Replug the board (or flash it from a peer) |
| Board shows `no-firmware` | Confirmed blank after a flash-triggered re-probe | Flash real firmware |
| Board shows `no-answer` | Probed, nothing announced. May be blank or running firmware that doesn't announce. Its name still comes from the chip ID | Flash it, or ignore if that's expected |

## A board is locked and nobody is using it

```sh
mbregistry list                              # LOCKED column: which machine
mbregistry list --json | jq '.devices[] | select(.device_name=="<name>") | {lock_kind, lock_pid, lock_label, lock_since}'
journalctl -u mbregistry | grep 'lock: '     # who acquired it, when, and from where
sudo mbregistry unlock <name> --force        # run on the host that owns the board
```

Locks die with their connection, so a lock that won't go away means the
holder is still connected (a hung robot-console session, an `mbserial`
left open somewhere). `unlock --force` drops it and closes the holder's
connection. It works only on the local socket, so run it on the host in
the HOST column.

## Peers can't reach this host

Symptom: other hosts list this host's boards, but remote deploy/serial
time out or are refused.

```sh
avahi-browse -rt _mbregistry._tcp      # check the addresses and TXT addrs= for this host
journalctl -u mbregistry | grep -E 'advertising|addresses changed'
nc -vz <this-host> 7440                # from a peer
```

- **No address on the peer's subnet.** Peers connect to the first
  advertised address on one of their own subnets. If none is, they fall
  back to the first one. Make sure the hosts share a LAN.
- **Interface skipped.** The daemon ignores `docker*`, `br-*`, `veth*`,
  `virbr*`, `vmnet*`, `bridge*`, `utun*`, `tun*`, `tap*`, `tailscale*`,
  `wg*`, `zt*`, loopback, link-local and `100.64.0.0/10`. A LAN on one of
  those isn't advertised.
- **Firewall.** Open 7440/7442/7443 TCP and 5353 UDP. See
  [Networking and peering](https://github.com/League-Microbit/mbtools/wiki/networking).
- **macOS LaunchAgent.** Local Network privacy blocks it silently. Use the
  LaunchDaemon (`sudo mbregistry service install --system`).

## Stale or missing peers

- **`peer unreachable`** (visible with `mbregistry list --all`): that
  host's daemon is down or unreachable. Check it there. Rows recover by
  themselves when it comes back: the daemon resyncs on reconnect and
  retries every 30 s.
- **A retired host, or boards long gone:** run `mbregistry rescan` on each
  host that still lists them. It removes `gone` boards and every row of an
  unreachable peer, then refreshes. `--dry-run` first if you like.
- **Peer rows stay `peer unreachable` though the peer is up**, typically
  after a `rescan` ran while that link was down. Restart the daemon on
  the host showing them.
- **A peer never shows up.** Multicast is blocked (VLANs, Wi-Fi isolation)
  or ports are firewalled. Add `--peer HOST` (see
  [Networking and peering](https://github.com/League-Microbit/mbtools/wiki/networking)),
  and browse `_mbregistry._tcp` from both sides.
- **A peer shows up but its boards don't.** Its 7443 is blocked, or the
  auth tokens differ. The log has a peering warning.
- **Wrong board on a host** after boards were moved during an outage: the
  next snapshot marks them `gone` there. `rescan` forces it now.
- **No peers after a reboot until restarted.** The daemon started before
  the network was up. It re-reads its addresses every 15 s and re-announces
  when they change; if that doesn't help, restart it.

## Permission denied on USB (local clients, Linux)

Symptom: `mbserial <name>`, `mbdeploy deploy <name>` or `mbrelay connect`
against a board on **this** host fails with
`Permission denied: '/dev/ttyACM0'`, or pyOCD finds no probe or hangs.
Boards on peers are not affected, and the root daemon never is.

```sh
ls -l /dev/ttyACM*                       # want group plugdev, crw-rw----
id | grep -o plugdev                     # want: plugdev
ls /usr/lib/udev/rules.d/99-mbregistry-cmsis-dap.rules /etc/udev/rules.d/99-mbregistry-cmsis-dap.rules 2>/dev/null
```

Fix: install the rule (the `.deb` does; on a venv host run `sudo
mbregistry service install --system`), then `sudo usermod -aG plugdev
"$USER"` and **log in again** (new SSH session): group changes don't
reach existing sessions. Stopgap: `sudo mbserial ...`.

## `mbregistry service ...` problems

| Symptom | Cause / fix |
|---|---|
| `service status` says `not installed` but the daemon runs | It's a `.deb` (unit in `/usr/lib`) or a container. Use `systemctl` / `docker` |
| `service start/stop` says it worked, nothing changed (macOS) | Run without `sudo` against the system scope. Use `sudo` |
| `service install --user` exits 7 | Not in `plugdev`, or no system udev rule. Run the printed `sudo` commands, log in again, retry |
| Two daemons after installing | Both scopes installed. `service uninstall --user` (or `--system`) the one you don't want |
| `install-service` prints a deprecation notice | Use `service install --system` (Linux/macOS). On Windows it's still the way |

## Other symptoms

| Symptom | Cause / fix |
|---|---|
| Board shows `gone` | Unplugged, or USB re-enumerated. Replug. The daemon polls every 2 s (`--interval`) |
| Remote op fails `unauthorized` | That host runs with `--auth-token`. Clients can't send it (known gap) |
| `mbrelay connect` says `no response` | The robot didn't answer on its channel/group within `--timeout`. Check it's on and in range, and `mbrelay names get <name>` |
| Robot-console finds no relays | Check `avahi-browse -rt _mbrelay._tcp`. Make sure `--no-relay-pool` isn't set and 7444/7445 are open. See [Robot-console compatibility](https://github.com/League-Microbit/mbtools/wiki/robot-console) |
| Robot-console started its own registry | It found none on the standard sockets. Start the host's service, then restart robot-console |
| Windows service stops right after start (error 1053) | Its `binPath=` lacks `--windows-service`. Re-run `install-service` and use the printed `sc.exe` commands |
