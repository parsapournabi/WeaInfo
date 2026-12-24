# Firewall

## UFW
```bash
ufw default deny incoming
ufw default allow outgoing
ufw limit 22/tcp                 # do this before enable
ufw allow 443/tcp
ufw allow 2083/tcp
ufw allow 8443/tcp
ufw allow from <ADMIN_IP> to any port <PANEL_PORT> proto tcp
ufw enable
ufw status numbered
```

| Task | Command |
|---|---|
| What is listening | `ss -tulpn` |
| Delete a rule | `ufw delete <number>` |
| See drops | `ufw logging on; grep 'UFW BLOCK' /var/log/ufw.log` |

- Open UDP only for inbounds that use UDP.
- Disabled a service? Remove its rules (e.g. `ufw delete allow 500/udp`, `ufw delete allow 4500/udp`).
- A provider firewall, if enabled, is a second layer: check both.
- Use SSH keys and set `PasswordAuthentication no` after testing key login.

## Read iptables (without changing it)
| Task | Command |
|---|---|
| Filter rules with counters | `iptables -L -n -v` |
| NAT rules | `iptables -t nat -L -n -v` |
| Rules as commands | `iptables -S` |
| Backup | `iptables-save > iptables.backup` |
