# For developers

## Demo mode

To preview the app on a PC, serve the `tailscale-ctl` folder and open it in a browser:

```sh
python -m http.server 8123 --bind 127.0.0.1 -d tailscale-ctl
```

Then open `http://localhost:8123/`.

Without the TV's service bridge, `demo.js` stands in for `ctl.sh` with made-up data, and every button
works. Choose where it starts with `?state=`:

| State | |
| --- | --- |
| `stopped` | Signed in, Tailscale down (the default). |
| `running` | Tailscale up. |
| `many` | Up, with 19 devices, to try scrolling. |
| `exit` | Up, using an exit node. |
| `warn` | Up, with a health warning. |
| `login` | Needs signing in. **Log in** shows a QR code, and the TV is "approved" after about 14 seconds. |
| `fresh` | Tailscale not installed. **Install Tailscale** runs a pretend install. |
| `nodaemon` | Installed, `tailscaled` not running. |
| `updating` | An update in progress. |

Add `&boot=on` to start with **Boot** turned on.

On the TV, start demo mode with launch parameters:

```sh
luna-send -n 1 luna://com.webos.applicationManager/launch '{"id":"com.homebrew.tailscalectl","params":{"demo":true,"state":"many"}}'
```

A **DEMO** tag appears beside the buttons whenever demo mode is on.

## Building

```sh
python tools/build.py
```

This writes `dist/com.homebrew.tailscalectl_<version>_all.ipk` and the release's manifest, which
the [webos-homebrew](https://github.com/haywirephoenix/webos-homebrew) listing points at. It needs
only Python 3.
