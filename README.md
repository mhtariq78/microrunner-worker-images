# MicroRunner Worker Images

Unverified previews for testing only. [Download the release or check the SHA-256 hashes](https://github.com/mhtariq78/microrunner-worker-images/releases/tag/worker-preview-v0.2.0). These workers report health after pairing; they do not receive customer jobs. Live inbox delivery and end-to-end pairing are still unverified.

## VMware Workstation installation

1. Download the AMD64 VMware ISO from the release and verify its SHA-256.
2. Create a disposable Linux VM in VMware Workstation. Suggested settings: 2 vCPUs, 2 GB RAM, 20 GB virtual disk, and NAT networking. Mount the ISO as the virtual CD/DVD and boot from it.
3. Complete the Debian installer on the new virtual disk. Internet access to a Debian mirror is required. The ISO has reached the installer; a complete fresh install has not been verified. If the installer cannot reach a mirror, check the VM network rather than installing onto an existing disk.
4. Eject the ISO after installation and reboot. Sign in with the account you created, then run `sudo microrunner-worker-setup`. If Docker is installed but its CLI is missing, install the Debian `docker-cli` package. Follow the pairing steps below.

## Orange Pi Zero 2W installation

1. Download the ARM64 `.img.xz` from the release and verify its SHA-256. It is an SD-card image with Armbian Debian 13 Minimal bundled, not a VMware ISO. It is specific to the Orange Pi Zero 2W.
2. Use a spare microSD card of at least 8 GB. In an SD-card imager, select this image and double-check the target is the removable card. Flashing erases the target.
3. Insert the card and boot the board with HDMI and a keyboard connected. Set the local administrator password and connect to Wi-Fi or Ethernet if available. Follow the on-screen worker setup. Physical boot and Wi-Fi have not been verified.
4. Follow the pairing steps below. If you see no first-boot screen, stop and check the card, power supply and display connection. Do not swap in an image for a different board.

## Pair with MicroRunner

1. Copy the worker public key shown by the installer. Never share its private key.
2. The MicroRunner owner signs in through private Admin, opens **Workers > Register a Worker**, pastes the public key, and chooses **Email a pairing code**.
3. Enter that one-time code in the worker setup within 10 minutes. If prompted for the Worker Gateway, use `https://67.227.96.2/worker`. Do not disable TLS verification.
4. A successful heartbeat appears under **Admin > Workers**. A worker in **Checking** reports health only.
