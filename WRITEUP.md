# CoffeeMatcha B2R — Penetration Test Write-up

**Target:** 192.168.2.129  
**Attacker:** 192.168.2.128 (Kali Linux)  
**Date:** 2026-12-20  
**Result:** Root shell obtained. Root flag captured from `/root/Firmus_Root.txt`.

---

## 1. Summary

The target is a Linux machine running Ubuntu 22.04. It exposes three TCP services: FTP (21), HTTP (80), and a CMS Made Simple web application (8353). The FTP service and the main website did not lead to a shell. The real entry point was the CMS Made Simple 2.2.9 application on port 8353. I used a public SQL injection (CVE-2019-9053) to get the admin password hash, cracked it with hashcat, logged in, uploaded a PHP webshell through the File Manager, and got a `www-data` shell. Then I escalated to root using a local privilege escalation issue and read the root flag.

---

## 2. Scope and Tools

- **Target:** 192.168.2.129
- **Tools:** Nmap 7.99, Gobuster 3.8.2, curl, hashcat, netcat, Metasploit (tried, not used in final chain), manual PHP webshell
- **Wordlists:** `/usr/share/wordlists/dirb/common.txt`, `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`, `/usr/share/wordlists/rockyou.txt`

---

## 3. Reconnaissance

### 3.1 Full Port Scan

A full TCP scan found three open ports:

| Port | Service | Version |
|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.5 |
| 80/tcp | HTTP | Apache httpd 2.4.52 (Ubuntu) |
| 8353/tcp | HTTP | Apache httpd 2.4.52 (Ubuntu) — CMS Made Simple |

Port 8353 showed the page title "Home - Coffee & Matcha Maintenance Portal" and the generator tag `CMS Made Simple - Copyright (C) 2004-2025`.

### 3.2 Website on Port 80

Port 80 hosts a static "CoffeeMatcha" page. Directory enumeration found only:

- `/components/` (empty)
- `/locales/` (only an empty `en.json`)
- `/subscribe` (form action, returns 404)
- `.htaccess`, `.htpasswd`, `server-status` (403)

No exploitable path was found on port 80.

### 3.3 FTP on Port 21

Anonymous login was denied. I did not find valid FTP credentials. The vsftpd 3.0.5 CVEs (CVE-2026-119567 and CVE-2026-119568) were considered but ruled out: both need conditions that were not met (a valid FTP account with `cmds_denied` configured, or FTPS with same source IP), and neither has a public PoC.

### 3.4 CMS Made Simple on Port 8353

The footer showed:
