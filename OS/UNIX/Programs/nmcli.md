### Connection
- Show connection information
```
nmcli connection show [ID]
```
- Interface connection editor
```
nmcli connection edit [ID]
```
- Set static [[IP Address (Internet Protocol Address)|IP]]
```
nmcli connection modify [ID] ipv4.addresses [address/prefix]
nmcli connection modify [ID] ipv4.gateway [address]
nmcli connection modify [ID] ipv4.dns [address]
nmcli connection modify [ID] ipv4.method manual
```
- Connection up/down
```
nmcli connection up/down [ID]
```
### Device
- Show device configurations
```
nmcli device show
```
- Print [[802.11 (Wi-Fi)|Wi-Fi]] password and QR code
```
nmcli device wifi show-password
```
- List [[802.11 (Wi-Fi)|Wi-Fi]] networks 
```
nmcli device wifi list
```
- Connect to [[802.11 (Wi-Fi)|Wi-Fi]]
```
nmcli device wifi connect [SSID] password [password]
```
## Reload connection
```
nmcli connection reload
nmcli device reapply [ID]
```