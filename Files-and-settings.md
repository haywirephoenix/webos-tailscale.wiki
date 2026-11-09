# Files and settings

| Path | |
| --- | --- |
| `/home/root/sbin/tailscale_<version>_arm/` | Official static builds (`tailscale`, `tailscaled`). |
| `/home/root/sbin/tailscale-current` | Symlink to the build in use. Scripts and key bindings should use this path, so they keep working after an update. |
| `/home/root/tailscaled.state` | The TV's Tailscale identity and settings. |
| `/var/lib/webosbrew/init.d/70-tailscale` | The start-at-boot script, there only while **Boot** is on. |
| `/tmp/tailscalectl-update.log`, `/tmp/tailscalectl-login.log` | Output of the last update and login. |

`tailscaled` runs as `tailscaled --state=/home/root/tailscaled.state`. Only one `tailscaled` can run
at a time.

## Start at boot

By default Tailscale isn't started at boot: the app, or a script of your own, starts it when it's
needed. Turn **Boot** on and the app writes `/var/lib/webosbrew/init.d/70-tailscale`, which the
Homebrew Channel runs each time the TV starts. About ten seconds after boot, it starts `tailscaled`
(unless one is already running) and runs `tailscale up`. Turning **Boot** off deletes the script.

The script uses `tailscale-current`, so it keeps working after an update, and it stands on its own,
so it keeps working even if the app is removed. Delete the file to stop it by hand.

## Settings this TV needs

On the TV it was built on, the kernel has no `ip_tables` module and `/etc` is read-only. Tailscale
can't add firewall rules or take over DNS there, and only reports health warnings about it, so the
app turns both off when it signs in or connects:

```sh
tailscale set --netfilter-mode=off   # no iptables
tailscale set --accept-dns=false     # /etc is read-only
```

The settings are saved in the state file. Names on the tailnet (MagicDNS) then don't resolve on the
TV itself; reaching devices by their Tailscale address works, and so does reaching the TV from
other devices.

Once these are set, `tailscale up` has to be run without flags. With any flag, Tailscale asks for
every non-default setting to be given again.
