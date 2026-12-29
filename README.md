# InfoSec Labs & System Hardening

A collection of hands-on Information Security labs demonstrating network traffic analysis, isolated vulnerability/service discovery, and Linux access control hardening.

## Lab Report
- Full Report: `InfoSec_Lab_Report_Kubra_Asghar.pdf` (17 pages with step-by-step screenshots and observations)

## Labs Included

### 1. Network Traffic Monitoring & Analysis (Wireshark)
- Captured and inspected live network packets across DNS (UDP/53), ICMP, TCP, and UDP (QUIC/443).
- Compared plaintext HTTP (Port 80) against encrypted HTTPS/TLS (Port 443) using `Follow TCP Stream` to demonstrate how encryption protects data from packet sniffing and Man-in-the-Middle (MitM) attacks.

### 2. Network Discovery & Service Enumeration (Nmap)
- Built an isolated Host-only VMware subnet (`192.168.79.0/24`) with two Ubuntu 24.04 LTS virtual machines (Scanner & Target).
- Performed live host discovery (`nmap -sn 192.168.79.0/24`) and service/version enumeration (`nmap -sV 192.168.79.129`) to identify exposed entry points such as OpenSSH (Port 22).

### 3. Linux User Management & Hardening (Ubuntu 24.04 LTS)
- Enforced the Principle of Least Privilege (PoLP) by configuring separate `admin_user` (sudo) and restricted `guest_user` accounts.
- Configured system-wide password aging policies in `/etc/login.defs` (`PASS_MAX_DAYS 90`, `PASS_MIN_DAYS 7`, `PASS_WARN
  _AGE 14`).
- Restricted sensitive file access using `chmod 600` (`-rw-------`) and verified that unauthorized `sudo` reads to `/etc/shadow` are blocked for standard users.

## Tools & Environment
- Wireshark (v4.6.10) & Npcap
- Nmap (v7.98)
- VMware Workstation & Ubuntu 24.04 LTS
- Windows Command Prompt (`nslookup`, `ping`)
