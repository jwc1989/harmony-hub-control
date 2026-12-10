# Roku ECP network control (experimental)

Melodious can represent a Roku player as a native Harmony IP device and send
Roku ECP keypress requests directly from the hub. It does not use IR, HDMI-CEC,
Home Assistant, or a computer acting as a relay.

## Current implementation

The Roku device uses the Harmony engine's existing IP-device command path. Its
protocol URL is `http://{host}:8060/keypress/{c}`; the host and command are
filled from the device's saved tokens. The existing offline IP-send hook handles
the legacy plugin-prefix error and sends the command on a press (not on release).

The initial command set includes Home, directional navigation, Select, Back,
Play/Pause, replay, forward/rewind, Info, Search and text-entry keys. Roku ECP
does not provide a general power-on/off key for every player; power control is
not claimed by this integration.

## Add a Roku device (developer build)

The configuration endpoint is `POST /api/roku/devices` on the hub's
authenticated web app. Open the Melodious web app in a browser, sign in, open
Developer Tools > Console, and run:

```javascript
fetch('/api/roku/devices', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    devices: [{
      entity: 'roku1a2b3c4d',
      name: 'Roku Ultra Network',
      host: '10.15.15.18'
    }]
  })
}).then(async response => {
  const result = await response.json();
  console.log(response.status, result);
});
```

Replace `host` with the Roku's reserved IP address or a DNS hostname that
resolves from the Harmony Hub. The `entity` is a stable internal ID and must
start with `roku` followed by lowercase hexadecimal characters. The example
uses the Roku Ultra at `10.15.15.18`.

A successful response has `ok: true` and lists the created or updated Roku
device. This creates a separate network device; it does not delete or rewrite
an existing IR device or silently change activity roles.

## Move an activity to the network Roku

After the new device appears in Melodious, edit the **Watch Roku** activity and
change its Roku device role to the new **Roku Ultra Network** device. Keep the
old IR device until the network device has been tested. Save the activity and
sync the remote.

Press Home and the directional pad first. The hub should send ECP requests
directly to the Roku on TCP port 8060. If navigation works, test Back and
Play/Pause. Do not remove the old IR device until all buttons used by the
activity have been checked.

## Scope and testing status

This is an experimental development-branch implementation. It has not yet
been built on a Harmony Hub or validated end-to-end against a physical Roku.
The repository change adds the Lua device family and the authenticated
configuration endpoint; it does not install anything on a hub by itself.
