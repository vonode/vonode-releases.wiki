<p align="center"><img src="https://raw.githubusercontent.com/vonode/vonode-releases/main/assets/logo.png" width="96" height="96" alt="Vonode logo"></p>

# Vonode node wiki

> [!NOTE]
> **The first public release, v1.4.0, has not been published yet.** It will come together with the
> Vonode app 1.4.0 on the App Store and appear on the
> [Releases](https://github.com/vonode/vonode-releases/releases) page; until then the download commands in this wiki will not work.

Vonode turns a Linux computer with cellular modules into a private node. The Vonode app for
iPhone and iPad reads and sends SMS, makes and answers calls over Wi-Fi calling, switches eSIM
profiles and turns on Wi-Fi calling per SIM, all through hardware you run yourself.

This wiki covers installing and running the **node software**. Release files are on the
[Releases](https://github.com/vonode/vonode-releases/releases) page; the illustrated
guide is at [vonode.cc/install](https://vonode.cc/install/).

## Pages

| Page | What it covers |
|---|---|
| [Install with systemd](Install-with-systemd) | The recommended install for this release: download, verify, `install.sh`, first start |
| [Install with Docker Compose](Install-with-Docker-Compose) | The Compose file from each release, or the setup script (coming soon: the image is not published yet) |
| [Pairing the app](Pairing-the-app) | Pairing QR code, ports and VPN, free plan or subscription, more phones |
| [Upgrading](Upgrading) | In-app updates, package upgrades, Docker upgrades, backups and moving to new hardware |
| [Troubleshooting](Troubleshooting) | Modules not detected, connection problems, Wi-Fi calling, Docker health |
| [Supported hardware](Supported-hardware) | Host and module summary; the full list is on the website |
| [FAQ](FAQ) | Common questions |

## Quick start

1. Check your [hardware](https://vonode.cc/hardware/): a 64-bit x86 Linux computer, a supported
   Quectel module and a SIM.
2. Install the node with the [systemd package](Install-with-systemd).
3. Show the pairing QR code and scan it in the Vonode app ([Pairing the app](Pairing-the-app)).
4. Choose your free number, or subscribe in the app to unlock every feature on the node.

## Help

- Support: [support@vonode.cc](mailto:support@vonode.cc) · [vonode.cc/support](https://vonode.cc/support/)
- [Privacy Policy](https://vonode.cc/privacy/) · [Terms](https://vonode.cc/terms/)

Vonode is not an emergency service. Do not rely on it for emergency or life-safety communication.
