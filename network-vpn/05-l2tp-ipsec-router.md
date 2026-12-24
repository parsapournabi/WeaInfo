# L2TP/IPsec

| Protocol | Encryption | Use |
|---|---|---|
| PPTP | Broken | Never |
| L2TP alone | None | Never |
| L2TP/IPsec | Good | Routers without Xray support |

It is not obfuscated: filtering systems can identify and block it.

**Seen:** phone and router both connected; sites were still filtered from the router's LAN.

Reference config for strongSwan (`ipsec version` shows yours; Libreswan syntax differs). Not a copy of my server files.

```bash
apt install strongswan-starter xl2tpd ppp
```

`/etc/ipsec.conf`
```
config setup
    uniqueids=no

conn L2TP-PSK
    keyexchange=ikev1
    authby=secret
    type=transport
    ike=aes256-sha1-modp2048!
    esp=aes256-sha1!
    left=%any
    leftprotoport=17/1701
    right=%any
    rightprotoport=17/%any
    forceencaps=yes
    dpdaction=clear
    dpddelay=30s
    auto=add
```

`/etc/ipsec.secrets`
```
%any %any : PSK "<PSK>"
```

`/etc/xl2tpd/xl2tpd.conf`
```
[lns default]
ip range = 10.10.10.10-10.10.10.100
local ip = 10.10.10.1
require authentication = yes
pppoptfile = /etc/ppp/options.xl2tpd
length bit = yes
name = l2tpd
```

`/etc/ppp/options.xl2tpd`
```
require-mschap-v2
ms-dns 1.1.1.1
ms-dns 8.8.8.8
auth
mtu 1280
mru 1280
noccp
lcp-echo-interval 30
lcp-echo-failure 4
```

`/etc/ppp/chap-secrets`
```
"<USER>" l2tpd "<PASSWORD>" *
```

## Forwarding with UFW
Replace `eth0` with the interface from `ip route get 1.1.1.1`.

`/etc/ufw/sysctl.conf`: add `net/ipv4/ip_forward=1`

`/etc/ufw/before.rules`, above `*filter`:
```
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 10.10.10.0/24 -o eth0 -j MASQUERADE
COMMIT
*mangle
:FORWARD ACCEPT [0:0]
-A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
COMMIT
```
Inside `*filter`, before its `COMMIT`:
```
-A ufw-before-input -p udp --dport 1701 -m policy --dir in --pol ipsec -j ACCEPT
-A ufw-before-forward -i ppp+ -s 10.10.10.0/24 -j ACCEPT
-A ufw-before-forward -o ppp+ -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```
```bash
ufw allow 500/udp && ufw allow 4500/udp && ufw reload
systemctl enable --now strongswan-starter xl2tpd
systemctl restart strongswan-starter xl2tpd
```

## Router client
| Field | Value |
|---|---|
| Mode | L2TP with IPsec |
| Server | `<VPS_IP>` |
| Pre-shared key | `<PSK>` |
| Login | `<USER>` / `<PASSWORD>` |
| Proposal | IKEv1, DH 14, AES-256, SHA1, transport |

## Connected, but LAN still filtered
| Check | How | Fix |
|---|---|---|
| LAN traffic reaches server | `tcpdump -ni ppp0` while browsing | Nothing there: enable the router's "default gateway / all traffic" option |
| DNS | `nslookup youtube.com` returns a private or block-page IP | Set router DHCP DNS to 1.1.1.1 |
| IPv6 bypass | Device has a public IPv6 | Disable IPv6 on the router LAN |
| NAT | Counters in `iptables -t nat -L -n -v` | Fix MASQUERADE interface |
| MTU | Pages half-load | MSS clamp, MTU 1280 |
