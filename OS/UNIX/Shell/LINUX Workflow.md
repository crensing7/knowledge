- Change default dirs
```
vim ~/.config/user-dirs.dirs
vim ~/.config/gtk-3.0/bookmarks
```
- Mount drive
```
mkdir /mnt/[path]
mount -t [fs] /dev/[sdX] /mnt/[path]
```
- Automatically mount the drive at boot
```
sudo vim /etc/fstab
uuid=UUID /mnt/[path] ext4 defaults 0 2 
systemctl daemon-reload
sudo mount -a
```
- Get dir of script
```
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
```