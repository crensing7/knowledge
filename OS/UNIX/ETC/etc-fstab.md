```
[device] [mount] [type] [options] [dump] [pass]
```
## Options
- defaults
	- rw, auto, exec, dev, suid, nouser, async
- ro
	- Read-only
	- rw
		- Read/Write
- auto
	- Automatically mount at boot
	- noauto
- user
	- Allows non-root to mount
	- nouser
- sync
	- Writes are synchronous
	- async
- relatime
	- Only update access time if modified since last access
	- noatime
		- Don't update access times
	- nodiratime
		- Don't update directory access time
- errors=remount-ro
	- Remount as read-only on error
- noexec
	- Don't allow binaries to be executed
- nosuid
	- Ignore setuid bits
- nodev
	- Don't interpret device files 
- bind
	- Bind mount directory elsewhere
- quota
	- Enable disk quota
## Dump (Legacy)
- Used by dump backup utility 
- 0 : Don't backup
- 1 : Will backup
## Pass
- Controls fsck order at boot
- 0 : No fsck
- 1 : First (usually /)
- 2 : Parallel after first




