# PowerShell Cheat Sheet

---

**Contents:** [Help & Discovery](#1-help--discovery) · [System Information](#2-system-information) · [Terminal History](#3-terminal-history-psreadline) · [Navigation, Files & Directories](#4-navigation-files--directories) · [Redirection & Pipeline](#5-redirection--pipeline-operators) · [Finding & Filtering](#6-finding--filtering) · [Processes](#7-processes) · [Users & Groups](#8-users--groups) · [Networking](#9-networking) · [Remoting](#10-powershell-remoting) · [Environment Variables](#11-environment-variables) · [Services](#12-services) · [Scheduled Tasks](#13-scheduled-tasks-schtasks-equivalents) · [Web](#14-interacting-with-the-web) · [Event Logs](#15-event-logs-wevtutil-equivalents) · [Registry](#16-windows-registry) · [Security & Execution Policy](#17-security-permissions--execution-policy) · [Jobs](#18-jobs-background-tasks) · [Scripting](#19-powershell-scripting)

## 1. Help & Discovery

| Command | Description |
|---|---|
| `Get-Help <cmdlet>` / `help <cmdlet>` / `man <cmdlet>` | Show help for a cmdlet or concept (`help` pages the output). |
| `Get-Help <cmdlet> -Examples` | Show usage examples only. |
| `Get-Help <cmdlet> -Full` | Show full help, including every parameter. |
| `Get-Help <cmdlet> -Online` | Open the online documentation in a browser. |
| `Get-Help about_*` | List conceptual help topics (`about_Operators`, `about_Redirection`, ...). |
| `Update-Help` | Download the latest help files. In 5.1 this needs an admin session. In 7+ you can use `-Scope CurrentUser`. |
| `Get-Command` | List all cmdlets, functions, aliases and applications. |
| `Get-Command *service*` | Find commands by name pattern. |
| `Get-Command -Verb Get -Noun Net*` | Find commands by verb and noun. |
| `Get-Command <cmdlet> -Syntax` | Show only a cmdlet's parameter syntax. |
| `Get-Alias` | List all aliases. |
| `Get-Alias -Definition Get-ChildItem` | Find the aliases for a cmdlet. |
| `Get-Member` / `gm` | Show an object's properties and methods, e.g. `Get-Process \| Get-Member`. |
| `Get-Verb` | List the approved verbs for naming cmdlets and functions. |
| `Get-Module` | List the modules loaded in the session. |
| `Get-Module -ListAvailable` | List all installed modules. |
| `Import-Module <name>` | Load a module into the session. |
| `Find-Module <name>` | Search the PowerShell Gallery. |
| `Install-Module <name> -Scope CurrentUser` | Install a module from the Gallery without admin rights. |
| `$PSVersionTable` | Show the PowerShell version and edition. |
| `CTRL+C` | Stop the running command. |

---

## 2. System Information

| Command | Description |
|---|---|
| `Get-ComputerInfo` | Detailed OS and hardware configuration (`systeminfo` equivalent). |
| `Get-CimInstance Win32_OperatingSystem \| Select-Object Caption, Version, BuildNumber, OSArchitecture` | Windows edition and version (`ver` equivalent). |
| `[System.Environment]::OSVersion` | OS version as a .NET object. |
| `$env:COMPUTERNAME` | Name of the current host (`hostname` equivalent). |
| `[System.Net.Dns]::GetHostName()` | Host name via .NET. |
| `Get-HotFix` | List installed updates. |
| `Get-Date` | Current date and time. |
| `Get-Uptime` `[7+]` | Time since the last boot. |
| `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` | Last boot time (5.1-compatible). |
| `Get-PSDrive` | List drives, including registry, environment and certificate drives. |
| `Get-Volume` | List volumes with their size and free space. |
| `Get-Disk` | List physical disks. |
| `Get-CimInstance Win32_LogicalDisk \| Select-Object DeviceID, Size, FreeSpace` | Logical disk usage. |
| `Restart-Computer` / `Stop-Computer` | Restart or shut down the computer. |
| `Rename-Computer -NewName <name> -Restart` | Rename the computer. |

---

## 3. Terminal History (PSReadLine)

`doskey /history` and the CMD console keys (F3, F5, F7, F9, Page Up/Down) are features of the old console host. PowerShell's PSReadLine module replaces them with the commands and keys below (default Windows edit mode).

| Command / Key | Description |
|---|---|
| `Get-History` / `h` / `history` | Show the command history for the current session. |
| `Invoke-History <Id>` / `r <Id>` | Re-run a history entry by its ID. |
| `Clear-History` | Clear the session history. The PSReadLine file below is not cleared. |
| `Get-Content (Get-PSReadLineOption).HistorySavePath` | Show the persistent history kept across sessions. |
| `Up Arrow` / `Down Arrow` | Step back or forward through previous commands. |
| `Ctrl+R` / `Ctrl+S` | Search the history backward or forward interactively. |
| `F8` / `Shift+F8` | Show history entries that start with what you have typed so far. |
| `Tab` / `Shift+Tab` | Complete a command, parameter or path (cycles through matches). |
| `Ctrl+Space` | Show all completion options as a menu. |
| `Escape` | Clear the current line. |
| `Ctrl+L` | Clear the screen. |
| `F1` | Show help for the command at the cursor. |
| `Alt+H` | Show help for the parameter at the cursor. |
| `Set-PSReadLineOption -PredictionSource History` | Turn on inline suggestions from history. Accept a suggestion with `Right Arrow`. |
| `Get-PSReadLineKeyHandler` | List all key bindings in effect. |
| `Start-Transcript -Path <file>` / `Stop-Transcript` | Record the whole session (commands and output) to a file. |

---

## 4. Navigation, Files & Directories

### Navigation

| Command | Alias(es) | Description |
|---|---|---|
| `Get-Location` | `pwd`, `gl` | Show the current directory. In PowerShell, `cd` alone does **not** print it. |
| `Set-Location <path>` | `cd`, `chdir`, `sl` | Change directory. |
| `Set-Location -` `[7+]` | `cd -` | Go back to the previous location. |
| `Push-Location <path>` / `Pop-Location` | `pushd` / `popd` | Save the current location on a stack and return to it later. |
| `Clear-Host` | `cls`, `clear` | Clear the terminal. |

### Listing

| Command | Alias(es) | Description |
|---|---|---|
| `Get-ChildItem` | `gci`, `ls`, `dir` | List the contents of a folder (or a registry key). |
| `Get-ChildItem -Force` | | Include hidden and system items. |
| `Get-ChildItem -Hidden` | | Hidden items only (`dir /A:H` equivalent). |
| `Get-ChildItem -Attributes ReadOnly` | | Read-only items only (`dir /A:R` equivalent). |
| `Get-ChildItem -Attributes Hidden+System` | | Combine attributes (`+` = AND, `,` = OR, `!` = NOT). |
| `Get-ChildItem -File` / `-Directory` | | Files only or folders only. |
| `Get-ChildItem -Recurse -Directory \| Select-Object FullName` | | Directory structure (`tree` equivalent). |
| `Get-ChildItem -Recurse \| Select-Object FullName` | | Directory structure including files (`tree /F` equivalent). |
| `Get-Item <path>` | `gi` | Get one object (a file, folder, registry key, ...). |
| `Test-Path <path>` | | Return `True`/`False` depending on whether the path exists. |
| `Resolve-Path <path>` | `rvpa` | Expand a relative or wildcard path to a full path. |
| `Join-Path C:\Temp file.txt` | | Build a path safely. |
| `Split-Path <path> -Leaf` / `-Parent` | | Get the file name or the parent folder from a path. |

### Creating, Copying, Moving, Deleting

| Command | Alias(es) | Description |
|---|---|---|
| `New-Item -Name "Name" -ItemType Directory` | `ni`, `mkdir`, `md` | Create a folder. |
| `New-Item -Name "file.txt" -ItemType File` | `ni` | Create an empty file. |
| `New-Item -ItemType SymbolicLink -Path <link> -Target <target>` | | Create a symbolic link (needs admin or Developer Mode). |
| `$f = [System.IO.File]::Create("C:\Temp\file.bin"); $f.SetLength(1MB); $f.Close()` | | Create a file of a set size (`fsutil file createNew` equivalent). Use a full path, because .NET does not follow PowerShell's current location. |
| `Copy-Item <src> <dest>` | `copy`, `cpi`, `cp` | Copy a file. |
| `Copy-Item <src> <dest> -Recurse` | | Copy a folder with all its contents (`xcopy /E` equivalent). |
| `(Get-FileHash <src>).Hash -eq (Get-FileHash <dest>).Hash` | | Check that a copy is identical (`copy /V` equivalent). |
| `Move-Item <src> <dest>` | `move`, `mv`, `mi` | Move a file or folder. |
| `Rename-Item .\Object-1.md -NewName Object-2.md` | `ren`, `rni` | Rename an item. |
| `Remove-Item <path>` | `rm`, `del`, `erase`, `rmdir`, `rd`, `ri` | Delete a file or an empty folder. |
| `Remove-Item <path> -Recurse -Force` | | Delete a folder and everything in it (`rmdir /S` equivalent). |
| `Remove-Item <file> -Force` | | Delete a read-only or hidden file (`del /A:R` and `del /A:H` equivalent). |
| `Get-ChildItem -Hidden -File \| Remove-Item -Force` | | Delete all hidden files in the current folder. |
| `Set-Item` | `si` | Change the value of an item (used mostly with the env: and alias: drives). |
| `Invoke-Item <file>` | `ii` | Open a file with its default application (`ii .` opens Explorer). |
| `Compress-Archive -Path .\folder -DestinationPath out.zip` | | Create a ZIP archive. |
| `Expand-Archive -Path archive.zip -DestinationPath .\out` | | Extract a ZIP archive. |

> **Tip:** Add `-WhatIf` to `Remove-Item`, `Move-Item`, `Copy-Item` and similar cmdlets to see what would happen without changing anything. Add `-Confirm` to be asked before each item.

### Reading & Writing File Content

| Command | Alias(es) | Description |
|---|---|---|
| `Get-Content <file>` | `gc`, `cat`, `type` | Show a file's content. |
| `Get-Content <file> -TotalCount 10` / `-Tail 10` | | First or last 10 lines (`head`/`tail` equivalent). |
| `Get-Content <file> -Wait -Tail 10` | | Follow a log file as it grows (`tail -f` equivalent). |
| `Get-Content <file> -Raw` | | Read the whole file as a single string. |
| `Get-Content <file> \| Out-Host -Paging` | | Show the output one screen at a time (`more` equivalent). |
| `Set-Content <file> "text"` | | Replace a file's content (creates the file if it does not exist). |
| `Add-Content <file> "text"` | `ac` | Append to a file. |
| `Clear-Content <file>` | `clc` | Empty a file without deleting it. |
| `"text" \| Out-File <file> -Encoding utf8` | | Write output to a file with a chosen encoding. |
| `Compare-Object (Get-Content a.txt) (Get-Content b.txt)` | `compare`, `diff` | Show the differences between two files (`fc` equivalent). |
| `(Get-FileHash a.bin).Hash -eq (Get-FileHash b.bin).Hash` | | Check whether two files are byte-identical (`comp` equivalent). |
| `Get-FileHash <file> -Algorithm SHA256` | | Calculate a file hash. |

> **Caution:** `sc` is an alias for `Set-Content` in Windows PowerShell 5.1, and `fc` is an alias for `Format-Custom`. Typing CMD's `sc query` or `fc a b` in PowerShell does not run the Windows tools.

---

## 5. Redirection & Pipeline Operators

| Operator | Description |
|---|---|
| `cmd > file` | Write output to a file (overwrite). Default encoding is UTF-16 LE in 5.1 and UTF-8 without BOM in 7+. |
| `cmd >> file` | Append output to a file. |
| `cmd 2> file` | Write errors only to a file. |
| `cmd 2>&1` | Merge errors into normal output. |
| `cmd *> file` | Write all streams (output, error, warning, verbose, ...) to a file. |
| `cmd > $null` / `cmd \| Out-Null` | Discard output. |
| `cmd1 \| cmd2` | Pass the *objects* from cmd1 to cmd2. |
| `cmd1 ; cmd2` | Run both commands one after the other (replaces CMD's `&`). |
| `cmd1 && cmd2` `[7+]` | Run cmd2 only if cmd1 succeeded. |
| `cmd1 \|\| cmd2` `[7+]` | Run cmd2 only if cmd1 failed. |
| `cmd &` `[7+]` | Run the command as a background job. |
| `& "C:\path with spaces\app.exe"` | Call operator: run a command whose path is in a string. |
| `Get-Content file \| cmd` | Feed a file into a command. CMD's `<` is **not supported**: it is reserved in PowerShell. |
| `cmd \| Tee-Object -FilePath out.txt` | Show output on screen and save it to a file at the same time. |

> In 5.1, use `if ($?) { cmd2 }` instead of `&&`.

---

## 6. Finding & Filtering

### Finding files and commands

| Command | Description |
|---|---|
| `Get-Command <name>` / `(Get-Command <name>).Source` | Find where a command or program is located (`where` equivalent). In PowerShell, `where` is an alias for `Where-Object`. |
| `Get-ChildItem -Path C:\ -Recurse -Filter "file.txt" -ErrorAction SilentlyContinue` | Search for a file recursively (`where /R` equivalent). |
| `Get-ChildItem -Path C:\Users\MTanaka\ -File -Recurse` | List all files under a folder. |
| `Get-ChildItem -Path C:\Users\MTanaka\ -File -Recurse -ErrorAction SilentlyContinue \| Where-Object { $_.Name -like "*.txt" }` | Find all `.txt` files. |
| `Get-ChildItem -Path C:\Users\MTanaka\ -File -Recurse -Include *.txt,*.py,*.ps1,*.md,*.csv -ErrorAction SilentlyContinue` | Find files with any of several extensions. |

### Searching inside files (`find` / `findstr` equivalents)

| Command | Description |
|---|---|
| `Select-String -Path <file> -Pattern "text"` / `sls` | Search for a pattern (regex) in a file. Case-insensitive by default. |
| `Select-String -Path <file> -Pattern "a.b" -SimpleMatch` | Search for literal text instead of a regex. |
| `Select-String -Path <file> -Pattern "text" -CaseSensitive` | Case-sensitive search. |
| `Select-String -Path <file> -Pattern "text" -NotMatch` | Lines that do **not** contain the pattern. |
| `Select-String -Path <file> -Pattern "text" -Context 2,2` | Show 2 lines before and after each match. |
| `Get-ChildItem -Path C:\Users\MTanaka\ -Filter "*.txt" -Recurse -File \| Select-String "Password","credential","key"` | Search for several keywords in many files. |

### Working with objects

| Command | Alias | Description |
|---|---|---|
| `Get-Item <item> \| Get-Member` | `gm` | Show an object's properties and methods. |
| `Get-Item <item> \| Select-Object -Property *` | `select` | Show all property values. |
| `Get-LocalUser \| Select-Object -Property Name, PasswordLastSet` | | Show only selected properties. |
| `Get-Process \| Select-Object -First 5` | | Take the first N objects (`-Last N` for the last). |
| `Get-LocalUser \| Sort-Object -Property Name \| Group-Object -Property Enabled` | `sort`, `group` | Sort, then group by a property. |
| `Get-Service \| Where-Object Status -eq 'Running'` | `where`, `?` | Filter objects. |
| `Get-ChildItem \| ForEach-Object { $_.Name.ToUpper() }` | `foreach`, `%` | Run code for each object. `$_` (or `$PSItem`) is the current object. |
| `Get-ChildItem -File \| Measure-Object -Property Length -Sum` | `measure` | Count, sum, average, min, max. |
| `Get-Content <file> \| Sort-Object -Unique` | | Sort lines and remove duplicates (`sort` equivalent). |
| `Format-Table Name, Status -AutoSize` | `ft` | Show output as a table. |
| `Format-List *` | `fl` | Show every property as a list. |
| `Out-GridView` | `ogv` | Interactive, filterable table in a window (Windows only). |
| `Export-Csv out.csv -NoTypeInformation` / `Import-Csv in.csv` | | Save objects to CSV or load them from CSV. |
| `ConvertTo-Json` / `ConvertFrom-Json` | | Convert objects to or from JSON. |
| `Export-Clixml` / `Import-Clixml` | | Save objects with full fidelity and load them back. |

### Comparison operators

| Operator | Meaning | Example |
|---|---|---|
| `-eq` / `-ne` | equal / not equal | `$x -eq 5` |
| `-gt` / `-ge` / `-lt` / `-le` | greater / less (or equal) | `$_.Length -gt 1MB` |
| `-like` / `-notlike` | wildcard match | `$_.Name -like "*.log"` |
| `-match` / `-notmatch` | regex match | `$_ -match '^\d{3}$'` |
| `-contains` / `-in` | collection membership | `'a','b' -contains 'a'` |
| `-and` / `-or` / `-not` (`!`) | logical operators | `($a -gt 1) -and ($b -lt 5)` |

All string comparisons are case-insensitive. Add a `c` for case-sensitive versions: `-ceq`, `-clike`, `-cmatch`.

---

## 7. Processes

| Command | Alias(es) | Description |
|---|---|---|
| `Get-Process` | `ps`, `gps` | List running processes (`tasklist` equivalent). |
| `Get-Process -Name notepad` | | Find processes by name. |
| `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` | | Top 10 processes by CPU time. |
| `Get-CimInstance Win32_Process \| Select-Object Name, ProcessId, CommandLine` | | Processes with their full command lines. |
| `Start-Process notepad` | `start`, `saps` | Start a program. |
| `Start-Process pwsh -Verb RunAs` | | Start a program as administrator. |
| `Stop-Process -Name notepad -Force` / `Stop-Process -Id 1234` | `kill`, `spps` | End a process (`taskkill` equivalent). |
| `Wait-Process -Name setup` | | Wait until a process exits. |

---

## 8. Users & Groups

### Current user (`whoami` equivalents)

| Command | Description |
|---|---|
| `$env:USERNAME` / `$env:USERDOMAIN` | Current user name and domain. |
| `[System.Security.Principal.WindowsIdentity]::GetCurrent().Name` | Current user as `DOMAIN\user`. |
| `[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value` | Current user's SID. |
| `[System.Security.Principal.WindowsIdentity]::GetCurrent().Groups \| ForEach-Object { $_.Translate([System.Security.Principal.NTAccount]) }` | Groups the current user belongs to (`whoami /groups` equivalent). |
| `([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)` | Check whether the session is elevated (admin). |

### Local accounts

| Command | Description |
|---|---|
| `Get-LocalUser` | List local users (`net user` equivalent). |
| `Get-LocalGroup` | List local groups (`net localgroup` equivalent). |
| `Get-LocalGroupMember -Name "Administrators"` | Show a group's members. |
| `New-LocalUser -Name "username" -NoPassword` | Create a local user without a password. |
| `$Password = Read-Host -AsSecureString` | Ask for a password securely (needed by the next commands). |
| `New-LocalUser -Name "username" -Password $Password -FullName "Full Name"` | Create a local user with a password. |
| `Set-LocalUser -Name "username" -Password $Password -Description "users description"` | Change a local user's settings. |
| `Enable-LocalUser` / `Disable-LocalUser -Name "username"` | Enable or disable an account. |
| `Remove-LocalUser -Name "username"` | Delete a local user. |
| `New-LocalGroup -Name "Group Name"` | Create a local group. |
| `Add-LocalGroupMember -Group "Group Name" -Member "User-To-Add"` | Add a user to a local group. |
| `Remove-LocalGroupMember -Group "Group Name" -Member "User"` | Remove a user from a local group. |

### Active Directory (needs the RSAT ActiveDirectory module)

| Command | Description |
|---|---|
| `Get-WindowsCapability -Name RSAT* -Online \| Add-WindowsCapability -Online` | Install the Remote Server Administration Tools (admin). |
| `Get-Module -Name ActiveDirectory -ListAvailable` | Check whether the AD module is installed. |
| `Get-ADUser -Filter *` | List all domain users. |
| `Get-ADUser -Identity <name> -Properties *` | Show one domain user with all its properties. |
| `Get-ADUser -Filter "EmailAddress -like '*greenhorn.corp'"` | Filter domain users by a property. |
| `New-ADUser -Name "UserName" -Surname "Last Name" -GivenName "First Name" -Office "Security" -OtherAttributes @{'title'="Sensei";'mail'="UserName@greenhorn.corp"} -AccountPassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true` | Create a domain user with its properties. |
| `Set-ADUser -Identity <UserName> -Description "Information we want in the description field"` | Change a domain user's properties. |
| `Set-ADAccountPassword -Identity <UserName> -Reset -NewPassword (Read-Host -AsSecureString)` | Reset a user's password. |
| `Unlock-ADAccount -Identity <UserName>` | Unlock a locked-out account. |
| `Get-ADGroup -Filter *` | List domain groups (`net group` equivalent). |
| `Get-ADGroupMember -Identity "Group Name"` | Show a domain group's members. |
| `Add-ADGroupMember -Identity "Group Name" -Members <UserName>` | Add a user to a domain group. |
| `Get-ADComputer -Filter *` | List domain computers. |

---

## 9. Networking

### Configuration

| Command | Description |
|---|---|
| `Get-NetIPConfiguration` / `gip` | Basic IP configuration (`ipconfig` equivalent). |
| `Get-NetIPConfiguration -Detailed` | Detailed configuration (`ipconfig /all` equivalent). |
| `Get-NetAdapter` | List network adapters with their status, MAC address and link speed. |
| `Get-NetIPAddress` | IP addresses of each adapter. |
| `Get-NetIPInterface -InterfaceIndex <#>` | Interface properties (DHCP, MTU, metric). `-ifIndex` also works. |
| `Get-NetRoute` | Routing table (`route print` equivalent). |
| `Get-NetNeighbor` | ARP/neighbor cache (`arp -a` equivalent). |
| `New-NetIPAddress -InterfaceIndex <#> -IPAddress 192.168.1.50 -PrefixLength 24 -DefaultGateway 192.168.1.1` | Set a static IP address. |
| `Set-NetIPAddress` | Change an existing IP address configuration. |
| `Set-NetIPInterface -InterfaceIndex <#> -Dhcp Enabled` | Change interface settings such as DHCP, MTU and metric. |
| `Set-DnsClientServerAddress -InterfaceIndex <#> -ServerAddresses 1.1.1.1,8.8.8.8` | Set DNS servers. |
| `Get-DnsClientServerAddress` | Show the configured DNS servers. |
| `Set-NetAdapter` | Change Layer-2 adapter properties (VLAN ID, MAC address, ...). |
| `Disable-NetAdapter` / `Enable-NetAdapter -Name "Ethernet"` | Turn an adapter off or on. |
| `Restart-NetAdapter -Name "Ethernet"` | Restart an adapter so that changes take effect. |

### Diagnostics

| Command | Description |
|---|---|
| `Test-Connection <host> -Count 4` | Ping a host (`ping` equivalent). |
| `Test-NetConnection <host>` / `tnc` | Ping plus connection diagnostics. |
| `Test-NetConnection <host> -Port 443` | Check whether a TCP port is reachable. |
| `Test-NetConnection <host> -TraceRoute` | Trace the route to a host (`tracert` equivalent). |
| `Resolve-DnsName <name>` | DNS lookup (`nslookup` equivalent). |
| `Resolve-DnsName <name> -Type MX -Server 8.8.8.8` | Query a specific record type against a specific server. |
| `Get-DnsClientCache` / `Clear-DnsClientCache` | Show or clear the DNS cache (`ipconfig /displaydns`, `/flushdns`). |
| `Get-NetTCPConnection` | TCP connections (`netstat -an` equivalent). |
| `Get-NetTCPConnection -State Listen` | Listening TCP ports. |
| `Get-NetTCPConnection \| Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess` | Connections with the owning process ID (`netstat -ano` equivalent). |
| `Get-NetUDPEndpoint` | UDP endpoints. |

### Shares & Firewall

| Command | Description |
|---|---|
| `Get-SmbShare` | Shares on the local computer (`net share` equivalent). |
| `New-SmbShare -Name "Data" -Path C:\Data -FullAccess "Administrators"` | Create a share. |
| `Get-SmbMapping` | Mapped network drives (`net use` equivalent). |
| `New-PSDrive -Name Z -PSProvider FileSystem -Root \\server\share -Persist` | Map a network drive. |
| `Get-NetFirewallProfile` | Firewall profile status (Domain, Private, Public). |
| `Get-NetFirewallRule -Enabled True` | List enabled firewall rules. |
| `New-NetFirewallRule -DisplayName "Allow 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow` | Create a firewall rule. |

### OpenSSH (installed via PowerShell)

| Command | Description |
|---|---|
| `Get-WindowsCapability -Online \| Where-Object Name -like 'OpenSSH*'` | Show the OpenSSH packages and whether they are installed. |
| `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0` | Install the SSH client. |
| `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` | Install the SSH server. |
| `Start-Service sshd; Set-Service sshd -StartupType Automatic` | Start the SSH server and make it start at boot. |

---

## 10. PowerShell Remoting

| Command | Description |
|---|---|
| `Enable-PSRemoting -Force` | Turn on WinRM/PowerShell remoting (replaces `winrm quickconfig`). Needs admin. |
| `Test-WSMan -ComputerName "10.129.224.248"` | Check whether WinRM is running on a host. |
| `Enter-PSSession -ComputerName 10.129.224.248 -Credential htb-student -Authentication Negotiate` | Start an interactive remote session (prompts for the password). |
| `Exit-PSSession` | Leave the remote session. |
| `Invoke-Command -ComputerName PC1,PC2 -ScriptBlock { Get-Service -Name 'WinDefend' }` | Run commands on one or more remote hosts. |
| `$s = New-PSSession -ComputerName PC1 -Credential (Get-Credential)` | Create a reusable session. |
| `Copy-Item .\file.txt -Destination C:\Temp\ -ToSession $s` | Copy a file to a remote session (`-FromSession` for the other direction). |
| `Get-Credential` | Ask for a username and password and store them as a credential object. |

---

## 11. Environment Variables

| Command | Description |
|---|---|
| `$env:EXAMPLE_VARIABLE` | Read a variable (CMD: `%EXAMPLE_VARIABLE%`). |
| `Get-ChildItem Env:` / `dir env:` | List all environment variables (`set` equivalent). |
| `Get-ChildItem Env:PATH` | Show one variable as a name/value pair. |
| `$env:PATH -split ';'` | Show PATH one entry per line. |
| `$env:MY_VAR = "Value"` | Create or change a variable for the current session only. |
| `Remove-Item Env:\MY_VAR` | Delete a variable from the current session. |
| `[Environment]::SetEnvironmentVariable('MY_VAR','Value','User')` | Set a variable permanently for the current user (`setx` equivalent). Use `'Machine'` for system-wide (admin). |
| `[Environment]::SetEnvironmentVariable('MY_VAR',$null,'User')` | Delete a permanent variable. |
| `[Environment]::GetEnvironmentVariable('MY_VAR','Machine')` | Read the stored machine-level value. |

> Permanent changes do not show up in sessions that are already open. Restart PowerShell to see them.

---

## 12. Services

| Command | Description |
|---|---|
| `Get-Service` / `gsv` | List all services (`sc query`, `net start` equivalent). |
| `Get-Service -Name <Name>` | Details of one service. |
| `Get-Service \| Format-Table DisplayName, Status` | List services showing selected columns. |
| `Get-Service \| Where-Object DisplayName -like '*Name*' \| Format-Table DisplayName, ServiceName, Status` | Find services by display name. |
| `Get-Service \| Where-Object Status -eq 'Running'` | Running services only. |
| `Start-Service <Name>` / `Stop-Service <Name>` | Start or stop a service. |
| `Restart-Service <Name>` | Restart a service. |
| `Set-Service -Name <Name> -StartupType Disabled` | Change the startup type (`Automatic`, `Manual`, `Disabled`). |
| `Get-CimInstance Win32_Service \| Select-Object Name, State, StartMode, ProcessId, PathName, StartName` | Services with executable path, account and PID (`wmic service`, `tasklist /svc` equivalent). |
| `New-Service -Name "MySvc" -BinaryPathName "C:\path\svc.exe"` | Create a service. |
| `Remove-Service -Name "MySvc"` `[7+]` | Delete a service. |
| `Get-Service -ComputerName ACADEMY-ICL-DC` `[5.1]` | Query services on a remote host. |
| `Invoke-Command -ComputerName ACADEMY-ICL-DC -ScriptBlock { Get-Service \| Where-Object Status -eq 'Running' }` | Query services on a remote host (works in 5.1 and 7+). |
| `Invoke-Command -ComputerName ACADEMY-ICL-DC,LOCALHOST -ScriptBlock { Get-Service -Name 'windefend' }` | Run the same query on several hosts. |

---

## 13. Scheduled Tasks (`schtasks` equivalents)

| Command | Description |
|---|---|
| `Get-ScheduledTask` | List all scheduled tasks. |
| `Get-ScheduledTask -TaskName "Name" \| Format-List *` | Show all details of a task. |
| `Get-ScheduledTask -TaskName "Name" \| Get-ScheduledTaskInfo` | Last run time, last result and next run time. |
| `$action = New-ScheduledTaskAction -Execute "C:\path\program.exe"` | Define what the task runs. |
| `$trigger = New-ScheduledTaskTrigger -Daily -At 9am` | Define when it runs (`-Once`, `-Daily`, `-Weekly`, `-AtLogOn`, `-AtStartup`). |
| `Register-ScheduledTask -TaskName "Name" -Action $action -Trigger $trigger` | Create the task. |
| `Set-ScheduledTask -TaskName "Name" -User "DOMAIN\user" -Password "Password"` | Change the account the task runs as. |
| `Start-ScheduledTask -TaskName "Name"` | Run a task now. |
| `Disable-ScheduledTask` / `Enable-ScheduledTask -TaskName "Name"` | Disable or enable a task. |
| `Unregister-ScheduledTask -TaskName "Name" -Confirm:$false` | Delete a task. |

---

## 14. Interacting With the Web

| Command | Description |
|---|---|
| `Invoke-WebRequest -Uri "https://example.com" -Method GET` / `iwr` | Send an HTTP request and get the full response. |
| `(Invoke-WebRequest -Uri "https://example.com").Links \| Select-Object href` | List the links on a page. |
| `Invoke-WebRequest -Uri "https://example.com" \| Format-List Images` | List the images on a page. |
| `Invoke-WebRequest -Uri "https://example.com/file.ps1" -OutFile "C:\Temp\file.ps1"` | Download a file. |
| `Invoke-WebRequest -Uri <url> -UseBasicParsing` `[5.1]` | Avoid the Internet Explorer engine dependency in 5.1 (always on in 7+). |
| `Invoke-RestMethod -Uri "https://api.example.com/items"` / `irm` | Call a REST API. JSON is converted to objects automatically. |
| `(New-Object Net.WebClient).DownloadFile("https://example.com/tools.zip", "C:\Temp\Tools.zip")` | Download a file with .NET WebClient (legacy, but still works). |
| `Start-BitsTransfer -Source <url> -Destination C:\Temp\` | Download with BITS (resumable). Windows only. |

> In Windows PowerShell 5.1, `curl` and `wget` are aliases for `Invoke-WebRequest`. In PowerShell 7, they run the real `curl.exe`/`wget`.

---

## 15. Event Logs (`wevtutil` equivalents)

| Command | Description |
|---|---|
| `Get-WinEvent -ListLog *` | List all event logs. |
| `Get-WinEvent -ListLog * \| Where-Object RecordCount -gt 0` | Only logs that contain events. |
| `Get-WinEvent -ListLog "System" \| Format-List *` | Configuration of a log (size, path, retention). |
| `Get-WinEvent -LogName 'System' -MaxEvents 5` | Latest 5 events from a log. |
| `Get-WinEvent -LogName 'System' -MaxEvents 5 \| Select-Object -ExpandProperty Message` | Only the message text of those events. |
| `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}` | Events with a specific ID (4625 = failed logon). Reading the Security log needs admin. |
| `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddDays(-1)}` | Errors (Level 2) from the last 24 hours. |
| `Get-WinEvent -LogName 'System' -MaxEvents 100 \| Export-Csv C:\Temp\system.csv -NoTypeInformation` | Export events to CSV. |
| `(New-Object System.Diagnostics.Eventing.Reader.EventLogSession).ExportLog('System','LogName','*','C:\system_export.evtx')` | Export a log to an `.evtx` file (`wevtutil epl` equivalent). |
| `Get-EventLog -LogName System -Newest 10` `[5.1]` | Legacy cmdlet, removed in 7. Use `Get-WinEvent` instead. |

---

## 16. Windows Registry

### Registry hives

| Hive | PowerShell path | Description |
|---|---|---|
| HKEY_LOCAL_MACHINE (HKLM) | `HKLM:\` | Computer-wide settings: hardware, OS, drivers, installed software. |
| HKEY_CURRENT_USER (HKCU) | `HKCU:\` | Settings and preferences of the logged-in user. |
| HKEY_CLASSES_ROOT (HKCR) | `Registry::HKEY_CLASSES_ROOT\` | File types, UI extensions, COM registration. |
| HKEY_USERS (HKU) | `Registry::HKEY_USERS\` | Profiles of all loaded users, including the default profile. |
| HKEY_CURRENT_CONFIG (HKCC) | `Registry::HKEY_CURRENT_CONFIG\` | Current hardware profile (redirects to HKLM CurrentControlSet). |

Only `HKLM:` and `HKCU:` exist as drives by default. Use the `Registry::` prefix for the others, or create a drive: `New-PSDrive -Name HKU -PSProvider Registry -Root HKEY_USERS`.

### Registry commands (`reg.exe` equivalents)

| Command | Description |
|---|---|
| `Get-ChildItem -Path HKLM:\SOFTWARE\Microsoft` | List subkeys (`reg query` equivalent). |
| `Get-ChildItem -Path HKCU:\Software -Recurse -ErrorAction SilentlyContinue` | Go through a key and all its subkeys recursively. |
| `Get-Item -Path Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run \| Select-Object -ExpandProperty Property` | List the value names in a key. |
| `Get-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Run` | Show the values and data in a key. |
| `Get-ItemPropertyValue -Path <key> -Name <ValueName>` | Return just one value's data. |
| `Get-ChildItem -Path HKCU:\ -Recurse -ErrorAction SilentlyContinue \| Where-Object PSChildName -like '*Password*'` | Find keys whose names contain a string (`reg query /F /K` equivalent). |
| `Get-ChildItem -Path HKCU:\ -Recurse -ErrorAction SilentlyContinue \| Where-Object { $_.Property -like '*Password*' }` | Find keys that have a value name containing a string. |
| `New-Item -Path HKCU:\Software -Name KeyName` | Create a key. |
| `New-ItemProperty -Path HKCU:\Software\KeyName -Name "ValueName" -PropertyType String -Value "data"` | Create a value (`reg add` equivalent). Types: `String`, `ExpandString`, `DWord`, `QWord`, `Binary`, `MultiString`. |
| `Set-ItemProperty -Path HKCU:\Software\KeyName -Name "ValueName" -Value "new data"` | Change a value. |
| `Remove-ItemProperty -Path HKCU:\Software\KeyName -Name "ValueName"` | Delete a value. |
| `Remove-Item -Path HKCU:\Software\KeyName -Recurse` | Delete a key and its subkeys. |

---

## 17. Security, Permissions & Execution Policy

| Command | Description |
|---|---|
| `Get-ExecutionPolicy -List` | Show the script execution policy for every scope. |
| `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` | Allow local scripts to run for the current user. |
| `Unblock-File <file>` | Remove the "downloaded from the internet" mark from a file. |
| `Get-AuthenticodeSignature <file>` | Check a file's digital signature. |
| `Get-Acl <path> \| Format-List` | Show NTFS permissions. |
| `Get-Acl <source> \| Set-Acl <target>` | Copy permissions from one item to another. |
| `Get-MpComputerStatus` | Microsoft Defender status. |
| `Start-MpScan -ScanType QuickScan` | Run a Defender quick scan. |

---

## 18. Jobs (Background Tasks)

| Command | Description |
|---|---|
| `Start-Job -ScriptBlock { Get-ChildItem C:\ -Recurse }` | Run code in the background. |
| `Get-Job` | List jobs and their state. |
| `Receive-Job -Id 1 -Keep` | Get a job's output (`-Keep` leaves it available to read again). |
| `Wait-Job -Id 1` | Wait for a job to finish. |
| `Remove-Job -Id 1` | Delete a job. |
| `Measure-Command { <code> }` | Time how long a command takes. |

---

## 19. PowerShell Scripting

### File extensions

| Extension | Description |
|---|---|
| `.ps1` | Executable PowerShell script. |
| `.psm1` | Script module: defines the module's functions and variables. |
| `.psd1` | Data file / module manifest: describes a module in key/value pairs. |

### Running scripts

| Command | Description |
|---|---|
| `.\script.ps1` | Run a script in the current folder. The `.\` is required. |
| `. .\script.ps1` | Dot-source: run the script in the current scope so its functions and variables stay available. |
| `& "C:\My Scripts\script.ps1"` | Run a script whose path contains spaces. |
| `powershell.exe -ExecutionPolicy Bypass -File .\script.ps1` | Run a script with Windows PowerShell, bypassing the policy for that run. Use `pwsh` for 7+. |

### Language basics

| Syntax | Description |
|---|---|
| `$Variable = <input>` | Create a variable. |
| `$arr = @(1, 2, 3)` / `$arr[0]` | Array and indexing. |
| `$hash = @{ Name = 'Bob'; Age = 30 }` / `$hash.Name` | Hashtable (key/value pairs). |
| `[PSCustomObject]@{ Name = 'Bob'; Age = 30 }` | Create a custom object. |
| `"Hello $name"` vs `'Hello $name'` | Double quotes expand variables; single quotes are literal. |
| `"Total: $($items.Count)"` | Expand an expression inside a string. |
| `if ($x -gt 5) { } elseif ($x -eq 5) { } else { }` | Conditional. |
| `foreach ($item in $list) { }` | Loop over a collection. |
| `for ($i = 0; $i -lt 10; $i++) { }` | Counting loop. |
| `while ($cond) { }` | While loop. |
| `switch ($value) { 'a' { } 'b' { } default { } }` | Switch statement. |
| `try { } catch { $_.Exception.Message } finally { }` | Error handling (add `-ErrorAction Stop` to make cmdlet errors catchable). |
| `function Get-Thing { param([string]$Name) <tasks to run> }` | Function with a parameter. |
| `$true`, `$false`, `$null` | Boolean and null values. |
| `$?` / `$LASTEXITCODE` | Whether the last command succeeded / exit code of the last external program. |
| `$Error[0]` | The most recent error. |
| `Read-Host "Prompt"` | Read input from the user. |
| `Write-Output` (`echo`) vs `Write-Host` | Send objects down the pipeline vs print to the screen only. |
| `# Comment` | Single-line comment. |
| `<# Comments #>` | Multi-line comment block. |

### Building a module

| Command | Description |
|---|---|
| `New-ModuleManifest -Path .\MyModule\MyModule.psd1` | Create the module manifest. |
| `New-Item .\MyModule\MyModule.psm1 -ItemType File` | Create the module script file. |
| `function <name> { <tasks to run> }` | Define a function inside the module. |
| `Export-ModuleMember -Function <name> -Variable <variablename>` | Choose which functions and variables the module exposes (only valid inside a `.psm1`). |
| `Import-Module .\MyModule\MyModule.psd1` | Load the module into the session. |
| `$env:PSModulePath -split ';'` | Folders where PowerShell looks for modules automatically. |

---

This cheatsheet was created with the help of AI.
