- [[Dynamic Routing]] [[IGP (Interior Gateway Protocol)|IGP]] protocol
- Distance Vector
	- Each router is one hop, regardless of interface speed
	- Max hop count is 15
- Versions
	- v1
		- IPv4
		- Only advertises classful addresses
		- Doesn't support [[VLSM (Variable Length Subnet Masking)|VLSM]] or [[CIDR (Classless Inter-Domain Routing)|CIDR]]
		- ==Doesn't send [[Subnet]] information
		- Broadcast to 255.255.255.255
	- v2
		- IPv4
		- Supports [[VLSM (Variable Length Subnet Masking)|VLSM]] and [[CIDR (Classless Inter-Domain Routing)|CIDR]]
		- Sends [[Subnet]] information
		- [[Multicast Address]] to 244.0.0.9
	- ng
		- IPv6
- Message Types
	- By default, tables are shared every 30 seconds
	- Request
		- Ask neighbor to send routing table
	- Response
		- Send local routes to neighbor











