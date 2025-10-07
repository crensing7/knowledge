- ip
	- address
		- IP addresses and interfaces 
	- link
		- Network devices
	- route
		- Routing table
	- neigh
		- ARP/neighbor cache
## Config
- Interface up/down
```
ip link set dev [interface] up/down
```
- Temporary config
```
ip addr add [address/prefix] dev [interface]
ip route add default via [address]
```