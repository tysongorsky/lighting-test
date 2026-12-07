# Complete setup: Compact XT desk + Atmosphere + OpenCue

This is the main setup checklist for the Neighbourhood lighting desk.

## Which repository does what?

- **Atmosphere** (`tysongorsky/Atmosphere`) runs the audience phone-lighting PWA and serves the integrated desk page at `/compact-xt.html`.
- **Neighbourhood Compact XT** (`tysongorsky/lighting-test`) contains the standalone desk source, OpenCue API notes, fixture patch reference, and cue-planning documents.
- **OpenCue** controls physical stage fixtures through the ENTTEC DMX USB Pro.
- **Atmosphere** controls the audience-facing phone display. It does not output DMX to the stage.

For the simplest setup, run Atmosphere and OpenCue on the Windows lighting PC, then use the iPad/Mac as the remote browser controller.

## 1. Install prerequisites on the Windows PC

1. Install Node.js 20 or newer: https://nodejs.org/
2. Install Git: https://git-scm.com/
3. Install OpenCue and connect the ENTTEC DMX USB Pro.
4. Put the Windows PC and control device on the same trusted church LAN.

## 2. Download and start Atmosphere

Open PowerShell:

```powershell
cd $HOME\Downloads
git clone https://github.com/tysongorsky/Atmosphere.git
cd Atmosphere
npm install
$env:ADMIN_PIN = "CHOOSE-YOUR-OWN-PIN"
npm start
```

Replace the example PIN with a private PIN. Keep the PowerShell window open. Do not commit the PIN or any local `config.json` containing secrets. The environment variable must be set in the same PowerShell window that starts the server.

On the Windows PC, confirm that these load:

- http://localhost:3000/
- http://localhost:3000/admin.html
- http://localhost:3000/compact-xt.html

## 3. Open the desk remotely

On the Windows PC, run `ipconfig` and find the IPv4 address of the active LAN adapter. Example: `192.168.1.50`.

On your iPad or Mac, open:

```text
http://192.168.1.50:3000/compact-xt.html
```

Use your actual Windows PC address. The page should be served from Atmosphere itself so its staff-session cookie works correctly. For audience phones, open `http://192.168.1.50:3000/`.

If other devices cannot connect, check Windows Firewall and Wi-Fi client isolation. Allow TCP port 3000 on the trusted private network. Do not expose Atmosphere's admin interface to the public internet.

## 4. Connect the Atmosphere audience panel

1. Leave the Atmosphere server URL set to the current page address.
2. Enter the staff PIN set in the PowerShell window.
3. Select **Connect Atmosphere**.
4. Choose colour, brightness, and effect.
5. Select **Send to Atmosphere**.
6. Confirm a phone with the audience page open changes to the selected scene.

The **Audience Blackout** button affects the phone display only.

## 5. Connect OpenCue to the stage rig

1. Start OpenCue on the Windows PC.
2. Select the ENTTEC DMX USB Pro as the DMX output interface.
3. Enable the OpenCue REST API.
4. Enable remote access on the trusted LAN.
5. Enable its option for allowing web pages on other addresses (CORS) if needed.
6. Create an OpenCue REST API token and keep it private.
7. Patch fixtures in OpenCue using `config/patch.csv` in this repository as a reference only.
8. Confirm each fixture's personality, channel count, universe, and address from the physical fixture/manual.

In the desk's Console Connection panel, enter:

```text
http://192.168.1.50:8000/api/v1
```

Use the Windows PC's actual IP, or the OpenCue computer's IP if it runs on another machine. Paste the OpenCue token and press **Connect**.

## 6. Fixture patch reference

The current proposed Universe 1 patch is:

| Fixtures | Personality | Start addresses |
|---|---:|---|
| 5 ADJ UB9H bars | 18-channel | 001, 019, 037, 055, 073 |
| 8 CO-Z stage PARs | 7-channel | 091, 098, 105, 112, 119, 126, 133, 140 |
| 2 Tomshine movers | 16-channel | 147, 163 |

The patch ends at address 178. It is a planning reference, not a native OpenCue showfile or guaranteed import file. The exact UB9H channel map is not yet verified, and some Tomshine channels remain unknown. Do not program unknown channels by guessing.

Fixture group buttons in the desk identify fixtures by their names in OpenCue. Use names containing UB9H/bar, PAR/CO-Z, or mover/Tomshine, or adjust the grouping logic if you use different names.

## 7. What is and is not finished

- The integrated page and Atmosphere connector are in the Atmosphere repository.
- The standalone desk source and setup references are in this repository.
- The desk has controls for OpenCue fixture selection, colour, dimmer, master, blackout, and cue-list transport.
- Atmosphere controls the audience display, not physical stage DMX.
- Position presets are placeholders until calibrated pan/tilt values are programmed.
- Quick executor buttons are labels/placeholders until matching cues exist in OpenCue.
- The physical rig, network, API token, fixture patch, and actual show must be tested on site. A successful GitHub update does not mean the equipment has been tested.

## 8. Safe first test

Have the church's qualified lighting lead supervise commissioning. Test one fixture at a time at low intensity with the stage clear. Confirm DMX addresses and personalities before enabling output. Keep house/emergency lighting independent of console blackout and avoid rapid strobe effects.

## Full detailed guide

For Windows commands, PIN setup, firewall/network checks, audience-phone testing, OpenCue setup, and troubleshooting, see the [Atmosphere Windows setup guide](https://github.com/tysongorsky/Atmosphere/blob/main/docs/WINDOWS-SETUP.md).

Other references:
- [Atmosphere integration](ATMOSPHERE.md)
- [OpenCue setup](SETUP.md)
- [OpenCue API notes](API.md)
- [Fixture safety and commissioning](SAFETY.md)
