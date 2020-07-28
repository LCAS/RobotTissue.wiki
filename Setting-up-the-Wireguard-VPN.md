## Instruction

In order to facilitate the remote teleoperation setting, we can rely on the LCAS VPN infrastructure which adopts the new WireGuard protocol. In order to do so, simply follow the next simple passages:

1. Install Wireguard (depending on the OS in use, follow the instruction on the official [website](https://www.wireguard.com/install/)

2. Get a personal certificate from Marc (our sys/cloud-admin), e.g `wg0.conf`

3. Set up the connection using `sudo wg-quick up <absolute-path-to-config-file>/wg0.conf`

4. If no error is shown in console, you should see a tick close to your machine while accessing the online [dashboard](https://vpn.lcas.group/wg.sh)

## Troubleshooting

While trying to follow the commands at point 3. above, if you get the following output in console:

```bash
pulver@AWm15:~$ sudo wg-quick up ~/Documents/lcas-vpn/ncnr_1.conf 
Warning: `/home/pulver/Documents/lcas-vpn/ncnr_1.conf' is world accessible
[#] ip link add ncnr_1 type wireguard
[#] wg setconf ncnr_1 /dev/fd/63
Warning: AllowedIP has nonzero host part: 10.99.97.1/24
Warning: AllowedIP has nonzero host part: 10.8.0.1/24
[#] ip -4 address add 10.99.97.4/24 dev ncnr_1
[#] ip -6 address add fd00::10:97:4/64 dev ncnr_1
[#] ip link set mtu 1420 up dev ncnr_1
[#] resolvconf -a tun.ncnr_1 -m 0 -x
/etc/resolvconf/update.d/libc: Warning: /etc/resolv.conf is not a symbolic link to /run/resolvconf/resolv.conf
[#] ip -4 route add 10.8.0.0/24 dev ncnr_1
[#] ip -4 route add 10.210.9.0/24 dev ncnr_1
RTNETLINK answers: File exists
[#] resolvconf -d tun.ncnr_1 -f
/etc/resolvconf/update.d/libc: Warning: /etc/resolv.conf is not a symbolic link to /run/resolvconf/resolv.conf
[#] ip link delete dev ncnr_1
pulver@AWm15:~$ 
```

this can resolved by

`bash
sudo dpkg-reconfigure resolvconf
`

NB: this has been tested only on Ubuntu 18.04

