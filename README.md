# BlueGate update manifests

Public metadata the BlueGate VPN client reads at runtime. One folder per
product; the client fetches
`https://raw.githubusercontent.com/paliparsa/update-manifests/main/BlueGate-vpn-client/updates.json`
(with the jsDelivr mirror as fallback).

## BlueGate-vpn-client/updates.json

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
