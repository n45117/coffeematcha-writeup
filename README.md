# CoffeeMatcha B2R — Write-up

Penetration test write-up for the **CoffeeMatcha** Boot2Root machine.

## Result

Root shell obtained. Root flag captured from `/root/Firmus_Root.txt`.

## Attack Chain

1. Full port scan → found CMS Made Simple 2.2.9 on port 8353
2. CVE-2019-9053 unauthenticated SQL injection → admin hash + salt
3. Hashcat mode 20 → password `shirlyverdugo1969`
4. Admin login → File Manager `.phtml` upload → `www-data` shell
5. Local Copy Fail vulnerability → root
6. `cat /root/Firmus_Root.txt`

## Files

- [Full Write-up](./WRITEUP.md)
- [Executive Summary](./executive-summary.md)
- [PDF Version](./coffeematcha-b2r-writeup.pdf)
- [Screenshots](./screenshots/)

## Target

| Item | Value |
|---|---|
| Target IP | 192.168.2.129 |
| Attacker IP | 192.168.2.128 (Kali Linux) |
| OS | Ubuntu 22.04 LTS |
| Open Ports | 21 (vsftpd 3.0.5), 80 (Apache 2.4.52), 8353 (CMSMS 2.2.9) |
| Date | 2026-12-20 |

## Disclaimer

This write-up is for educational purposes only. It was performed in a controlled CTF/B2R lab environment. Do not use these techniques against systems you do not own or have permission to test.
