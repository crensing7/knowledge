- Cryptographic network protocol used to securely access, manage, transfer data between remote computers
- Replaces insecure protocols like [[Telnet (Teletype Network)]] or [[FTP (File Transfer Protocol)|FTP]]
- [[TCP-UDP Ports#^713294|Port 22]] - [[TCP (Transport Control Protocol)|TCP]]
- Allows file transfer with [[FTP (File Transfer Protocol)#^3190d2|SFTP]] or [[SCP (Secure Copy Protocol)|SCP]]
- Switches can be accessed by assigning an [[IP Address (Internet Protocol Address)|IP]] address and default gateway to an [[Multilayer Switch#^50fbbd|SVI]]
- Versions
	- Cisco IOS images that support SSH will have K9 in their name
	- 1 : 1995
	- 2 : 2006
- FQDN is used to name the [[RSA (Rivest-Shamir-Adleman)|RSA]] keys
## Basics
- Secure Shell
- Communication Protocol (http, ftp)
- Encrypted traffic
- Used in Terminal
## Client/ Server
- Client
    - SSH
- Server
    - SSHD (Secure Shell Daemon)
    - Config file
## Auth Methods
- Password
    - ssh user@host-address
    - pass:
- Public/ Private Key
    - Generate keys on machine
- Host Based
    - List of known hosts
## Permissions
- Private key
	- 600
- Public key
	- 644
- SSH Directory
	- 700
- Authorized Keys
	- 600
## Troubleshooting
- Is the agent running
    - Windows
        - Use sc command to query or start or restart
    - Linux
        - sudo systemctl restart ssh
- Are the keys added to local agent
- Is the correct email added \[-C "email"] for Github
- Are the keys correct format
- Are the keys added to host authorized keys
    - chmod 700 ~/.ssh
    - chmod 600 ~/.ssh/authorized_keys
    - chown user:user ~/.ssh
    - chown user:user ~/.ssh/authorized_keys
- Is the server configured properly
    - PubkeyAuthentication yes
    - AuthorizedKeysFile .ssh/authorized_keys
## Change author/committer
```
git filter-repo --commit-callback '
	commit.committer_name = b"[name]"
	commit.committer_email = b"[email]"
	' --name-callback '
	return b"[name]"
	' --email-callback '
	return b"[email]"
	'
```