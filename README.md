# Nmap Network Scan and Vulnerability Assessment

## Objective
To find open ports, services and known weaknesses on a deliberately vulnerable machine, and recommend fixes.

## Lab Setup
| Machine | Role | IP address |
|---|---|---|
| Kali Linux | Scanner | 192.168.56.102 |
| Metasploitable 2 | Target | 192.168.56.101 |

Both ran in VirtualBox on a host-only network, isolated from the internet during scanning.

## Commands Used
| Command | Purpose |
|---|---|
| `sudo nmap -sn 192.168.56.0/24` | Find live hosts |
| `nmap -sV 192.168.56.101` | Detect services and versions |
| `sudo nmap -sS -sV -O -p- 192.168.56.101` | Scan all ports and guess the OS |
| `sudo nmap -sV --script vuln 192.168.56.101` | Check for known vulnerabilities |

## Results
- The default scan (1,000 ports) found 23 open ports.
- The full scan found 30 open ports, including 3632 (distccd).
- The operating system was identified as Linux 2.6.x.

## Key Findings
| Port | Finding | Risk | Recommendation |
|---|---|---|---|
| 1524 | Open root shell | Critical | Remove the backdoor and rebuild the system |
| 21 | vsftpd 2.3.4 backdoor (CVE-2011-2523) | Critical | Replace with a trusted, updated version |
| 1099 | Java RMI flagged as vulnerable | High | Disable remote class loading and restrict access |
| 5432 | PostgreSQL SSL flaw (CVE-2014-0224) | Medium | Update OpenSSL and restrict access |

## General Recommendations
- Close services that are not needed.
- Replace Telnet with SSH.
- Use a firewall and keep software updated.

## What I Learned
I learned to build an isolated lab, use different Nmap scans, and read the results. Scanning all ports showed services that the default scan missed.

## Screenshots
### Host-only network settings
![Network settings 1](screenshots/proj1.png)
![Network settings 2](screenshots/proj2.png)

### Host discovery and IP addresses
![Discovery](screenshots/discovery.png)
![Kali IP](screenshots/kali-ip.png)
![Metasploitable IP](screenshots/metasploitable-ip.png)

### Full port scan
![Full scan 1](screenshots/fullscan1.png)
![Full scan 2](screenshots/fullscan2.png)

### Vulnerability scan
![Vulnerability scan 1](screenshots/vuln1.png)
![Vulnerability scan 2](screenshots/vuln2.png)

*Performed only on my own lab machines, for learning.*
