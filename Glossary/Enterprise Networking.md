- Methods
	- Traditional
		- Engineers would manage devices individually 
		- Typos, misconfigs, time-consuming, inefficient
	- Automation
		- SDN, Ansible, Puppet, scripts
		- Scalable, fast changes, troubleshooting, policy compliance, cheaper
- Logical Planes
	- Data
		- All tasks involved in forwarding user data from one interface to another
			- [[VLAN (Virtual LAN)|VLAN]] tags, [[NAT (Network Address Translation)|NAT]], [[ACL (Access Control List)|ACL]], [[Cisco Port Security]], [[Routing]]
	- Control
		- Controls what the data plane does
			- Build [[Routing]] table, [[MAC Address (Media Access Control Address)|MAC]] address table, [[ARP (Address Resolution Protocol)|ARP]] table, [[STP (Spanning Tree Protocol)|STP]] creation
	- Management
		- Doesn't effect data, only the devices themselves
			- [[SSH (Secure Shell)|SSH]], [[Syslog]], [[SNMP (Simple Network Management Protocol)|SNMP]], [[NTP (Network Time Protocol)|NTP]]
- Processing
	- Control and Management are run by the [[CPU]]
	- Data is run by an ASIC (Application Specific Integrated Circuit)
	- Tables are stored in TCAM (Ternary Content-Addressable Memory)








