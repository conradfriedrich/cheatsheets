# Security-Relevant Ports Cheat Sheet

---

| Port | Protocol | Service | Why it matters for security |
|---|---|---|---|
| 20 / 21 | TCP | FTP (20 = data, 21 = control) | Credentials and data in **cleartext**. Check for anonymous login. |
| 22 | TCP | SSH | Brute-force target. Also used for **tunneling / port forwarding** (pivoting). |
| 23 | TCP | Telnet | Cleartext remote shell. Common on IoT/network gear with default credentials. |
| 25 | TCP | SMTP | Mail relay. Look for open relays and user enumeration (VRFY/EXPN). Phishing delivery path. |
| 53 | TCP / UDP | DNS | UDP for queries. TCP for zone transfers (AXFR) and large responses. Used for **DNS tunneling / exfiltration** and amplification DDoS. |
| 67 / 68 | UDP | DHCP / BOOTP (67 = server, 68 = client) | Rogue DHCP servers and DHCP starvation can lead to MITM. |
| 69 | UDP | TFTP | No authentication. Often holds router/switch configs and boot images. |
| 80 | TCP | HTTP | Cleartext web traffic. The main web attack surface, and a common C2 channel. |
| 88 | TCP / UDP | Kerberos | Marks a **domain controller**. Kerberoasting, AS-REP roasting, user enumeration, ticket attacks. |
| 110 | TCP | POP3 | Cleartext mail retrieval and credentials. |
| 111 | TCP / UDP | RPCbind / portmapper | Lists the RPC services on a host (`rpcinfo`), e.g. NFS. |
| 123 | UDP | NTP | Amplification DDoS. Time skew breaks Kerberos and log timelines. |
| 135 | TCP | MS-RPC Endpoint Mapper | Gateway to **DCOM/WMI** remote execution and RPC enumeration. Follow-up traffic uses dynamic ports **49152–65535**. |
| 137 | UDP | NetBIOS Name Service | **NBT-NS poisoning** (Responder) to capture NTLM hashes. |
| 138 | UDP | NetBIOS Datagram Service | Legacy NetBIOS browsing. Leaks host and domain information. |
| 139 | TCP | NetBIOS Session Service (SMB over NetBIOS) | Legacy SMB transport. Null sessions and enumeration. |
| 143 | TCP | IMAP | Cleartext mail access and credentials. |
| 161 / 162 | UDP | SNMP (162 = traps) | Default community strings (`public`/`private`). v1/v2c are cleartext. Leaks device configuration and can allow changing it. IANA also registers TCP. |
| 389 | TCP / UDP | LDAP | **Active Directory enumeration** (BloodHound etc.), anonymous binds, NTLM relay if LDAP signing isn't enforced. UDP is used by the DC Locator. |
| 443 | TCP / UDP | HTTPS (UDP = HTTP/3 / QUIC) | Most C2 and exfiltration hides here. Inspecting it needs TLS interception. QUIC over UDP can bypass some proxies. |
| 445 | TCP | SMB (direct over TCP) | **Lateral movement** (PsExec, admin shares), NTLM relay, ransomware spread, EternalBlue/WannaCry. Never expose it to the internet. |
| 464 | TCP / UDP | Kerberos password change (kpasswd) | Another domain controller indicator. Used for password changes and resets. |
| 465 | TCP | SMTPS (submission over implicit TLS) | Authenticated mail submission. A credential-stuffing target. |
| 500 | UDP | IKE / ISAKMP (IPsec VPN) | VPN fingerprinting (`ike-scan`). Aggressive-mode PSK hashes can be cracked offline. |
| 514 | UDP | Syslog | Unauthenticated and cleartext, so it can be spoofed or sniffed. Note: **TCP** 514 is officially `shell` (rsh) in IANA. |
| 587 | TCP | SMTP Submission (STARTTLS) | Authenticated mail submission. Watch for STARTTLS downgrade and credential attacks. |
| 636 | TCP | LDAPS (LDAP over TLS) | Encrypted LDAP. Still an AD enumeration channel. |
| 993 | TCP | IMAPS | Encrypted IMAP. A mailbox brute-force target. |
| 995 | TCP | POP3S | Encrypted POP3. |
| 1080 | TCP | SOCKS proxy | Used by **pivoting** tools (proxychains, C2 SOCKS proxies). Open proxies get abused. |
| 1433 | TCP | Microsoft SQL Server | Brute force on `sa`. `xp_cmdshell` gives OS command execution. |
| 1521 | TCP | Oracle TNS Listener | Oracle's default listener port. SID enumeration and default accounts. IANA actually assigns 1521 to *nCube License Manager*; Oracle's officially registered ports are 2483/2484. |
| 1812 / 1813 | UDP | RADIUS (1812 = auth, 1813 = accounting) | Network/VPN/Wi-Fi authentication. A weak shared secret exposes credentials. IANA also registers TCP. |
| 2049 | TCP / UDP | NFS | Misconfigured exports (e.g. `no_root_squash`) can lead to file access and privilege escalation. |
| 2375 / 2376 | TCP | Docker Engine API (2375 = plaintext, 2376 = TLS) | An exposed **2375 means unauthenticated root** on the host. Frequently abused for cryptomining. |
| 3268 / 3269 | TCP | AD Global Catalog (3269 = over TLS) | Forest-wide LDAP queries. Indicates a GC domain controller. |
| 3306 | TCP | MySQL / MariaDB | Brute force, exposed databases, data theft. |
| 3389 | TCP / UDP | RDP (Remote Desktop) | Top **ransomware initial-access** vector. Brute force, BlueKeep. UDP carries the RDP transport. |
| 4444 | TCP | Metasploit default listener (LPORT) | Not an official assignment (IANA: `krb524`, `nv-video`). Traffic on 4444 can mean a **Meterpreter reverse shell**. |
| 4500 | UDP | IPsec NAT Traversal | IPsec VPN traffic through NAT. |
| 5353 | UDP | mDNS (Multicast DNS) | **mDNS poisoning** (Responder) and leakage of host/service names. |
| 5355 | UDP | LLMNR | **LLMNR poisoning** (Responder) to capture NTLM hashes. Disable it via GPO. IANA also registers TCP. |
| 5432 | TCP | PostgreSQL | Brute force. `COPY … FROM PROGRAM` allows command execution for superusers. |
| 5900 | TCP | VNC (RFB protocol) | Weak or no authentication. Additional displays use 5900 + N. |
| 5985 / 5986 | TCP | WinRM / PowerShell Remoting (5985 = HTTP, 5986 = HTTPS) | Remote PowerShell. **Lateral movement** with valid credentials (e.g. Evil-WinRM). |
| 6379 | TCP | Redis | Often deployed **without authentication**, which can lead to data exposure and RCE (e.g. writing SSH keys or cron jobs). |
| 8080 | TCP | HTTP alternate | Proxies, Tomcat Manager, Jenkins and other admin interfaces. |
| 8443 | TCP | HTTPS alternate | Admin panels and appliances (e.g. the [Tomcat default SSL connector](https://docs.microfocus.com/UCMDB/2018.08/cmsui-help/Content/Browser/Config_Tomcat_Default_Port.htm)). IANA assigns it to `pcsync-https`. |
| 9200 | TCP | Elasticsearch REST API | Exposed clusters leak data. Node-to-node traffic uses 9300. IANA assigns 9200 to `wap-wsp`. |
| 27017 | TCP | MongoDB | Internet-exposed instances without authentication are mass-scanned, wiped and ransomed. |

---

- **Cleartext vs. encrypted pairs:** FTP 21 → SFTP 22 · Telnet 23 → SSH 22 · HTTP 80 → HTTPS 443 · LDAP 389 → LDAPS 636 · IMAP 143 → IMAPS 993 · POP3 110 → POP3S 995 · Docker 2375 → 2376 · WinRM 5985 → 5986.

### Checking ports with PowerShell

```powershell
Test-NetConnection <host> -Port 445                     # Is a remote TCP port reachable?
Get-NetTCPConnection -State Listen | Sort-Object LocalPort   # Local listening TCP ports
Get-NetUDPEndpoint | Sort-Object LocalPort                    # Local UDP endpoints
```

---

Cheatsheet created with the help of AI
