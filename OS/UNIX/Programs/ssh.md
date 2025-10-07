## Basic
- eval "$(ssh-agent \[flags])" 
	- -s
        - Start agent 
	- -k
		- Kill agent
## Connection
- ssh \[flags] \[username]@\[hostname/IP]
	- Establishes a secure shell connection to a remote host over a network
	- p
		- Specifies port number
	- i
		- Specifies path to private key
## Keys
- ssh-keygen \[flags] \[key-type]
    - Generates ssh key pair of specified type
    - -p
        - Changes password for key
    - -t
        - Specifies key-type
    - -f
        - Specifies output file
    - -b
        - Specify bit length for RSA
    - -e
        - Export existing key to different format
    - -i
        - Import key from another format into OpenSSH format
    - -C
        - Adds comment to public key file
- ssh-add
    - -l
        - List keys that are added to the agent
    - \[key]
        - Adds key to ssh-agent
## Transfer
- ssh-copy-id \[flags] \[user@host]
    - Copies public key file from local to host computer
    - -i
        - Specifies the file to be copied
- scp \[file] \[user@host:path]
    - Transfer files between computers using SSH
    - -r
        - Recursive
## Config
```
~/.ssh/config
Host [name]
	HostName [address/hostname]
	User [user]
	Port 22
	IdentityFile [path]
```









