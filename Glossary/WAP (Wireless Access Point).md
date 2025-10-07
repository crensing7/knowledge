- Networking device that extends a wired network by providing wireless connectivity
- Serves as a bridge between a wired [[Ethernet Standards|Ethernet]] network and [[Wi-Fi Standards|Wi-Fi]] devices
- Types
	- Standalone
	- Controller-Based
	- Mesh
	- Outdoor
- Deployment Methods
	- Cloud-Based
		- Autonomous AP in managed cloud
		- Data traffic sent to wired network
		- Management traffic sent to cloud
	- Autonomous
		- Don't rely on WLC (Wireless [[LAN (Local Area Network)|LAN]] Controller)
		- Configured individually through various methods
			- Console cable, [[Telnet (Teletype Network)|Telnet]], [[SSH (Secure Shell)|SSH]], Web interface
		- [[IP Address (Internet Protocol Address)|IP]] address should be configured for remote management
		- [[Wireless Networks#^e8857c|RF]] parameters must be manually configured
		- [[ACL (Access Control List)|ACL]] policies are handled individually
		- [[QoS (Quality of Service)|QoS]] rules are configured individually
		- No central management or monitoring
		- Connect to the network with a [[Switch#^77f512|trunk]] link
	- Lightweight ^a71dca
		- Functions are splits between AP and WLC
			- 'Split-MAC' architecture
			- X.509 [[Digital Certificate]] authentication between the two
			- [[CAPWAP (Control and Provisioning of WAP)|CAPWAP]] ^eed22d
			- AP handles real-time operations
				- Transmitting and receiving traffic
				- Encrypting decrypting traffic
				- Sending out messages
				- Connected to WLC with [[Switch#^2f4551|access]] port
			- WLC handles management
				- [[Wireless Networks#^e8857c|RF]] parameters
				- [[ACL (Access Control List)|ACL]] policies
				- [[QoS (Quality of Service)|QoS]] rules 
				- Authentication
				- Configuration of AP
		- Benefits
			- Scalability
			- Dynamic channel management
			- Transmit power optimization
			- Self-healing wireless coverage
			- Seamless roaming
			- Client load balancing
			- Security management
		- Modes
			- Local
				- Offers BSS for clients
			- FlexConnect
				- Offers one or more BSS for clients
				- Can switch to wired mode if tunnel connection dies
			- Sniffer
				- Does not offer BSS
				- Dedicated to capturing frames and sending them to management server
			- Monitor
				- Does not offer BSS
				- Dedicated to capturing frames and detecting rogue devices
				- Can de-authenticate rogue devices
			- Rogue Detector
				- Doesn't even use radio
				- Receives information from WLC and compares that to wired transmissions to detect rogue devices
			- SE-Connect (Spectrum Expert Connect)
				- Does not offer BSS
				- Dedicated to [[Wireless Networks#^e8857c|RF]] spectrum analysis
			- Bridge/Mesh
				- Long distance wireless connection between local wired networks
			- Flex plus Bridge
				- Combine FlexConnect functionality to Bridge/Mesh mode









