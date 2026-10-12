# FAQ

### Where do I download it?

The node software is on the [Releases](https://github.com/vonode/vonode-releases/releases) page,
from v1.4.0. The Vonode app 1.4.0 or later is a free download on the App Store; it is available in
all countries and regions except mainland China.

### What is Vonode?

Vonode turns a Linux computer with cellular modules into a private node. The Vonode app for iPhone
and iPad reads and sends SMS, makes and answers calls over Wi-Fi calling, switches eSIM profiles and
turns on Wi-Fi calling per SIM, all through hardware you run yourself.

### Is there a Vonode cloud that sees my messages?

No. The app talks to your node directly over encrypted SSH. Messages, call history and settings
live on the node you operate. A small relay run by VONODE LLC delivers Apple notifications and
confirms subscriptions; it does not store plaintext message content, and it sees only notification
metadata such as the type and time of a notification.
Optional message previews are encrypted by your node and decrypted only on your phone. See the
[Privacy Policy](https://vonode.cc/privacy/).

### Do I need an account?

No. You pair the app by scanning a one-time QR code that your node shows. It is valid for five
minutes, and the app pins the node's SSH host key. See [Pairing the app](Pairing-the-app).

### What does the free plan include?

The app is a free download. Without a subscription or Lifetime, you choose one number on one node and read the
SMS it receives in the app. The free number cannot be changed after you choose it. Calls, sending
SMS, notifications and other numbers need a Vonode subscription or Vonode Lifetime for the node.

### What does a subscription or Lifetime unlock?

Every feature on one node: calls including Wi-Fi calling, sending and receiving SMS on every number,
notifications for SMS and calls, eSIM profiles, automations, proxies and diagnostics. Plans renew
every 1, 3, 6 or 12 months; current prices are shown in the app and on the App Store. Manage or
cancel in your Apple Account settings. Vonode Lifetime is a one-time purchase for one node that does not renew; "Lifetime" means for as long
as VONODE LLC offers the Vonode services, and we announce an end at least 90 days ahead (see the
[Terms](https://vonode.cc/terms/)). Each subscription or Lifetime purchase unlocks one node. You can move it to another node in the app up to 3 times in 30 days; reinstalling the node software on new hardware or restoring a backup there also counts as one of those moves. Hardware, SIM plans, carrier charges and hosting are not
included.

### Which computer do I need?

A 64-bit x86 (amd64) Linux computer with Debian 12, Ubuntu 22.04 or later, or Fedora. An Intel N100
mini PC, a used thin client or a NUC works well. See [Supported hardware](Supported-hardware).

### Does it run on a Raspberry Pi or another ARM board?

Not yet. arm64 hosts and multi-architecture Docker images are planned for a later release of the
node software.

### Which cellular module should I buy?

Check the [hardware page](https://vonode.cc/hardware/) before you buy. The DJI Cellular module
(Quectel EG25-G inside) is tested; other Qualcomm-based Quectel modules are supported by the code
but not tested yet.

### Can I make calls over the cellular network?

Calls over the cellular network have not been confirmed on any module yet. Calls work over Wi-Fi
calling, which your carrier must enable on the plan.

### Can I use eSIM?

Yes, with a removable eUICC card ("eSIM card") in the module's SIM slot. The app switches profiles
on it (subscription feature); downloading, renaming and deleting profiles are in the app but not yet
verified on hardware. The modules have no built-in eSIM.

### How many SIMs can one node handle?

One node takes up to five USB cellular modules, each with its own SIM. Use a powered USB hub when
you connect more than one.

### Do I need a public IP address?

The phone must reach the node on one TCP port (2222 by default): a port forward on your router, or
a VPN such as WireGuard or Tailscale. Behind carrier-grade NAT, use the VPN route.

### Can I use Docker?

Yes, from v1.4.0: the image `vonode/vonode` is published on Docker Hub, and Docker Compose is a
supported install method next to the [systemd package](Install-with-systemd).

### How do I update the node?

Nodes installed with the systemd package offer signed updates in the app under **More › Software
update**, or you install the new package over the old one. Docker nodes are updated by changing the
image. See [Upgrading](Upgrading).

### How do I verify a download?

Every release has a SHA-256 checksum for the install package, and the node program carries an
Ed25519 release signature. See [Install with systemd](Install-with-systemd#2-download-and-verify).

### Where is the source code?

Vonode is proprietary software of VONODE LLC, and its source code is not published. The node
includes strongSwan (GPL-2.0-or-later) and statically linked glibc and GMP (LGPL). Their complete
corresponding source is attached to every release as
`vonode_<version>_linux_amd64_commercial.sources.tar`, and `SOURCES.md` in the install package
contains the written offer: the source is available for at least three years after the version is
published, and a copy on physical media can be requested from
[support@vonode.cc](mailto:support@vonode.cc) for no more than the cost of the media and shipping.

The Docker image also contains Alpine Linux packages under GPL, LGPL and MPL licenses; their
corresponding source is published as the release asset `vonode-<version>-docker-alpine-sources.tar`
(with `.sha256`), on the same terms (at least three years; physical copy from
[support@vonode.cc](mailto:support@vonode.cc)).

### Can I use Vonode for emergency calls?

No. Vonode is not an emergency service. It depends on your hardware, carrier, network and Apple
services. Do not rely on it for emergency or life-safety communication.

### How do I get help?

Email [support@vonode.cc](mailto:support@vonode.cc) or see [vonode.cc/support](https://vonode.cc/support/).
