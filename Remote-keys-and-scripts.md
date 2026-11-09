# Remote keys and scripts

The app works alongside [lginputhook](https://github.com/webosbrew/lginputhook) key bindings and your
own scripts. Point them at `tailscale-current` and find the daemon with `pidof tailscaled`, for
example:

```sh
TS=/home/root/sbin/tailscale-current
[ -z "$(pidof tailscaled)" ] && setsid $TS/tailscaled --state=/home/root/tailscaled.state </dev/null >/dev/null 2>&1 &
$TS/tailscale up
```
