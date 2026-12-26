# Network & VPN tips

Command-first notes on running an Xray (3x-ui) server, WARP, firewall, L2TP/IPsec and IP blocking.

| Guide | Covers |
|---|---|
| [01 WARP](01-warp-wireguard-vs-masque.md) | WireGuard vs MASQUE, setup, exit check, failover |
| [02 Instagram audio](02-instagram-audio-unavailable.md) | "Audio unavailable" checklist |
| [03 Xray routing](03-xray-routing.md) | Sniffing, rule order, QUIC |
| [04 Firewall](04-firewall.md) | UFW and iptables basics |
| [05 L2TP/IPsec](05-l2tp-ipsec-router.md) | Server and router client |
| [06 IP blocking](06-ip-blocking.md) | Diagnosis and mitigation |
| [07 Performance](07-performance-diagnostics.md) | BBR, iperf3, netem, tcpdump |
| [08 WireGuard/WsTunnel](08-wireguard-wstunnel.md) | WireGuard over wstunnel |

**Seen** marks something observed on my own server. Everything else is reference material: test before relying on it.

Placeholders: `<VPS_IP>` `<PSK>` `<USER>` `<PASSWORD>` `<ADMIN_IP>` `<PANEL_PORT>`. Never commit real values.

## Open items
- [ ] Health check for WARP: log requests, re-register after repeated failures, restart x-ui
- [ ] Route a whole LAN through L2TP/IPsec (router connects, sites still filtered at last note)
