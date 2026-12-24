# Xray routing

## Sniffing (on every inbound that needs domain rules)
```json
"sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"], "routeOnly": true }
```
`routeOnly` uses the sniffed domain for routing only; the destination is not rewritten.

## Rules: first match wins
```json
"rules": [
  { "type": "field", "inboundTag": ["api"], "outboundTag": "api" },
  { "type": "field", "domain": ["geosite:instagram", "geosite:meta"], "outboundTag": "warp" },
  { "type": "field", "network": "udp", "port": "443", "outboundTag": "blocked" }
]
```

| UDP 443 block position | Effect |
|---|---|
| Below the domain rule | Meta QUIC goes to WARP; other QUIC is dropped |
| Above the domain rule | All QUIC is dropped; apps fall back to TCP |

## Trap: whole-inbound rules
```json
{ "type": "field", "inboundTag": ["in-8443-tcp"], "outboundTag": "warp" }
```
This sends **everything** from that inbound through WARP. If WARP dies, the port looks blocked although it is not. Remove the rule unless you mean it.
