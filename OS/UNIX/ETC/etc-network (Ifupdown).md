- interfaces
```
// Basic manual IP config 
auto [interface]                    // Enable on startup
iface [interface] inet/inet6 static/dhcp
	address [address]
	netmask [mask]
	gateway [address]
	dns-nameserver [address]

// Interface down
sudo ifdown [interface] 

// Interface up
sudo ifup [interface] 
```
