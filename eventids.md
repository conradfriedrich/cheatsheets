# Windows Event ID Cheat Sheet

**Contents:** [Security](#1-security) · [Sysmon](#2-sysmon) · [System](#3-system) · [Application](#4-application) · [PowerShell](#5-powershell) · [Microsoft Defender Antivirus](#6-microsoft-defender-antivirus) · [Remote Desktop](#7-remote-desktop-rdp) · [Task Scheduler](#8-task-scheduler) · [WMI](#9-wmi-activity) · [AppLocker](#10-applocker) · [Other useful channels](#11-other-useful-channels)

> PowerShell queries for these logs are in the PowerShell cheat sheet (section 15, Event Logs).

---

## 1. Security
`Windows Logs > Security`. Verified at UWS.

### Logon & Session

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [4624](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4624) | An account was successfully logged on | Every successful logon. Check **Logon Type** (table below), the *New Logon* account (the *Subject* is the requesting process), **Source Network Address**, **Authentication Package** (Kerberos/NTLM) and **Elevated Token**. The matching logoff is 4634 (or 4647 for user-initiated interactive logoffs), linked by Logon ID. |
| [4625](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4625) | An account failed to log on | Every failed logon. Brute force and password spraying show up here. Check the **Status / Sub Status** codes (table below). |
| [4648](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4648) | A logon was attempted using explicit credentials | A process used another account's credentials (`runas`, tasks running as another user). Check **Account Whose Credentials Were Used**, **Target Server** and **Process Name**. |
| [4672](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4672) | Special privileges assigned to new logon | A logon received admin-equivalent privileges (SeDebugPrivilege, SeBackupPrivilege, SeTakeOwnershipPrivilege, ...). Use it to spot privileged logons. |
| [4778](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4778) | A session was reconnected to a Window Station | A user reconnected to an existing RDP session (or used Fast User Switching). This is not a new logon. Check **Client Name**, **Client Address** and **Session Name** (`RDP-Tcp#N`). The companion event **4779** is logged when a session is disconnected. |

### Process, Service & Task Execution

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [4688](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4688) | A new process has been created | Every process start. Check **New Process Name**, **Creator Process Name** (the parent), **Token Elevation Type** (type 2 = elevated) and **Process Command Line**. The command line is logged only with the GPO *Administrative Templates\System\Audit Process Creation\Include command line in process creation events*. Command lines may contain passwords. |
| [4697](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4697) | A service was installed in the system | A new service, a common persistence method. Look for unusual paths in **Service File Name**, auto start (**Start Type** 2), driver types (0x1/0x2) and privileged **Service Account** values. The System log equivalent is 7045. |
| [4698](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4698) | A scheduled task was created | A new scheduled task, another persistence method. Check the XML in **Task Content** for commands, triggers, run-as account and run level. |

### Audit Tampering

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [1102](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=1102) | The audit log was cleared | The Security log was cleared, often to cover tracks. It is logged regardless of audit policy. **Account Name** shows who cleared it. Other logs being cleared shows up as System event 104. |
| [4719](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4719) | System audit policy was changed | Audit policy was changed via Local Security Policy, GPO or `auditpol`. "Success removed" / "Failure removed" in **Changes** means less visibility. |

### Account Management

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [4720](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4720) | A user account was created | A local or domain account was created (possibly a backdoor account). Check **New Account**, the creator and UAC flags such as "Password Not Required". |
| [4724](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4724) | An attempt was made to reset an account's password | A password **reset** on another account. A password *change* is 4723. Often accompanied by 4738. |
| [4726](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4726) | A user account was deleted | A local or domain account was deleted. |
| [4728](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4728) | A member was added to a security-enabled global group | A member was added to a domain global group (e.g. Domain Admins). On Server 2016+, **Expiration time** shows time-limited membership. |
| [4732](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4732) | A member was added to a security-enabled local group | A member was added to a local SAM group (e.g. Administrators, logged on the member computer) or a domain local group (logged on the DC). The member name is often `-`, so use the **SID**. |
| [4740](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4740) | A user account was locked out | An account was locked after too many bad passwords. **Caller Computer Name** points to the source of the attempts. |

### Kerberos & NTLM (Domain Controllers)

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [4768](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4768) | A Kerberos authentication ticket (TGT) was requested | Every TGT request, successful or failed. **Result Code** 0x0 means success. Check **Client Address**. PKINIT pre-authentication means a smart card logon. |
| [4769](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4769) | A Kerberos service ticket was requested | Every service ticket request. Check **Account Name**, **Service Name**, **Client Address** and **Failure Code**. |
| [4771](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4771) | Kerberos pre-authentication failed | Failed Kerberos logon. **0x18** usually means a bad password, so many of these indicate guessing or spraying. |
| [4776](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4776) | The domain controller attempted to validate the credentials for an account | **NTLM** validation. Logged on DCs for domain accounts and on member machines for local accounts. Uses the same error codes as 4625. |

> **† Not on the UWS page:** a 4769 **Ticket Encryption Type** of `0x17` (RC4) for service accounts is a common Kerberoasting indicator. `0x12` is AES256. UWS does not map these values.

#### Logon Types (4624 / 4625)

| Type | Name | Meaning |
|---|---|---|
| 2 | Interactive | At the keyboard and screen |
| 3 | Network | Access to a network resource, e.g. a shared folder |
| 4 | Batch | Scheduled task |
| 5 | Service | Service start |
| 7 | Unlock | Workstation unlocked |
| 8 | NetworkCleartext | Cleartext credentials, e.g. IIS basic authentication |
| 9 | NewCredentials | Alternate credentials for outbound connections (RunAs). Track with 4648 |
| 10 | RemoteInteractive | RDP / Terminal Services / Remote Assistance |
| 11 | CachedInteractive | Cached domain credentials (off-network laptop) |

#### 4625 / 4776 Status Codes

| Code | Meaning |
|---|---|
| `0xC0000064` | User name does not exist |
| `0xC000006A` | User name correct, password wrong |
| `0xC0000234` | Account locked out |
| `0xC0000072` | Account disabled |
| `0xC000006F` | Logon outside allowed days/hours |
| `0xC0000070` | Workstation restriction / Authentication Policy Silo violation |
| `0xC0000193` | Account expired |
| `0xC0000071` | Password expired |
| `0xC0000224` | Password must be changed at next logon |
| `0xC000015B` | Logon type not granted on this machine (4625) |

#### Kerberos Failure Codes (4768 / 4769 / 4771)

| Code | Meaning |
|---|---|
| `0x6` | Client not found: bad user name or not yet replicated |
| `0x12` | Credentials revoked: account disabled, expired, locked out or outside logon hours |
| `0x17` | Password has expired |
| `0x18` | Pre-authentication invalid: usually a **bad password** |
| `0x25` | Clock skew too great |

---

## 2. Sysmon
`Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`. Verified at UWS, where Sysmon pages are `eventid=900xx` (Sysmon 1 = 90001).

### Processes

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [1](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90001) | Process creation | Each new process with its full **command line**, **hashes** and **parent process**. The most-used Sysmon event. |
| [8](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90008) | CreateRemoteThread | A process created a thread in another process, a classic **code injection** technique. Check **SourceImage**, **TargetImage**, **StartAddress**, **StartModule**/**StartFunction**. |
| [10](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90010) | ProcessAccess | A process opened another process, e.g. to read **LSASS memory**. Check **SourceImage**, **TargetImage**, **GrantedAccess** and **CallTrace**. |
| [25](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90025) | Process Tampering | Process **hollowing** or **herpaderping** detected. Check **Type** (e.g. "Image is replaced"). |

### Drivers & Modules

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [6](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90006) | Driver loaded | A kernel driver was loaded. Check **ImageLoaded**, **Hashes** and **Signed**/**Signature**/**SignatureStatus**. |
| [7](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90007) | Image loaded | A process loaded a DLL (useful for DLL hijacking and side-loading). **Disabled by default**: enable it with `-l` or in your configuration. |

### Network & DNS

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [3](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90003) | Network connection detected | A TCP/UDP connection with the process that made it. Check **Image**, **DestinationIp**/**Hostname**/**Port** and **Initiated**. **Disabled by default**: enable it in your configuration. |
| [22](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90022) | DNSEvent | A DNS query, its results and the process that made it. Useful for finding C2 domains. Check **QueryName**, **QueryResults** and **Image**. |

### Files

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [2](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90002) | A process changed a file creation time | Possible **timestomping**. Compare **CreationUtcTime** with **PreviousCreationUtcTime**. Legitimate software does this too. |
| [9](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90009) | RawAccessRead | A process read a drive directly, bypassing file locks. Can reveal **ntds.dit theft** on DCs. |
| [11](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90011) | FileCreate | A file was created or overwritten. Watch autostart, temp and download folders. |
| [15](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90015) | FileCreateStreamHash | A named stream (ADS) was created, e.g. the `Zone.Identifier` mark of the web on downloads, or data hidden in an ADS. |
| [23](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90023) | FileDelete (archived) | A file was deleted **and a copy kept** in the archive folder (default `C:\Sysmon`). |
| [26](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90026) | File Delete Logged | A file deletion was logged with hashes, but **no copy kept**. |

### Registry

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [12](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90012) | RegistryEvent (Object create and delete) | A key or value was created or deleted (Run/RunOnce persistence). |
| [13](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90013) | RegistryEvent (Value Set) | A value was modified, the main **registry persistence** event. **Details** shows the data written. |

### Named Pipes, WMI & Sysmon Itself

| ID | Event | Why it matters / Key fields |
|---|---|---|
| [17](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90017) | Pipe created | A named pipe was created. C2 frameworks use pipes. Check **PipeName** and **Image**. |
| [18](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90018) | Pipe connected | A client connected to a named pipe (e.g. lateral movement over SMB). |
| [19](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90019) | WmiEventFilter activity detected | Step 1 of **WMI persistence**. Check **Name**, **Query** and **User**. Events **20** (consumer) and **21** (binding) complete the chain. |
| [16](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=90016) | Sysmon config state changed | Sysmon's configuration was changed. An unexpected change may be an attacker blinding Sysmon. Check **Configuration** and **ConfigurationFileHash**. |

---

## 3. System
`Windows Logs > System`. Checked against Microsoft documentation.

| ID | Source | Event | Why it matters |
|---|---|---|---|
| [7045](https://learn.microsoft.com/en-nz/archive/blogs/nathangau/using-scom-to-detect-service-creation) | Service Control Manager | A service was installed in the system | Logged whenever a service is created, **even without Security auditing**. A key persistence and lateral-movement indicator (PsExec-style tools install services). Check **ImagePath** and **AccountName**. Noisy during software installs. |
| [7040](https://learn.microsoft.com/es-es/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc756386(v=ws.10)) | Service Control Manager | The start type of the %1 service was changed from %2 to %3 | A service's start type changed, e.g. a security service set to *disabled*. |
| [7036](https://learn.microsoft.com/en-us/archive/technet-wiki/1356.windows-server-2008-troubleshoot-event-id-7036-basic-service-operations) | Service Control Manager | The %1 service entered the %2 state | A service started or stopped. Watch for security services (Defender, Sysmon, EventLog) being stopped. |
| [104](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection) | Eventlog | Log cleared | A log **other than Security** was cleared (Security uses 1102). |
| [1074](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection) | USER32 | Shutdown/restart initiated | A shutdown or restart was requested, with the **user, process and reason**. |
| [6008](https://support.microsoft.com/kb/326564) | EventLog | The previous system shutdown … was unexpected | Unclean shutdown: a crash, power loss or forced reset. |
| 6006 | EventLog | The Event log service was stopped | Clean shutdown marker ([Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/2198328/windows-server-2008-system-occured-event-id-6006-p)). Stopping the event log service outside a shutdown is suspicious. |
| 6005 † | EventLog | The Event log service was started | Boot marker ([ManageEngine](https://www.manageengine.com/uk/products/eventlog/kb/event-6008-shutdown-unexpected-help.html)). |
| [12 / 13](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection) | Kernel-General | System startup (12, includes OS version) / shutdown (13) | Exact boot and shutdown times for building timelines. |

---

## 4. Application
`Windows Logs > Application`. Checked against Microsoft's [Windows Event Forwarding guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection).

| ID | Source | Event | Why it matters |
|---|---|---|---|
| 1000 | Application Error | Application crash | Crashing processes can point to failed exploitation or injection. |
| 1002 | Application Hang | Application hang | An application stopped responding. |
| 1511 / 1518 | User Profiles Service | Temporary profile used / profile could not be created | Profile corruption or tampering. |

---

## 5. PowerShell

### Microsoft-Windows-PowerShell/Operational
`Applications and Services Logs > Microsoft > Windows > PowerShell > Operational`. PowerShell 7 writes to the separate **PowerShellCore/Operational** log.

| ID | Event | Why it matters |
|---|---|---|
| [4104](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1) | Script block logging | With Script Block Logging enabled, **all script block content** is recorded, after de-obfuscation. Enable via GPO *Administrative Templates > Windows Components > Windows PowerShell > Turn on PowerShell Script Block Logging* or `HKLM:\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging` → `EnableScriptBlockLogging = 1`. † Even with logging off, PowerShell 5+ automatically logs script blocks it considers suspicious as 4104 **Warning** events ([CrowdStrike](https://www.crowdstrike.com/blog/investigating-powershell-command-and-script-logging/)). |
| 4103 † | Module logging (pipeline execution) | Logs commands and their parameters when Module Logging is enabled ([Black Hills InfoSec](https://www.blackhillsinfosec.com/powershell-logging-blue-team/)). Collected by Microsoft's [WEF suspect subscription](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection). |
| 4105 / 4106 | Script block start / stop | Mark the start and end of script block execution (verbose). Collected in the same WEF subscription. |

### Windows PowerShell (classic log)
`Applications and Services Logs > Windows PowerShell`

| ID | Event | Why it matters |
|---|---|---|
| 400 † | Engine state changed from None to Available | Logged every time the engine starts. **HostApplication** shows the command line, and **EngineVersion** reveals **downgrade attacks** (`powershell -Version 2` bypasses script block logging) ([Lee Holmes](https://www.leeholmes.com/detecting-and-preventing-powershell-downgrade-attacks/)). PowerShell 2.0 has been [removed from Windows 11 24H2 and Server 2025](https://support.microsoft.com/help/5065506). |
| 403 † | Engine state changed from Available to Stopped | Session end. Pair it with 400 ([OSSEM](https://github.com/OTRF/OSSEM/blob/schema-tables/data_dictionaries/windows/powershell/events/event-403.md)). |
| [800](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection) | Pipeline execution details | Legacy pipeline execution details, logged when module logging is enabled. |

---

## 6. Microsoft Defender Antivirus
`Applications and Services Logs > Microsoft > Windows > Windows Defender > Operational`. Verified against [Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus).

| ID | Event | Why it matters |
|---|---|---|
| 1116 | Malware or PUA detected | Active detection. **Start here.** |
| 1117 | Action taken to protect the system | Remediation succeeded (quarantined/removed). |
| 1118 | Remediation action failed (non-critical) | The threat may still be present. |
| 1119 | Remediation action **critically** failed | The endpoint may be unprotected. Investigate immediately. |
| 1006 | Antimalware engine found malware or PUA | Engine-level detection. Review it together with 1116. |
| 1015 | Suspicious behavior detected | Behavior-based detection, not a known file. |
| 1121 | Attack Surface Reduction rule fired in block mode | An ASR rule blocked an action, e.g. Office spawning child processes. |
| 1013 | Malware history deleted | The detection history was purged, possibly to hide evidence. |
| 5001 | Real-time protection disabled | A classic **defense evasion** step. |
| 5010 | Scanning for malware and PUA disabled | Anti-spyware scanning turned off. |
| 5012 | Scanning for viruses disabled | Antivirus scanning turned off. |
| 5004 | Real-time protection configuration changed | A real-time protection feature's settings changed. |
| 5007 | Configuration changed | Any Defender setting changed, e.g. **exclusions added**. Review unexpected changes. |
| 5013 | Tamper protection blocked a change | Something tried to change Defender settings. Often an attack in progress. |
| 2001 | Security intelligence update failed | Signatures are out of date. |
| 3002 | Real-time protection feature failed | Protection gap. |
| 5101 | Antimalware platform expired | Protection is disabled. |

---

## 7. Remote Desktop (RDP)
RDP activity is spread across several logs. On the **target** server the typical order is: 1149 → (Security 4624 type 10) → 21 → 22 → 24/25 → 23 ([Microsoft TechNet Wiki example](https://learn.microsoft.com/en-us/archive/technet-wiki/37854.rdp-direct-connection-with-nla-rds-session-host-event-logs)).

| ID | Log | Event | Why it matters |
|---|---|---|---|
| [1149](https://technet.microsoft.com/cs-cz/library/ee907328(v=ws.10)) | TerminalServices-RemoteConnectionManager/Operational | User authentication succeeded | Network-level authentication succeeded. Shows **user, domain and source IP**. It does not by itself prove an interactive logon. |
| 261 † | TerminalServices-RemoteConnectionManager/Operational | Listener RDP-Tcp received a connection | Any inbound RDP connection, before authentication ([Microsoft Q&A](https://learn.microsoft.com/en-nz/answers/questions/1266046/server-2019-rds-session-host-randomly-disconnects), community answer). |
| 21 | TerminalServices-LocalSessionManager/Operational | Session logon succeeded | A session was created. Shows **user, session ID and source address**. |
| 22 | TerminalServices-LocalSessionManager/Operational | Shell start notification received | The desktop shell started in the session. |
| 23 | TerminalServices-LocalSessionManager/Operational | Session logoff succeeded | The user logged off. |
| [24](https://technet.microsoft.com/en-us/library/ee907330(ws.10).aspx) | TerminalServices-LocalSessionManager/Operational | Session has been disconnected | The user disconnected without logging off. |
| [25](https://technet.microsoft.com/en-us/library/ee891126(ws.10).aspx) | TerminalServices-LocalSessionManager/Operational | Session reconnection succeeded | Reconnection to an existing session. Shows the source address. |
| 40 | TerminalServices-LocalSessionManager/Operational | Session has been disconnected, reason code N | The reason code explains why the session ended. |
| [1024](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection) | TerminalServices-RDPClient/Operational | Attempted connection to remote server | Logged on the **source** machine for **outbound** RDP. Useful for tracing lateral movement. |

Related Security log events: 4624 (Logon Type 10), 4778 (reconnect), 4779 (disconnect).

---

## 8. Task Scheduler
`Applications and Services Logs > Microsoft > Windows > TaskScheduler > Operational`. † This log may need enabling first ([NXLog](https://docs.nxlog.co/integrate/windows-task-scheduler.html)).

| ID | Event | Why it matters |
|---|---|---|
| [106](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc774938(v=ws.10)) | Task registered | A new task was created, with the user who created it. Pair it with Security 4698. |
| 140 † | Task registration updated | An existing task was modified, e.g. a legitimate task hijacked ([NXLog](https://nxlog.co/news-and-blog/posts/windows-task-scheduler-event-ids/)). |
| [141](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc775060(v=ws.10)) | Task registration deleted | A task was deleted, possibly to clean up after use. |
| [200](https://learn.microsoft.com/es-es/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc774961(v=ws.10)) | Action launched | Task Scheduler launched a task's action. Shows **the executable that ran**. |
| [201](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/dd348568(v=ws.10)) | Action completed | The task action finished. |
| 129 † | Created task process | The task's process was created, with its PID ([NXLog](https://nxlog.co/news-and-blog/posts/windows-task-scheduler-event-ids/)). |

---

## 9. WMI-Activity
`Applications and Services Logs > Microsoft > Windows > WMI-Activity > Operational`

| ID | Event | Why it matters |
|---|---|---|
| 5861 † | Permanent event consumer binding registered | A new **EventFilterToConsumerBinding** was created: **WMI persistence**. Native-logging counterpart of Sysmon 19–21 ([MITRE ATT&CK DS0005](https://attack.mitre.org/datasources/DS0005)). |
| [5858](https://support.microsoft.com/en-us/kb/3124914) | WMI client error | A WMI operation failed, with a ResultCode. Can reveal failed remote WMI execution or reconnaissance. Usually noisy. |

---

## 10. AppLocker
`Applications and Services Logs > Microsoft > Windows > AppLocker > *`. Verified against [Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/using-event-viewer-with-applocker).

| ID | Sub-log | Event | Why it matters |
|---|---|---|---|
| 8003 | EXE and DLL | Allowed, but would have been blocked if enforced | Audit mode: shows what enforcement *would* block. Useful for tuning, and for spotting rogue binaries. |
| 8004 | EXE and DLL | Prevented from running | Blocked execution of an .exe/.dll (enforce mode). |
| 8006 | MSI and Script | Allowed, but would have been blocked if enforced | Audit result for scripts and installers. |
| 8007 | MSI and Script | Prevented from running | Blocked script or .msi (enforce mode). |
| 8002 / 8005 | EXE and DLL / MSI and Script | Allowed to run | Explicitly allowed by a rule. High volume. |
| 8000 | — | AppID policy conversion failed | The policy was not applied, so the computer is unprotected. |

---

## 11. Other Useful Channels
All from Microsoft's [Windows Event Forwarding intrusion-detection guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/use-windows-event-forwarding-to-assist-in-intrusion-detection).

| ID | Log | Event | Why it matters |
|---|---|---|---|
| 30622 / 30624 | SMBClient/Operational | UNC / mapped drive connection succeeded | Outbound share access from this machine, e.g. lateral movement or data staging. |
| 3008 | DNS-Client/Operational | DNS query completed | Native DNS logging when Sysmon 22 is not available. |
| 2004 | DriverFrameworks-UserMode/Operational | User-mode driver loaded | USB device plugged in (potential BadUSB). |
| 300 | LSA/Operational | Groups assigned to new logon | Group memberships attached to a logon token. |

---

Cheatsheet created with the help of AI.
