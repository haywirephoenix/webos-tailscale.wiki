# Using Tailscale

The remote's left and right arrows move between the buttons; up and down, or the Magic Remote's
wheel, scroll the device list. The wheel scrolls the console when the pointer is over it.

| Button | What it does |
| --- | --- |
| Connect / Disconnect | `tailscale up` or `tailscale down`. Starts `tailscaled` first if it isn't running. |
| Exit node | Cycles through *none* and each device that offers itself as an exit node (`tailscale set --exit-node`). |
| Check for update / Update to … | Looks up the latest stable version, then on a second press downloads it, checks it and switches to it. If the new `tailscaled` won't start, it goes back to the old build. The build in use and the one before it are kept. |
| Refresh | Reads the status now and prints `tailscale version` and `tailscale status` to the console. |
| Boot: on / off | Start at boot. When it's on, Tailscale starts and connects each time the TV starts; a press turns it the other way. See [[Files and settings]]. |
| Log out | `tailscale logout`. Needs a second press within five seconds, then clears the console. |

The **devices** list shows this TV first, then the other devices on the tailnet: address, OS, when
they were last seen, whether they're connected directly or through a relay, exit nodes, and expired
keys. Health warnings appear above it while Tailscale is up.

The **console** shows each command the app runs and what Tailscale printed, and what changes between
the checks it makes every five seconds: the state, devices coming online or going offline, a device
switching between a direct connection and a relay, the exit node, new warnings, and the daemon
starting, stopping or changing version.

## Compatibility

The **Compatibility** box under the console sends an anonymous report of how the app works on this
TV. Choose **Send a report**, tick what's true and press **Send**; the form closes by itself once
it's sent. One report per app version. What it holds is in [[Privacy]].
