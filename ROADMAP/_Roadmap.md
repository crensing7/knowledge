### 🧱 PHASE 1: Core Systems Knowledge (Ongoing Now)

**Goal**: Understand how systems and networks actually work at a low level.
#### ✅ Topics:
- **Advanced Linux Networking**
    - [x] Manual interface config (systemd-networkd, iproute2)
    - iptables/nftables
    - Routing tables and policy routing
    - VLANs, bridges, bonding
    - DNS resolution (systemd-resolved, `/etc/resolv.conf`, `dig`, `nslookup`)
- **Linux Internals**
    - Filesystems (`ext4`, inodes, `mount`, `fstab`)
    - `/proc` and `/sys`
    - Processes, scheduling, signals
    - Init systems: `systemd`, `init`, runlevels
- **C Programming (on Linux)**
    - Pointers, memory allocation
    - File I/O (`open`, `read`, `write`)
    - Sockets and basic networking (`socket()`, `bind()`, `recvfrom()`)
    - Inter-process communication: pipes, shared memory, message queues
- **Assembly & Architecture**
    - x86/x86_64 architecture
    - Stack/heap layout
    - Registers and calling conventions
    - Write shellcode
#### ✅ Projects:
- Set up a local DNS server with `bind9` or `dnsmasq`
- Write a TCP server in C (no libraries)
- Manually configure VLANs using `ip` and `bridge`
- Write your own `netcat` in C
- Dissect a binary with `gdb` and `strace`

### 💥 PHASE 2: Offensive Security (Hacking Techniques)

**Goal**: Learn how attacks work, how exploits are developed, and how to simulate them safely.
#### ✅ Topics:
- **Penetration Testing**
    - Kali Linux tools: `nmap`, `burpsuite`, `hydra`, `metasploit`, `sqlmap`, `john`
    - Attack techniques: MITM, phishing, password cracking, privilege escalation
- **Exploit Development**
    - Stack overflows, heap overflows
    - Return-oriented programming (ROP)
    - ASLR, NX, canaries — and bypassing them
- **Network Attacks**
    - ARP spoofing, DNS poisoning, sniffing
    - Wireshark and packet crafting (`scapy`, `libpcap`)
- **Web App Attacks**
    - XSS, CSRF, SSRF, IDOR, command injection
- **Post Exploitation**
    - Pivoting, tunneling, data exfiltration
#### ✅ Projects:
- Build your own vulnerable VM (like a mini Metasploitable)
- Exploit a buffer overflow in a local binary you wrote
- Capture and analyze traffic from an IoT device
- Set up and break a captive portal network
- Write a keylogger in C for Linux (educational use)

### 🛡 PHASE 3: Defensive Security & Countermeasures

**Goal**: Know how to detect, prevent, and respond to attacks.
#### ✅ Topics:
- **Linux Hardening**
    - File permissions, AppArmor/SELinux
    - Kernel tuning via `sysctl`
    - Log analysis with `journalctl`, `logwatch`
- **Security Monitoring**
    - Auditd
    - IDS/IPS: Snort, Suricata
    - SIEM tools: Wazuh, ELK stack
- **Reverse Engineering**
    - `gdb`, `objdump`, `radare2`, `ghidra`
    - Analyze malware and packed binaries
- **Digital Forensics**
    - Disk imaging (`dd`, `dcfldd`), timeline analysis
    - Memory forensics with Volatility
#### ✅ Projects:
- Hardening challenge: lock down a Linux server against a checklist
- Set up Wazuh or Suricata on your lab
- Reverse engineer a stripped C binary
- Perform live forensics on a running compromised VM

### ☁ PHASE 4: Real-World Simulation & Certifications (Apply & Prove)

**Goal**: Apply all your skills in real-world-like environments.
#### ✅ Build a Home Hacking Lab:
- Use **VirtualBox**, **VMware**, or real hardware.
- Set up:
    - Kali Linux (attacker)
    - Windows 10 (target)
    - Debian (victim server)
    - pfSense (firewall/router)
    - Active Directory lab
    - Vulnerable web apps (`DVWA`, `bWAPP`, `Mutillidae`)
#### ✅ Certifications (Optional but useful):
- **eJPT** (great entry-level pentest cert)
- **OSCP** (Offensive Security Certified Professional) – brutal but highly respected
- **CEH** (Certified Ethical Hacker) – more HR-friendly