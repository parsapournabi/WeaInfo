# Instagram "audio unavailable"

**Seen:** the datacenter IP got this; a WARP outbound fixed it. On a later IP it still happened sometimes, even with WARP.

| Check | How | Fix |
|---|---|---|
| Traffic really uses WARP | Enable Xray access log, look for Instagram lines ending in the WARP tag | Fix sniffing and rule order ([03](03-xray-routing.md)) |
| WARP is alive | `cdn-cgi/trace` test ([01](01-warp-wireguard-vs-masque.md)) | Re-register, or try MASQUE |
| App cache | Force close, clear cache, update | Retest after reconnecting |
| One song only | Try other tracks | Licensing; not a server problem |
| Account type | Business accounts get a smaller music library | Switch account type if acceptable |
| Another network | Same account without the VPN, if possible | If it also fails, it is the account or licence |

Route only Meta traffic through WARP and leave the rest direct:

```json
{ "type": "field", "domain": ["geosite:instagram", "geosite:meta"], "outboundTag": "warp" }
```
