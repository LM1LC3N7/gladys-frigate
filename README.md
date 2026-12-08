# Frigate integration for Gladys Assistant

External integration that brings [Frigate NVR](https://frigate.video) cameras
into [Gladys Assistant](https://gladysassistant.com). Goal: more reliable and
safer than the Home Assistant integration, built on the official Gladys
integration SDK.

> **Status: v1 feature-complete**, to be validated on real installations
> before a stable release. See the [CHANGELOG](./CHANGELOG.md).

| Compatibility    | Versions                                             |
| ---------------- | ---------------------------------------------------- |
| Gladys Assistant | 5.1 or later (`>=5.1.0`)                             |
| Frigate          | 0.16, 0.17, 0.18 (version and features read via API) |
| Node.js          | 20.18.1 or later (the image ships Node 24)           |

User documentation: [`docs/en.md`](./docs/en.md) / [`docs/fr.md`](./docs/fr.md)
(re-hosted by the Gladys store, linked from the Configuration screen).

Decisions taken and what is left: [`TODO.md`](./TODO.md).

## v1 scope

- **One device per Frigate camera**, discovering only what the Frigate
  configuration enables: image (every minute and on alerts under 60 KB, on
  demand under 150 KB), camera enabled, detect / recordings / snapshots / audio switches
  (confirmed by Frigate), motion, one presence sensor and one counter per
  tracked object, a total counter, the review status, optional zone
  sensors, a transport badge per camera.
- **Scene triggers** (keys final, never renamed): `review_alert`,
  `object_detected`, `object_entered_zone`. **Scene action**:
  `attach_event_snapshot`.
- **Real-time feed** from the Frigate MQTT broker, or from the Frigate
  WebSocket when no broker is configured.
- **Security**: authenticated port 8971 with a dedicated (viewer) account,
  certificates verified by a CA or, when self-signed, trusted on first use and
  pinned (with a "Trust the new certificate" button); expert pinned
  fingerprint or custom CA; no secret
  in logs or URLs.

Out of v1: PTZ, faces and plates, classification, widgets, profiles,
multiple Frigate instances, sub-containers.

## Architecture

```
index.js          wiring only
src/config.js     configuration defaults, normalization, validation, warnings
src/frigate/      Frigate client — NO Gladys dependency (enforced by ESLint)
  tlsTrust.js       trust-on-first-use policy + pin store (/data/tls-trust.json)
  tlsConnector.js   TLS sockets applying that policy before any byte is sent (HTTP, MQTT)
  httpClient.js     undici client: auth (probe, login, Bearer, renewal), timeouts, retries
  capabilities.js   /api/version + /api/config -> normalized cameras & features
  mqttStream.js     MQTT transport (TLS trust before the CONNECT), shared by the two below
  mqttProbe.js      one-shot broker check ("Test the connection")
  mqttClient.js     real-time feed from the broker: reconnection, resubscription
  wsClient.js       real-time feed from the Frigate WebSocket when there is no broker;
                    one-shot camera_activity read (MQTT keeps no object count)
  topics.js         MQTT / WebSocket messages -> typed messages
  eventEngine.js    events + reviews -> deduplicated transitions (score, cooldown)
  errors.js         typed errors, never carrying a secret
src/gladys/       thin adapter to the Gladys SDK
  frigateSession.js connection lifecycle, real-time feed, status, the three buttons,
                    resync when Frigate is back, API retries with backoff, MQTT flapping report
  discovery.js      Frigate cameras -> Gladys devices (Discover tab)
  images.js         camera images (resized by Frigate): 60 KB stored, 150 KB live
  deviceSync.js     states, commands (confirmed by Frigate), polls, badges
  cameraStates.js   typed messages -> feature states
  statePublisher.js dedupe, batches, rate limit of the states sent to Gladys
  transports.js     per-camera badge (unreachable / degraded), debounced
  sceneEvents.js    transitions -> scene triggers; attach_event_snapshot action
  messages.js       user-facing texts (en/fr) for errors, certificates, accounts
  keys.js           frozen manifest keys (scene triggers / actions)
  status.js         connection status message (errors and security warnings)
```

Runtime dependencies: `@gladysassistant/integration-sdk`, `mqtt` and `undici` (custom CA and certificate pinning for `fetch`
and the WebSocket fallback; v7, the last line supporting Node 20).

## Development

```bash
npm install
npm run format:check   # Prettier
npm run lint           # ESLint (includes the layering rule)
npm test               # node --test, including an end-to-end run of index.js
npm audit --omit=dev   # the runtime dependencies shipped in the image
npm run validate:manifest   # store admission rules (image must be published)
```

`test/index.e2e.test.js` runs the real `index.js` in a child process against
a fake Gladys (host API and WebSocket, `test/helpers/fakeGladys.js`), a fake
Frigate and an MQTT broker stub: it catches a handler that is not registered
or a hook that is not connected, which unit tests cannot see.

Run against a Gladys instance in developer mode:

```bash
GLADYS_HOST_API_URL="http://localhost:1443" \
GLADYS_INTEGRATION_TOKEN="<token>" \
GLADYS_INTEGRATION_SELECTOR="frigate" \
FRIGATE_DATA_DIR="./.data" \
LOG_LEVEL=debug npm start
```

`FRIGATE_DATA_DIR` (default `/data`, the container volume) is where the
pinned certificates are saved.

`test/fixtures/tls/` holds test-only certificates (a test CA and a
`localhost` certificate); they are never used outside the test suite.

## Publishing

1. Make the repository public and add the GitHub topic
   `gladys-assistant-integration`.
2. Run **Actions → Release** (patch / minor / major): it runs the CI checks,
   bumps the version in `package.json` and the manifest, turns the
   CHANGELOG's "Unreleased" section into the version, tags `vX.Y.Z` and
   pushes the multi-arch image (`linux/amd64`, `linux/arm64`) to `ghcr.io`.
3. Make the `ghcr.io` package public (first release only).

## License

[Apache-2.0](./LICENSE). Test fixtures derived from
[frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration)
(MIT), if any, are credited in `NOTICE`.

Frigate and its logo are trademarks of Frigate, Inc.. This integration is unofficial and is not affiliated with, endorsed or sponsored by Frigate, Inc..
