# IP and port blocking

**Seen:**
- An IP was blocked weekly; a new IP fixed it for a while.
- On the new IP one direct port failed within about 2 days; the CDN-proxied inbound kept working.
- After enabling sniffing and re-registering WARP, that port came back. Likely an outbound problem, not a block (see the trap in [03](03-xray-routing.md)).

## Diagnose first
| From the restricted network | Likely cause |
|---|---|
| All ports time out, but work from elsewhere | IP blocked |
| One port times out, others connect | Port blocked, or service down |
| TCP connects, TLS/handshake dies | SNI or protocol filtering |
| Handshake works, no sites load | Routing or outbound on the server |

```bash
# client, inside the restricted network
nc -vz -w5 <VPS_IP> 8443
mtr -T -P 8443 -c 50 <VPS_IP>

# server
tcpdump -ni eth0 'tcp port 8443'
nstat -n >/dev/null; sleep 60; nstat TcpRetransSegs TcpOutSegs
```
No SYN arrives: blocked on the way in. SYN-ACK leaves but no ACK returns: blocked on the way back.

## Mitigate
| Option | Helps with | Cost |
|---|---|---|
| CDN-proxied inbound (WebSocket, gRPC, XHTTP) | IP block | Speed, CDN traffic limits and terms |
| Other port | Port block only | Little |
| New IP | IP block | May be blocked again |
| REALITY on direct inbounds | Protocol filtering | Does not survive an IP block |

- Cloudflare proxies HTTPS on 443, 2053, 2083, 2087, 2096, 8443.
- Keep a CDN inbound ready as fallback, and direct inbounds for heavy traffic.
- A CDN terminates TLS, so its operator can read the inner protocol. Enable VLESS Encryption, especially with a domestic CDN.
