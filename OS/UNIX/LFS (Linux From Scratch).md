# Part 1+2
## Step 1 (Initial Setup)
- Create virtual machine
- Install host operating system
- Add storage device
- Partition storage device
	- sudo gdisk /dev/\[storage device]
		- 1024 Kb : EF02 BIOS boot partition
		- 200  Mb : 8300 /boot
		- 2    Gb : 8200 swap
		- 20   Gb : 8300 host
- Format partitions
	- mkfs.ext2 -m0 /dev/vdb2
	- mkswap /dev/vdb3
	- mkfs.ext4 /dev/vdb4
## Step 2 (Partitions)
- export LFS=/mnt/lfs
	- Sets environment variable for path to root which allows easier commands
- umask 022
	- Changes default permissions to remove write access from groups and others
- Mount partition
	- mkdir -pv $LFS
	- mount -v -t ext4 /dev/vdb4 $LFS
- Enable swap
	- /sbin/swapon -v /dev/vdb3
- Change ownership
	- chown root:root $LFS
	- chmod 755 $LFS
## Step 3 (Packages)
- Create directory to hold packages
	- mkdir -v $LFS/sources
	- chmod -v a+wt $LFS/sources
- Get packages
	- wget /linuxfromscratch.org/lfs/downloads/stable/wget-list
	- wget -c wget-list
- Change ownership for packages
	- chown root:root $LFS/sources/*
## Step 4 (Preparation)
- Make base file system
	- mkdir -pv $LFS/{etc/var/lib64/tools} $LFS/usr/{bin,lib,sbin}
	- for i in bin lib sbin; do
		- ln -sv usr/$i \$LFS/\$i
	- done
- Change ownership for filesystem
	- chown -v lfs $LFS/{usr{,/}/var/etc/tools/lib64}
- Create login scripts for lfs user
	- su - lfs
```
- cat > ~/.bash_profile << "EOF"
- exec env -i HOME=\$HOME TERM=\$TERM PS1='\u:\w\\$ ' /bin/bash
	- Replaces the running shell with a new one and only retains HOME TERM env variables
- EOF
```
```
- cat > ~/.bashrc << "EOF"
- set +h
	- Forces bash to relookup binaries by disabling PATH hash functionality
- LFS=/mnt/lfs
	- Described in Step 2
- umask 022
	- Described in Step 2
- LC_ALL=POSIX
	- Controls message standardization
- LFS_TGT=$(uname -m)-lfs-linux-gnu
	- Sets machine description for use when building compiler and linker
- PATH=/usr/bin
	- Sets default path
- if \[ ! -L /bin ]; then PATH=/bin:$PATH; fi
	- Checks for /bin symlink and adds to path
- PATH=$LFS/tools/bin:\$PATH
	- Adds LFS bin ahead of path so that it is used instead of host
- CONFIG_SITE=$LFS/usr/share/config.site
	- Uses LFS configuration files instead of host
- export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
	- export variables
- EOF
```
## Part 5 (Compiling)

















