# Atmosphere integration

The Compact XT desk now has a separate Atmosphere panel for controlling the Neighbourhood Glow audience display while OpenCue continues to control the physical stage fixtures.

## Recommended setup: same-origin page

The Atmosphere panel uses Atmosphere's existing staff-PIN session and admin API. For browser security, open the desk from the Atmosphere server itself:

`http://<atmosphere-computer-ip>:3000/compact-xt.html`

The page is included in the Atmosphere repository at `public/compact-xt.html`, with its connector at `public/atmosphere.js`. This keeps the page and its authenticated API calls on the same origin, avoiding browser cross-origin cookie restrictions.

1. Start Atmosphere on the computer running its server.
2. Confirm the Atmosphere audience page works at `http://<atmosphere-computer-ip>:3000/`.
3. Open `/compact-xt.html` on the same host.
4. Leave the server address set to the page's current origin, enter the Atmosphere staff PIN, and connect.
5. Set audience colour, brightness, and effect, then choose **Send to Atmosphere**. Use **Audience Blackout** to send the blackout state.

## What the integration controls

Atmosphere's admin API updates the audience display state and broadcasts it to connected audience devices. The desk sends RGB, brightness, video-cue, and effect values using Atmosphere's six-channel scene mapping:

1. Red
2. Green
3. Blue
4. Brightness
5. Video cue
6. Effect (0 Off, 1 Solid, 2 Slow pulse, 3 Gentle fade)

The integration does **not** send DMX to the physical stage fixtures. Keep the OpenCue connection for the stage rig and use Atmosphere for the audience-facing display.

## Authentication and network

- The Atmosphere PIN is entered at connect time and is not saved by the desk.
- Atmosphere issues its existing HTTP-only staff session cookie.
- The connector uses `credentials: include` and is intended to be served from Atmosphere's own origin.
- Do not expose the Atmosphere admin API to the public internet.
- Do not put the staff PIN or session cookie in GitHub, a URL, or a shared configuration file.

If the controller is hosted on a different origin, browser CORS and cookie rules may block the session. Use the same-origin `/compact-xt.html` page rather than weakening authentication.
