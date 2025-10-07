- NetworkManager.conf
```
[main]                      // What config backends are read
plugins=ifupdown,keyfile

[ifupdown]
managed=false               // If true, will override ifupdown

[device]                    

[logging]

// Restart service
sudo systemctl restart NetworkManager
```
- system-connections/
	- Stores saved network profiles
```
id
uuid
type
interface-name

[wifi]
mode
ssid

[wifi-security]
auth-alg
key-mgmt
psk

[ipv4]
method

[ipv6]
method
```
- dispatcher.d/
	- Runs scripts when interfaces change status
