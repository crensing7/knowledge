- Technique that allows multiple devices on a private network to share a single public [[IP Address (Internet Protocol Address)|IP Address]]
- Features
	- Conserves public addresses
	- Provides network security
	- Enables private networks to connect to the internet
- Methods
	- Source NAT
		- Translates private [[IP Address (Internet Protocol Address)|IP address]] into public address that can be routed over the internet
- Types
	- Static
		- One private, one public 
		- Inside
			- Inside the network
		- Outside
			- Outside the network
		- Local
			- Address used internally by the device
		- Global
			- Address used to externally access the device
	- Dynamic
		- Multiple private, multiple public
		- [[ACL (Access Control List)|ACL]] used to identify which traffic should be translated
			- Source permitted
				- Translated
			- Source denied
				- Not translated, not dropped
		- Pool
			- Used to define the group of available inside global addresses
			- Mappings will time out to give room for other addresses to be translated
			- If there are no available maps in the pool the packet will be dropped
	- PAT (Port Address Translation)
			- Multiple private, one public
			- Translates address as well as port number
			- Converts each private address to a port that is appended to the same inside global address










