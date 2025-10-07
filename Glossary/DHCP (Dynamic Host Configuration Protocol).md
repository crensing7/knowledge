- Protocol used to automatically assign [[IP Address (Internet Protocol Address)|IP address]] and configuration settings to devices
- [[TCP-UDP Ports#^3f7b5f|Port 67]] - [[UDP (User Datagram Protocol)|UDP]] : Servers
- [[TCP-UDP Ports#^2a394f|Port 68]] - [[UDP (User Datagram Protocol)|UDP]] : Clients
- Relay
	- When using a centralized server, broadcast messages will not reach outside the LAN
	- Router will forward DHCP messages to the remote server
- Operation
	- Discovery ^31a29d
		- [[Client]] sends broadcast message to find server
		- ==Address of 0.0.0.0 used before assignment
	- Offer
		- DHCP server responds with available [[IP Address (Internet Protocol Address)|IP address]] 
	- Request
		- [[Client]] replies with request to use chosen [[IP Address (Internet Protocol Address)|IP address]] 
	- Acknowledgement
		- [[Glossary/Server]] confirms the lease of the [[IP Address (Internet Protocol Address)|IP address]] 
	- Nak 
		- Not Acknowledged, denies request
- Functions
	- Assignment
	- Lease Management
	- Configuration
		- [[Subnet]]
		- [[Default Gateway]]
		- [[DNS (Domain Name System)|DNS Server Address]]
		- [[NTP (Network Time Protocol)|NTP]]
	- Prevent Conflicts
	- Simplify Management
- Types
	- Dynamic
		- [[Glossary/Server]] assigns from pool, which expires after lease
	- Static
		- [[Glossary/Server]] assigns device reserved IP address based on [[MAC Address (Media Access Control Address)|MAC Address]]
- Options
	- 82 (DHCP Relay Agent Information Option)
		- Provides additional information about which relay agent received the client's message
		- Agents can add this option to messages they forward to the remote DHCP server













