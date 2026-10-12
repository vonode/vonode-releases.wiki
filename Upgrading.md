# Upgrading

> [!NOTE]
> **The first public release, v1.4.0, has not been published yet.** It will come together with the
> Vonode app 1.4.0 on the App Store and appear on the
> [Releases](https://github.com/vonode/vonode-releases/releases) page; until then the download commands below will not work.

New versions are published on the
[Releases](https://github.com/vonode/vonode-releases/releases) page. Read the release notes
first.

## Back up first

In the app, open **More › Backup & restore**, create a backup and download it. A backup carries messages,
call history and the node's subscription binding; keep it private.

## In the app

Nodes installed with the systemd package offer signed updates in the app under **More › Software
update**. The node downloads the new program from this repository's releases and checks its Ed25519
signature before it installs it. Docker nodes are updated by changing the image (see below); the app
does not update the program inside a container.

## systemd package

Download and verify the new package, then run its installer over the old one:

```sh
VERSION=vX.Y.Z        # replace with the new release tag
BASE=https://github.com/vonode/vonode-releases/releases/download/$VERSION
curl -fLO $BASE/vonode_${VERSION}_linux_amd64_commercial.tar.gz
curl -fLO $BASE/vonode_${VERSION}_linux_amd64_commercial.tar.gz.sha256
sha256sum -c vonode_${VERSION}_linux_amd64_commercial.tar.gz.sha256
tar -xzf vonode_${VERSION}_linux_amd64_commercial.tar.gz
cd vonode_${VERSION}_linux_amd64_commercial
sudo ./install.sh
systemctl status vonode vonode-gateway
```

Your configuration, database and SSH host key are kept, so paired phones keep working. A restart
takes up to two minutes because the node de-registers Wi-Fi calling first.

## Docker

> The commercial Docker image is not published yet; see
> [Install with Docker Compose](Install-with-Docker-Compose).

In the folder that holds `docker-compose.yml`, download the new release's Compose file, check it
and start the new image:

```sh
VERSION=vX.Y.Z        # replace with the new release tag
BASE=https://github.com/vonode/vonode-releases/releases/download/$VERSION
curl -fLO $BASE/docker-compose.yml
curl -fLO $BASE/docker-compose.yml.sha256
sha256sum -c docker-compose.yml.sha256
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

If you installed with the setup script, run `sudo ./setup.sh --image vonode/vonode@sha256:<digest>`
with the new verified digest from the release notes in the package's `docker/` folder instead.

Both containers always run the same image. Never run `docker compose down -v`.

## Move to new hardware

1. In the app, create a backup on the old node and download it.
2. Install the node on the new machine and pair the app with it.
3. In the app, import the backup, restore it and restart the node.

The backup carries the node's subscription binding, so the new node unlocks without a new purchase,
and it keeps the number already chosen for the free plan. Restoring a backup on new hardware counts
as one of the 3 moves allowed in 30 days. Do not keep running the old node with
the same data.
