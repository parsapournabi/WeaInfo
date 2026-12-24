# Performance and diagnostics

## BBR + fq
```bash
printf 'net.core.default_qdisc=fq\nnet.ipv4.tcp_congestion_control=bbr\n' > /etc/sysctl.d/99-bbr.conf
sysctl --system
sysctl net.ipv4.tcp_congestion_control
```

## Bandwidth (iperf3)
**Seen:** iperf2 and iperf3 cannot talk to each other. Use the same one on both ends.
```bash
iperf3 -s                          # server (open 5201 temporarily)
iperf3 -c <VPS_IP> -P 4 -t 30      # upload
iperf3 -c <VPS_IP> -P 4 -t 30 -R   # download
```

## Simulate jitter
On a test machine: on a live server this also affects SSH.
```bash
tc qdisc add dev eth0 root netem delay 100ms 20ms
tc qdisc del dev eth0 root
```

## Capture with precise timestamps
```bash
tcpdump -ni eth0 -tttt --time-stamp-precision=nano port 8443
```
