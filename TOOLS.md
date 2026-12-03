# ThreatStrike Legion tool list

All 86 tools in the app: 69 offensive and 17 defensive, in 15 categories. This
list matches v0.6.1.

Legion doesn't bundle the tools. The Tool Status page checks which ones you
have and can install the rest. Five of them only run on Linux and are marked
below.

---

## Red Team (69)

### Recon & OSINT (11)
- **subfinder** - Subdomain discovery
- **amass** - Attack-surface mapping
- **theHarvester** - Email and host OSINT
- **sherlock** - Username hunting across platforms
- **maigret** - Username profiling
- **holehe** - Email-account existence check
- **spiderfoot** - OSINT automation framework
- **recon-ng** - Modular recon framework
- **shodan** - Shodan search client
- **metagoofil** - Document metadata harvester
- **wafw00f** - WAF fingerprinting

### Web Recon (12)
- **httpx** - Fast HTTP probing
- **katana** - Web crawler
- **gau** - Historical URL fetch (getallurls)
- **ffuf** - Web fuzzer
- **feroxbuster** - Recursive content discovery
- **arjun** - HTTP parameter discovery
- **whatweb** - Web fingerprinting
- **wpscan** - WordPress vulnerability scanner
- **nikto** - Web server scanner
- **dnsx** - DNS toolkit (resolve, brute, wildcard filtering)
- **gowitness** - Web screenshot and reporting
- **kiterunner** - API route discovery and content scanning

### Vuln Scanning (12)
- **nuclei** - Template-based vulnerability scanner
- **XSStrike** - XSS detection and exploitation
- **trufflehog** - Secrets scanning across git history and filesystems
- **sqlmap** - SQL injection
- **dalfox** - XSS scanner
- **commix** - Command injection
- **corsy** - CORS misconfiguration scanner
- **wapiti** - Web app vulnerability scanner
- **jwt_tool** - Analyze, tamper, forge and crack JWTs
- **trivy** - CVE / misconfig / secret scanner
- **gitleaks** - Hardcoded-secret detection
- **searchsploit** - Exploit-DB search

### Network (7)
- **nmap** - Network and service scanner
- **rustscan** - Fast port scanner
- **masscan** - Mass port scanner
- **naabu** - Fast port scanner with service discovery
- **netdiscover** - ARP discovery (Linux only)
- **enum4linux** - SMB enumeration
- **smbmap** - SMB share enumeration

### Passwords (5)
- **hashcat** - GPU password cracking
- **john** - John the Ripper password cracking
- **hydra** - Online login brute force
- **cewl** - Wordlist generator from web content
- **crunch** - Wordlist builder

### Post Exploitation (7)
- **impacket** - Windows / AD attack suite
- **nxc / crackmapexec** - Active Directory testing (NetExec)
- **evil-winrm** - WinRM shell
- **smbclient** - SMB client
- **chisel** - Fast TCP/UDP tunnel over HTTP
- **ligolo-ng** - Tunneling / pivoting
- **Payloads** - Downloader for linpeas, winpeas, and pspy

### Exploitation (1)
- **metasploit** - Exploitation framework (full GUI: module browser, workspace, host detail, sessions, console)

### Reverse Engineering (4)
- **ghidra** - NSA decompiler, headless auto-analysis
- **radare2** - Disassembler / binary analysis
- **jadx** - Android (APK/DEX) decompiler
- **apktool** - APK decode / rebuild

### Fuzzers (1)
- **gobuster** - Directory and DNS brute force

### Wireless (6)
- **aircrack-ng** - WPA/WPA2 PSK crack from capture
- **airodump-ng** - AP scan and handshake capture
- **hcxdumptool** - PMKID and 4-way handshake capture (Linux only)
- **wifite** - Automated WPA/WPS cracking (Linux only)
- **bettercap** - Wi-Fi and BLE recon, MITM
- **bluetoothctl** - Bluetooth scan and pair (Linux only)

### Cloud (3)
- **CloudFox** - AWS / Azure / GCP attack-surface enumeration
- **Prowler** - Cloud security posture and compliance auditing
- **ScoutSuite** - Multi-cloud misconfiguration assessment

---

## Blue Team (17)

### DFIR (4)
- **volatility3** - Memory forensics
- **sleuthkit** (fls) - Disk filesystem walk
- **log2timeline.py** (plaso) - Forensic timeline construction (Linux only)
- **evtx_dump** - Windows event log parser and exporter

### Threat Hunting (5)
- **yara** - Pattern matching
- **sigma-cli** - Detection-rule conversion
- **chainsaw** - Windows event-log hunt
- **hayabusa** - Windows event timeline
- **Zircolite** - Sigma-based detection on Windows event logs

### Network Defense (3)
- **suricata** - IDS replay on pcap
- **zeek** - Protocol analyzer
- **tshark** - Command-line Wireshark

### Malware Analysis (5)
- **capa** - Capability detection
- **floss** - Deobfuscated string extraction
- **clamscan** - AV signature scan
- **ssdeep** - Fuzzy hashing
- **exiftool** - Metadata extraction

---

## Bundled wordlists

Six wordlists ship with the app. Pick them from a dropdown in the tool forms
(ffuf, gobuster, hashcat, john, hydra and others):

- **web-common.txt** - Common web paths and files
- **web-raft-small.txt** - RAFT small web content
- **dns-subdomains-5000.txt** - Top 5,000 DNS subdomains
- **users-common.txt** - Common usernames
- **users-top-shortlist.txt** - Top usernames (shortlist)
- **pass-common.txt** - Common passwords

### More wordlists

The **Kali Wordlists** button on the Tool Status page downloads the
[SecLists](https://github.com/danielmiessler/SecLists) collection and
`rockyou.txt`. It's about a 1 GB download, saved to `~/.threatstrike/wordlists`.
After that, the tool forms and the AI agent can use them.

---

Want a tool added? [Open a feature request](https://github.com/AquaLaminated/threatstrike-legion/issues/new/choose).
