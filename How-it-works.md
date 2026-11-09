# How it works

```
index.html / app.js  --PalmServiceBridge-->  luna://org.webosbrew.hbchannel.service/exec  -->  ctl.sh (root)
```

The app is a plain web app and can't run commands itself, so it asks the Homebrew Channel to run
`ctl.sh`, which ships inside the app. Each `ctl.sh` command prints one line of JSON:

| Command | |
| --- | --- |
| `status` | Whether Tailscale is installed and running, its version, whether it starts at boot, and `tailscale status --json`. |
| `status-text` | `tailscale version` and `tailscale status`, for the console. |
| `up`, `down` | `tailscale up` (bare, with a 30-second limit) or `tailscale down`. |
| `exit-node [IP]` | `tailscale set --exit-node=IP`; no IP clears it. |
| `login`, `login-log` | Starts `tailscale up --qr --reset` in the background, and reads what it printed (the link and the QR code as text, which the app draws). |
| `logout` | `tailscale logout`. |
| `boot on`, `boot off` | Writes or deletes the start-at-boot script. `status` reports whether it's on. |
| `latest` | The latest stable version from `pkgs.tailscale.com`. |
| `update`, `update-log` | Installs or updates in the background, and reads its progress. |
| `info` | The TV's model, webOS and firmware versions and the app's version, for a compatibility report. |

The app is plain ES5 for the web engine of webOS 5 (Chrome 68). That engine has no `gap` for flex
layouts, so the stylesheet spaces things with margins.
