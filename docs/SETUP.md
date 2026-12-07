# Setup guide

## Windows lighting PC

1. Install and launch OpenCue on the Windows 10/11 lighting computer.
2. Connect the ENTTEC DMX USB Pro and select it as the DMX output device in OpenCue.
3. Patch the fixtures in Universe 1 using `../config/patch.csv` as a reference. The listed start addresses are sequential and do not overlap.
4. Confirm the exact DMX personality on each physical fixture. The UB9H 18-channel chart still needs to be verified against the exact manual.
5. Test one fixture at a time at low intensity before testing groups.

## Enable remote API access

1. Open OpenCue settings and enable the REST API.
2. Create an API token. Copy it securely because the token may only be displayed once.
3. Enable remote access on the trusted LAN.
4. If the browser page is hosted on another device, enable the OpenCue option that allows web pages from other addresses (CORS).
5. Use the Windows PC's LAN IP and API port in the browser controller.

## Serve the controller

From the repository's `web` directory:

```powershell
py -m http.server 8080
```

Then open `http://<computer-ip>:8080` from another device on the same trusted network. This simple server is for a private LAN test, not public hosting.

## Notes

- The web controller currently loads fixture and cue-list IDs from OpenCue at connection time.
- Fixture groups are inferred from fixture names containing UB9H/bar, PAR/CO-Z, or mover/Tomshine. Rename fixtures in OpenCue or adjust the grouping logic if your names differ.
- Position buttons are intentionally placeholders. Calibrate pan/tilt values for the exact mover personality before wiring them to DMX commands.
- Quick executor buttons are visual placeholders until the matching cue looks exist in OpenCue.
- The patch CSV is a human-readable reference, not a guaranteed native OpenCue import format.
