# WireGuard over wstunnel: step-by-step setup

For networks where DPI drops WireGuard’s UDP · wstunnel 11.1.0 · 26 December 2026

## Before you start

You need a VPS outside the country (Ubuntu 24.04, x86-64), with TCP port 443 free, and a Linux or Windows computer. Download the client software before you need it.

Replace these placeholders wherever they appear:

- `SERVER_IP`: your VPS’s public IPv4 address
- `MY_SECRET`: a random string you create in step 4
- `..._KEY`: the keys you create in step 2

Traffic path: WireGuard → wstunnel (looks like a secure web connection on TCP 443) → your server → internet.

## 1. Install WireGuard on the server

Connect with SSH, then:

```bash
sudo -i
apt update && apt install -y wireguard
```

## 2. Create the keys

```bash
cd /etc/wireguard
umask 077
wg genkey | tee server.key | wg pubkey > server.pub
wg genkey | tee client.key | wg pubkey > client.pub
tail server.* client.*
```

Copy `client.key` and `server.pub` somewhere safe for step 6.

## 3. Configure and start WireGuard

Find your network interface name (the word after `dev`):

```bash
ip route show default
```

Create `/etc/wireguard/wg0.conf`. Change `eth0` if your interface has another name.

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.8.0.2/32
```

Turn on forwarding and start it:

```bash
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/99-wireguard.conf
sysctl --system
systemctl enable --now wg-quick@wg0
wg show
```

## 4. Run wstunnel on the server

```bash
cd /tmp
V=11.1.0
wget https://github.com/erebe/wstunnel/releases/download/v$V/wstunnel_${V}_linux_amd64.tar.gz
tar xzf wstunnel_${V}_linux_amd64.tar.gz wstunnel
install -m 755 wstunnel /usr/local/bin/wstunnel
openssl rand -hex 16
```

The last line prints your `MY_SECRET`. Now create `/etc/systemd/system/wstunnel.service`:

```ini
[Unit]
Description=wstunnel server for WireGuard
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/wstunnel server --restrict-to localhost:51820 --restrict-http-upgrade-path-prefix MY_SECRET wss://0.0.0.0:443
Restart=always
DynamicUser=yes
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now wstunnel
systemctl status wstunnel
```

## 5. Open the firewall

Allow **TCP 443** in your VPS provider’s firewall. If you use ufw, run `ufw allow 443/tcp`. Do not open UDP 51820: wstunnel reaches it from inside the server.

## 6A. Linux client

Install WireGuard, then wstunnel:

```bash
sudo apt update && sudo apt install -y wireguard
cd /tmp
V=11.1.0
wget https://github.com/erebe/wstunnel/releases/download/v$V/wstunnel_${V}_linux_amd64.tar.gz
tar xzf wstunnel_${V}_linux_amd64.tar.gz wstunnel
sudo install -m 755 wstunnel /usr/local/bin/wstunnel
```

Create `/etc/wireguard/wg0.conf`:

```ini
[Interface]
PrivateKey = CLIENT_PRIVATE_KEY
Address = 10.8.0.2/32
DNS = 1.1.1.1
MTU = 1280
PreUp = ip route replace SERVER_IP via $(ip route show default | awk '{print $3; exit}')
PostDown = ip route del SERVER_IP

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = 127.0.0.1:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

The `PreUp` line stops the wstunnel connection from looping into the tunnel. `::/0` stops IPv6 traffic from leaking around it.

In the first terminal, start wstunnel and leave it open:

```bash
wstunnel client --http-upgrade-path-prefix MY_SECRET -L "udp://51820:localhost:51820?timeout_sec=0" wss://SERVER_IP:443
```

In a second terminal:

```bash
sudo wg-quick up wg0
```

## 6B. Windows client

1. Install WireGuard from [wireguard.com/install](https://www.wireguard.com/install/).
2. Download `wstunnel_11.1.0_windows_amd64.tar.gz` from [the releases page](https://github.com/erebe/wstunnel/releases) and extract `wstunnel.exe` to `C:\wstunnel`.
3. In WireGuard, choose **Add empty tunnel**, paste this, and save:

```ini
[Interface]
PrivateKey = CLIENT_PRIVATE_KEY
Address = 10.8.0.2/32
DNS = 1.1.1.1
MTU = 1280

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = 127.0.0.1:51820
AllowedIPs = 0.0.0.0/1, 128.0.0.0/1, ::/1, 8000::/1
PersistentKeepalive = 25
```

The split `AllowedIPs` avoids WireGuard’s kill switch, which would block wstunnel.

4. Open Command Prompt as administrator and find your gateway (the Gateway column of the `0.0.0.0` row):

```bat
route print 0.0.0.0
```

5. Add the route and start wstunnel. Leave this window open.

```bat
route add SERVER_IP mask 255.255.255.255 YOUR_GATEWAY
C:\wstunnel\wstunnel.exe client --http-upgrade-path-prefix MY_SECRET -L "udp://51820:localhost:51820?timeout_sec=0" wss://SERVER_IP:443
```

6. Click **Activate** in WireGuard.

## 7. Test

- `sudo wg show` (Linux) or the WireGuard window (Windows) should show a recent handshake.
- `curl https://api.ipify.org` should print `SERVER_IP`.

When both work, delete `client.key` from the server.

## Troubleshooting

- **No handshake:** read the wstunnel window, and run `journalctl -u wstunnel -f` on the server. Check the secret, the keys and TCP 443.
- **Handshake but no websites:** on the server, `sysctl net.ipv4.ip_forward` must show 1, and the interface name in `PostUp` must be correct.
- **`resolvconf: command not found`:** run `sudo apt install resolvconf`.
- **Stops after changing Wi-Fi:** the gateway changed. On Linux, run `wg-quick down` and `up` again. On Windows, run `route delete SERVER_IP`, then add it again.
- **Server can’t be reached at all:** its IP may be blocked. Try a new IP or provider.

## Optional: make it harder to detect

The default certificate is self-signed, which can stand out. With your own domain pointing to the server:

1. Get a certificate, for example with `certbot certonly --standalone -d your.domain` (needs TCP 80 open).
2. Add `--tls-certificate /etc/letsencrypt/live/your.domain/fullchain.pem --tls-private-key /etc/letsencrypt/live/your.domain/privkey.pem` to the server command, before `wss://`.
3. Remove the `DynamicUser=yes` line so the service can read those files, then run `systemctl daemon-reload && systemctl restart wstunnel`.
4. On the client, add `--tls-verify-certificate` and use `wss://your.domain:443`.
5. Add `SERVER_IP your.domain` to the client’s hosts file, so reconnecting does not depend on DNS inside the tunnel.

## Easier alternative: AmneziaWG

If you don’t need standard WireGuard, or you want it on a phone, install the AmneziaVPN app, choose **Self-hosted VPN**, enter the server’s IP, username and password, and choose **Automatic**. If all UDP is blocked, add **XRay Reality** to the same server in the app.
