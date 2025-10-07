- task_struct \*current
	- stores current process being run
- sockaddr
```
uint16_t: sa_family;  // Socket Type (internet, bluetooth, unix)
uint8_t : sa_data[14];
```
- sockaddr_in
```
uint16_t: sin_family; // Socket Type (internet, bluetooth, unix)
uint16_t: sin_port;   // Port
uint32_t: sin_addr;   // Interface Address
uint8_t : __pad[8];

AF_INET == 2 // Internet Socket
htons(port)  // Host to network translation for port (big endian conversion) 
{inet_addr("127.0.0.1")} // Address to listen on (big endian conversion)
{0}
```
