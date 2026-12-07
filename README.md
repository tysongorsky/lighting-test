# Neighbourhood Compact XT

A compact, grandMA3 Compact XT-inspired browser control surface for the Neighbourhood Church lighting rig, designed to connect to OpenCue over a trusted local network.

> Independent project inspired by the workflow and dense layout of a lighting console. It is not grandMA software and is not affiliated with MA Lighting.

## Start here

Follow the **[Complete setup guide](docs/GETTING-STARTED.md)** for the Windows PC, Atmosphere server, iPad/Mac browser controller, OpenCue REST API, ENTTEC DMX USB Pro, and first safe test.

## Included

- `web/index.html`: responsive desk-style controller with OpenCue REST connection, fixture/group selection, colour presets, master dimmer, blackout, and cue-list transport.
- `config/patch.csv`: proposed sequential Universe 1 patch.
- `config/fixture-reference.csv`: known channel reference. Unconfirmed channels are explicitly marked unknown.
- `show/sunday-service-cues.csv`: Sunday service cue outline.
- `docs/`: setup, API, integration, and safety notes.

## Universe 1 patch

| Fixtures | Mode | Start addresses |
|---|---:|---|
| 5 x ADJ UB9H | 18-channel | 001, 019, 037, 055, 073 |
| 8 x CO-Z PAR | 7-channel | 091, 098, 105, 112, 119, 126, 133, 140 |
| 2 x Tomshine movers | 16-channel | 147, 163 |

Last occupied address: 178. Verify every fixture's actual DMX mode before enabling output. Confirm the exact UB9H channel chart against its manual. Unknown Tomshine channels are not guessed.

## Run the standalone controller

The integrated desk is served from the Atmosphere project at `http://<atmosphere-server-ip>:3000/compact-xt.html`. The standalone page in this repository can also be served separately for OpenCue-only testing:

1. Start OpenCue on the Windows lighting PC and connect the ENTTEC DMX USB Pro.
2. In OpenCue, enable the REST API and remote access. Enable cross-origin access for the page's host if required by your OpenCue version.
3. Create a restricted API token with only the permissions required for your operation.
4. Serve the `web` folder from a trusted computer on the same private LAN. For a quick test, run `py -m http.server 8080` from that folder.
5. Open `http://<web-host-ip>:8080` on your control device.
6. Enter the OpenCue API base URL, such as `http://192.168.1.50:8000/api/v1`, and your token in the connection panel.

The token is held only in page memory. It is not saved in local storage and must never be committed to GitHub. Do not expose the OpenCue API to the public internet.

## Scope and limitations

This repository contains a browser controller and reference/setup data. It is not an OpenCue native showfile, and the CSV patch is a human-readable reference rather than a guaranteed OpenCue import file. Patch fixtures in OpenCue and confirm the actual fixture personalities. The controller's fixture IDs and cue-list names must match the IDs/names returned by your OpenCue show.

See [Complete setup](docs/GETTING-STARTED.md), [OpenCue setup](docs/SETUP.md), [OpenCue API notes](docs/API.md), [Atmosphere integration](docs/ATMOSPHERE.md), and [Safety](docs/SAFETY.md).
