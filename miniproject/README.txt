EWB Cybersecurity Mini Project — Evidence Folder
Name: Zayed al Qadri · Date: 26 Dec 2026 · Target: Metasploitable 2 @ 192.168.56.101 (host-only vboxnet0)

DELIVERABLES
  Report.pdf          5-page report (9 sections per guide)
  S1.png - S6.png     screenshots (host-only net / recon facts / quick scan / -sC -sV / vsftpd backdoor / nikto)

EVIDENCE FILES (.txt)
  whois.txt, dig.txt, recon_facts.txt      Passive recon on nmap.org (4 facts + CT note)
  discovery.txt, ping.txt                  Host discovery + reachability
  quick.txt, allports.txt                  Quick top-1000 + full 65535-port scan
  ver.txt, samba_ver.txt                   -sV -O versions + Samba 3.0.20
  scripts.txt                              -sC -sV default scripts (ftp-anon, http-title, smb)
  ftp_anon.txt, ftp_vuln.txt               Task 6.1: ftp-anon + ftp-vsftpd-backdoor (CVE-2011-2523 VULNERABLE)
  whatweb.txt, nikto.txt                   Task 6.3: web stack + nikto web audit
  searchsploit.txt, searchsploit_challenge.txt   Task 6.4: exploit-db lookups
  challenge_misc.txt                       Port 1524 root bind shell + telnet 23 (challenge)
  challenge_nfs.txt                        showmount -e → "/ *" export (challenge)
  challenge_mysql.txt                      MySQL 5.0.51a info (challenge)
  challenge_vnc.txt                        VNC protocol 3.3 / auth type 2 (challenge)

EVIDENCE FILES (.json)
  nvd_cves.json     NVD lookups: CVE-2011-2523 (9.8 Critical), CVE-2007-2447 (6.0 High v2) + scope notes
  certspotter.json  Certificate-transparency query for nmap.org (apex only, no subdomains)

RULES FOLLOWED
  No exploitation, no brute force. Only live proof step: ftp-vsftpd-backdoor script
  (runs the harmless 'id' command) on the isolated lab VM. All activity on local
  host-only network 192.168.56.0/24.
