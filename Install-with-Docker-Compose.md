# Install with Docker Compose

> [!IMPORTANT]
> **Coming soon.** The image `vonode/vonode` will be published on Docker Hub with the first public
> release, v1.4.0; Docker Compose is then a supported install method next to the
> [systemd package](Install-with-systemd). This page shows how the Docker setup works.

The Docker setup runs the same node as two containers from one image, `vonode/vonode`:

- `vonode`: the core. Host network, privileged (it needs TUN/XFRM, USB and ALSA), talks to the
  modules.
- `vonode-gateway`: the unprivileged, read-only SSH service the app connects to on TCP 2222.

Image tags follow the release (`1.4.0` for `v1.4.0`, plus `latest`); images are for 64-bit x86
(amd64) hosts. Each release publishes a `docker-compose.yml` that pins its image by digest; that is
the main route below. The install package's `docker/` folder also has a setup script, described
under [Alternative: the setup script](#alternative-the-setup-script). Use one install method per
host: do not run the Docker setup next to the systemd package.

## 1. Prepare the host

Same host, module and SIM requirements as the [systemd install](Install-with-systemd). Then:

```sh
sudo systemctl disable --now ModemManager
lsusb | grep -i -E 'quectel|2c7c|qualcomm|05c6'
ls /dev/ttyUSB* /dev/cdc-wdm*
curl -fsSL https://get.docker.com | sh
sudo systemctl enable --now docker
docker compose version        # must print a Compose v2 version
```

Docker Desktop on macOS or Windows is not supported. If `lsusb` lists the module but
`/dev/ttyUSB*` is missing, run `sudo modprobe -a option qmi_wwan` and plug the module in again.

## 2. Download the Compose file

> [!NOTE]
> **The first public release, v1.4.0, has not been published yet.** It will come together with the
> Vonode app 1.4.0 on the App Store and appear on the
> [Releases](https://github.com/vonode/vonode-releases/releases) page; until then the download commands below will not work.

```sh
mkdir -p ~/vonode && cd ~/vonode
VERSION=vX.Y.Z        # replace with the release tag
BASE=https://github.com/vonode/vonode-releases/releases/download/$VERSION
curl -fLO $BASE/docker-compose.yml
curl -fLO $BASE/docker-compose.yml.sha256
sha256sum -c docker-compose.yml.sha256
```

Optional settings go into a `.env` file in the same folder, for example `TZ=Europe/London` for the
node's time zone (the default is UTC) or `VONODE_SSH_PORT=2022` to publish the SSH service on
another host port.

## 3. Start the node

```sh
sudo docker compose up -d
sudo docker compose ps
```

Docker pulls the pinned image and starts both containers; after about half a minute both show
`healthy`. The node keeps its configuration, database and logs in `config/`, `data/` and `logs/`
next to `docker-compose.yml`. On first start it creates a random administrator password; the plain
text is in `config/initial-admin-password`, readable by root only.

## 4. Open the port and pair

```sh
sudo ufw allow 2222/tcp
sudo docker compose exec vonode /app/vonode pair -c /app/config/config.yaml -host node.example.com -port 2222
```

The code is valid for five minutes and works once. See [Pairing the app](Pairing-the-app).

## Everyday operation

Run these in the folder that holds `docker-compose.yml`.

| Task | Command |
|---|---|
| Status (both healthy) | `sudo docker compose ps` |
| Logs | `sudo docker compose logs -f vonode` |
| New pairing code | `sudo docker compose exec vonode /app/vonode pair -c /app/config/config.yaml -host <address> -port 2222` |
| Restart (up to two minutes) | `sudo docker compose restart vonode` |
| Stop, keep data | `sudo docker compose down` |
| Start again | `sudo docker compose up -d` |
| Lost administrator password | `sudo docker compose stop vonode`, `sudo docker compose run --rm --no-deps vonode reset-password -c /app/config/config.yaml`, `sudo docker compose start vonode` |

> [!WARNING]
> Never run `docker compose down -v`. The `vonode_gateway-private` volume holds the SSH host key
> that paired phones pin.

## Upgrade

Download the new release's `docker-compose.yml` and `docker-compose.yml.sha256` into the same
folder and check them, then run `sudo docker compose pull` and `sudo docker compose up -d`. See
[Upgrading](Upgrading).

## Alternative: the setup script

The install package contains a `docker/` folder with `setup.sh`, `docker-compose.yml` and
`README.md`. The script checks the host, lists the modules it finds, writes `.env` and a device
override, starts both containers and shows the pairing QR code. Download, verify and extract the
package as in [Install with systemd](Install-with-systemd#2-download-and-verify), then:

```sh
cd vonode_${VERSION}_linux_amd64_commercial/docker
```

### Run setup.sh

```sh
sudo ./setup.sh --host node.example.com --image vonode/vonode@sha256:<digest>
```

- `--host`: the domain or IP the phone uses to reach the node. Without it, the script proposes the
  host's LAN address.
- `--image`: the verified `vonode/vonode@sha256:<digest>` from the release notes of a version that
  provides one. When the package already carries its verified image, leave it out. Mutable tags
  are refused unless you add `--allow-tag`. Without a default image and without `--image`, the
  script stops with exit code 2.

The script:

1. checks Linux/amd64, root, Docker and Compose, and warns when ModemManager is running;
2. lists the detected modules and their device nodes;
3. creates `config/`, `data/` and `logs/` (mode 0700, root), writes `.env` and
   `docker-compose.override.yml`, and on the first run copies the configuration template into
   `config/config.yaml`;
4. pulls the image, starts both containers and waits until both are healthy (about half a minute
   on a first start);
5. prints where the initial administrator password is (`config/initial-admin-password`, root only)
   and shows the pairing QR code.

Open TCP 2222 on the host firewall (`sudo ufw allow 2222/tcp`). Re-running `sudo ./setup.sh` keeps
your configuration and data.

#### Files

| File | Purpose |
|---|---|
| `setup.sh` | One-step setup; re-run it any time |
| `docker-compose.yml` | The two services, named volumes and bind mounts. Do not edit the managed values; `.env` carries them |
| `.env` (generated) | Image reference, SSH port, time zone, pairing address, device mode. Lines you add are kept |
| `docker-compose.override.yml` (generated) | The device mapping; rewritten on every run |
| `config/`, `data/`, `logs/` | Configuration, SQLite database and logs. Back them up together |

#### Options

```text
--image <ref>      --allow-tag      --host <address>   --port <n>   --public-port <n>
--admin-port <n>   --tz <zone>      --dir <path>       --bind-dev   --devices   --no-devices
--no-pull          --no-start       --no-pair          --uninstall  --purge   --yes
```

`./setup.sh --help` explains each one. Exit codes: 0 ok, 1 runtime failure, 2 bad usage, 3 host
requirement not met.

### Device mapping

| Mode | What the core sees | When to re-run `setup.sh` |
|---|---|---|
| default (`/dev` bind) | The whole `/dev`, so hot-plugged and re-enumerated modules appear by themselves | Not needed for module changes |
| `--devices` | Only the module device nodes present at setup time (`/dev/ttyUSB*`, `/dev/cdc-wdm*`, plus `/dev/net/tun` and `/dev/snd`) | After plugging in, moving, replacing or resetting a module |
| `--no-devices` | Nothing (hosts without a module, tests) | |

The chosen mode is remembered in `.env` (`VONODE_DEVICE_MODE`).

### Everyday operation with the setup script

| Task | Command |
|---|---|
| Added or moved a module (`--devices` mode) | `sudo ./setup.sh` |
| Stop, keep data | `sudo ./setup.sh --uninstall` |
| Remove everything | `sudo ./setup.sh --uninstall --purge` |
| Upgrade | `sudo ./setup.sh --image vonode/vonode@sha256:<digest>` with the new verified digest |
