# BlueGate update manifests

Public metadata the BlueGate VPN client reads at runtime. One folder per
product; the client fetches
`https://raw.githubusercontent.com/paliparsa/update-manifests/main/BlueGate-vpn-client/updates.json`
(with the jsDelivr mirror as fallback).

## BlueGate-vpn-client/updates.json

The app reads the `latest` and `announcements` sections at most once a
day (GitHub raw first, jsDelivr mirror as fallback) and only notifies:
it never downloads or installs a new version itself. Schema (from
`app/lib/update_manifest.dart` and `app/lib/core/announcements.dart` in
BlueGate-vpn-client):

```json
{
  "latest": {
    "version": "1.90.0",
    "url": "https://t.me/BgVPNUp"
  },
  "announcements": []
}
```

- `latest.version` is `x.y.z`; when it is newer than the running app, a
  one-time notice shows with a button opening `latest.url` (HTTPS only)
  in the browser. Each version notifies once.
- `announcements` entries carry `id`, `revision`, `enabled`, translated
  `title`/`message` maps, optional `display.mode`
  (`once`/`per_launch`/`until_acknowledged`), `priority`, `dismissible`,
  `platforms`, `min_app_version`/`max_app_version`, `starts_at`/
  `expires_at`, and an optional `action` (`open_url` with an HTTPS `url`
  and translated `label`). Bad entries are ignored.

The core reads the `relays` section only after a production Guardian
request returns HTTP 451 and the direct retry did not recover it. Schema
(from `core/internal/service/relay_pool.go` in BlueGate-vpn-client):

```json
{
  "relays": {
    "enabled": true,
    "nodes": [
      { "id": "relay-one", "kind": "worker", "url": "https://relay-one.example.workers.dev/?secret=...", "weight": 2 }
    ]
  }
}
```

- `kind` is `worker` or `envelope`; other kinds are ignored.
- `url` must be HTTPS with no userinfo/fragment, and must not preset the
  client-owned query parameters (`url`, `health`, `ts`, `t`, `e`, `m`).
- `weight` defaults to 1; heavier nodes are tried first more often.
- An empty `nodes` list (or no valid entries) disables the pool. A valid
  primary file is authoritative over the mirror.

This file is public: anything in it, including relay URLs, is visible to
everyone. Do not put private credentials here.
