# Privacy

## What the app sends

The app itself only goes online to download Tailscale from `pkgs.tailscale.com`, to look up the
latest version there, to read the number of compatibility reports for its box, and to send a
compatibility report when you press **Send**. Tailscale's own traffic is between the TV, your
tailnet and Tailscale's servers, as on any other device.

## Compatibility reports

The **Compatibility** box sends a report only when you press **Send**. A report holds:

- the TV's model name, webOS version and firmware version
- the app's version
- your yes or no answers to the form's questions

Nothing else: no IDs, no device names, addresses or anything about your tailnet. It goes through
[webos-compat](https://github.com/haywirephoenix/webos-compat), a small relay whose code is public.
The relay sees your TV's address, as any web server would, and keeps only a salted hash of it for
30 days, to refuse a second report of the same version from the same address. The
[compatibility table](https://github.com/haywirephoenix/webos-tailscale/blob/main/COMPATIBILITY.md) keeps only totals for each TV model and webOS
version, never single reports.
