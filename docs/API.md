# OpenCue API integration

The browser page uses OpenCue's local REST API with a bearer token.

Default base URL pattern:

`http://<console-ip>:8000/api/v1`

The user enters the base URL and token in the page. The token is held in JavaScript memory only and is never written to browser storage.

## Calls used

- `GET /status` checks connectivity.
- `GET /fixtures?include_state=true` loads patched fixtures.
- `GET /cuelists` loads cue lists.
- `PUT /master` with `{"value":80}` sets grand master.
- `PUT /blackout` with `{"enabled":true}` enables blackout.
- `PUT /programmer/values` with `{"fixtures":[1,2],"values":{"dimmer":80}}` applies programmer values.
- `POST /cuelists/{name}/go`, `back`, `pause`, `resume`, and `stop` control the selected cue list.
- `PUT /cuelists/{name}/fader` with `{"value":70}` sets its fader.

The API shape and permissions can vary by OpenCue version. If a call fails, check the installed OpenCue API documentation and browser console/network response.

## Security

Create a least-privilege token. Do not commit a token, put one in a URL, or expose the API to the public internet. Keep OpenCue and the controller on a trusted private network. The page uses plain HTTP only for a private-LAN development setup; use an appropriately secured deployment for any broader network.
