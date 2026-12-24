# WARP: WireGuard vs MASQUE

| | WireGuard (`warp`) | MASQUE (`warp-masque`) |
|---|---|---|
| Transport | UDP | HTTP/3 (UDP), HTTP/2 (TCP) optional |
| Default port | UDP 2408 | UDP 443 |
| Fallback ports | UDP 500, 1701, 4500 | UDP 500, 1701, 4500, 4443, 8443, 8095; TCP 443 |
| On the wire | Recognisable WireGuard | Looks like HTTPS/QUIC |
| Overhead | Lower | Higher |
| Needs | Any recent Xray | Xray v26.10.10+ |

Ports are from Cloudflare's client firewall docs.

**Pick:** WireGuard first. Try MASQUE if the WireGuard handshake fails or is filtered.

## Set up in 3x-ui
1. Xray → Outbounds → More (⋮) → WARP
2. WireGuard: **Create Account** → **Add Outbound**
3. MASQUE: **Add MASQUE outbound** (registers a separate device, so both can coexist)
4. Save, restart Xray

Prefer the panel over importing a `wgcf` profile by hand: it also fills the `reserved` bytes.

## Check the exit
Temporarily route `full:www.cloudflare.com` to the WARP outbound, then from a client open:

    https://www.cloudflare.com/cdn-cgi/trace

Expect `warp=on`. `loc=` is the country Cloudflare assigns.

- You cannot choose the country. WARP tries to match the connecting IP (your VPS).
- Third-party GeoIP databases may disagree with `loc=`.

## Failover (untested)
`"warp"` matches both `warp` and `warp-masque`. If both fail, traffic goes direct.

```json
"observatory": {
  "subjectSelector": ["warp"],
  "probeURL": "https://www.google.com/generate_204",
  "probeInterval": "1m"
},
"routing": {
  "balancers": [
    { "tag": "warp-bal", "selector": ["warp"],
      "strategy": { "type": "leastPing" }, "fallbackTag": "direct" }
  ]
}
```
In the rule, use `"balancerTag": "warp-bal"` instead of `"outboundTag"`. Merge into your existing routing; don't replace it.
