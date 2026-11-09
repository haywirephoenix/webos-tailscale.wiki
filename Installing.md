# Installing

## Requirements

- A rooted LG webOS TV with the [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel)
  installed. The app does its root work through the Homebrew Channel's `exec` service.
- An internet connection on the TV, for installing Tailscale and signing in.
- A Tailscale account.

## Install

1. In Homebrew Channel, open **Settings**, choose **Add repository** and enter
   `https://haywirephoenix.github.io/webos-homebrew/apps.json`.
2. Install **Tailscale** from the list of apps.

Or download the IPK from the [releases](https://github.com/haywirephoenix/webos-tailscale/releases)
and install it from a PC with the webOS CLI:

```sh
ares-install -d <device> com.homebrew.tailscalectl_<version>_all.ipk
```

## First run

1. Open **Tailscale**. On a TV without Tailscale, the main button says **Install Tailscale**. It
   downloads the latest official ARM build from `pkgs.tailscale.com`, checks its SHA-256 checksum,
   puts it in `/home/root/sbin`, and starts `tailscaled`.
2. The main button then says **Log in**. The app shows a QR code and a login link. Scan the code
   with a phone signed in to Tailscale, or open the link on any device, and approve the TV.
3. The TV joins your tailnet. From then on the main button is **Connect** or **Disconnect**.

The same **Log in** button comes back if the TV's key expires or after **Log out**.
