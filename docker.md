# Running in Docker

> The multi-arch ghcr.io image (Linux only): host networking, /dev bind mount with device-cgroup rules, volumes, updating.

<!-- meta: {"order":45,"tags":["docker","container","ghcr","compose","linux"],"updated":"2026-11-01"} -->

# Running in Docker

An alternative to the `.deb` or a venv for **Linux** hosts that would
rather pull and run a versioned image. It is the same `mbregistry` (plus
`mbdeploy`, `mbserial`, `mbrelay`), packaged differently. The repo's
`docs/docker.md` and `compose.yaml` are the authoritative versions.

## The image

Every `v*` release publishes `linux/amd64` and `linux/arm64` images:

```text
ghcr.io/league-microbit/mbtools:<version>
ghcr.io/league-microbit/mbtools:latest
```

The default command is `mbregistry run` (the daemon). The other three
commands are on `PATH` inside the container.

**Linux only.** Docker Desktop on macOS and Windows runs containers in a VM
with no USB passthrough and no LAN multicast, so the container could
neither see a board nor peer. Use the native install there.

## Before you start

The container and a native `mbregistry.service` want the same ports,
devices, database and socket. Run one or the other:

```sh
sudo systemctl disable --now mbregistry
```

## Run

```sh
docker run -d \
  --name mbregistry \
  --network host \
  --restart unless-stopped \
  -v /dev:/dev \
  -v /var/lib/mbregistry:/var/lib/mbregistry \
  -v /run/mbregistry:/run/mbregistry \
  --device-cgroup-rule='c 166:* rmw' \
  --device-cgroup-rule='c 189:* rmw' \
  --device-cgroup-rule='c 242:* rmw' \
  ghcr.io/league-microbit/mbtools:latest
```

or, with the repo's `compose.yaml`, `docker compose up -d`.

Why each part:

- **`--network host` is required.** Peer discovery is mDNS multicast,
  which doesn't cross a bridge network, and peers connect back to the
  address the daemon advertises, which must be the host's own. With host
  networking the ports (7440, 7442-7445) need no `-p`, and the container
  looks exactly like a native install to every peer. There is no bridged
  recipe.
- **`-v /dev:/dev` plus device-cgroup rules, not `--device`.** A
  `--device /dev/ttyACM0` grant is a snapshot of the node that existed at
  start; a replugged board gets a new node and silently disappears. A bind
  mount of all of `/dev` shows new nodes as they appear, and the cgroup
  rules allow the device classes: `166` (`ttyACM`, serial), `189` (raw USB,
  CMSIS-DAP v2) and `242` (`hidraw`, CMSIS-DAP v1).
  **The `hidraw` major is assigned dynamically.** If boards don't show up
  on a different host, check `grep hidraw /proc/devices` and adjust that
  rule. The fallback is `--privileged` (`privileged: true` in
  `compose.yaml`), which works everywhere at the cost of a far broader
  grant.
- **The two volumes** keep the database across container restarts and put
  the API socket at the path host-side clients already look for. Host
  clients (`.deb` or venv) work against the container unchanged, or run
  them inside: `docker exec mbregistry mbregistry list`.

The container runs as root, like the native service.

## Update

```sh
docker compose pull && docker compose up -d
# or
docker pull ghcr.io/league-microbit/mbtools:latest && docker rm -f mbregistry   # then re-run the docker run above
```

Pin a release by using `:<version>` instead of `:latest`.

Logs: `docker logs -f mbregistry`. Set `-e MBREGISTRY_LOG_LEVEL=DEBUG`, or
any other `MBREGISTRY_*` variable from the
[Command reference](https://github.com/League-Microbit/mbtools/wiki/commands),
with `-e`; append flags after the image name (`... mbtools:latest run
--no-relay-pool`).
