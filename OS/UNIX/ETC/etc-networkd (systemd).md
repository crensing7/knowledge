- Location
```
etc/systemd/network/[name].network
```
- Config
```
[Match]
Name=[interface]

[Network]
Address=[address/prefix]
Gateway=[address]
DNS=[address]
```