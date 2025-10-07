- PDU for [[OSI Model (Open Systems Interconnection Model)|OSI]] and [[TCP-IP Model]]
- Contains [[MAC Address (Media Access Control Address)|MAC]] addresses
- Used for delivery within a [[LAN (Local Area Network)|LAN]]
- Minimum frame size   : 64 bytes
- Header + Trailer     : 18 bytes
- Minimum payload size : 46 bytes 
- Structure
	- Frame Start
		- Preamble
			- 7 bytes
			- 10101010
			- Allows for synchronization of clocks
		- SFD (Start Frame Delimiter)
			- 1 byte
			- 10101011
			- Marks the beginning of the frame
	- Ethernet Header
		- Destination [[MAC Address (Media Access Control Address)|MAC]]
			- 6 bytes
			- Defines address
		- Source [[MAC Address (Media Access Control Address)|MAC]]
			- 6 bytes
			- Defines address
		- [[802.1Q (VLAN Tagging)|802.1Q]] Tag (Optional) ^033bc0
			- 4 bytes
			- TPID (Tag Protocol Identifier)
				- 2 bytes
				- 0x8100 : Always this value, indicates tag
			- TCI (Tag Control Information)
				- PCP (Priority Code Point)
					- 3 bits
					- Used for [[CoS (Class of Service)|CoS]]
				- DEI (Drop Eligible Indicator)
					- 1 bit
					- Frames that can be dropped
				- VID (VLAN ID)
					- 12 bits
					- MOST IMPORTANT
					- Identifies the VLAN the frame belongs to
		- Type or Length
			- 2 bytes
			- value<1500
				- Length 
			- value>1536
				- EtherType
				- 0x0800 = IPv4
				- 0x0806 = ARP
				- 0x86DD = IPv6
	- Trailer
		- FCS (Frame Check Sequence) 
			- 4 bytes
			- Runs [CRC](https://www.youtube.com/watch?v=izG7qT0EpBw) algorithm for error checking
- Other
	- LLC (Logical Link Control)
		- 3 bytes
		- Destination, Source, Control
		- 0xAA indicates SNAP usage
	- SNAP (Subnetwork Access Protocol)
		- 5 bytes
		- OUI (3 bytes)
			- Identifies organization defining the protocol
		- PID (2 bytes)
			- Identifies the network layer protocol via EtherType










