# Windows Security & Monitoring 

## Windows ISO file

https://windows-10.en.uptodown.com/windows/download

## PowerShell Commands

### Processes & Services

```powershell
# List all running processes with detailed info
Get-Process | Select-Object Id, Name, CPU, WS, Path | Sort-Object WS -Descending | Format-Table -AutoSize

# Get a specific process by name
Get-Process -Name notepad

# Kill a process by name or ID
Stop-Process -Name notepad -Force
Stop-Process -Id 1234 -Force

# List all services with status and start type
Get-Service | Select-Object Name, DisplayName, Status, StartType | Format-Table -AutoSize

# Start or stop a service
Start-Service -Name Spooler
Stop-Service -Name Spooler
```

### Networking

```powershell
# List all active TCP connections and listening ports with process IDs
Get-NetTCPConnection | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess

# List all UDP endpoints
Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess

# Classic netstat for compatibility
netstat -ano | Select-String "LISTENING"

# Map process IDs to process names
Get-Process -Id <PID>

# DNS lookup
Resolve-DnsName google.com -Type A
```

### Autoruns / Persistence

```powershell
# Check programs that auto-start on current user
Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"

# Check programs that auto-start system-wide
Get-ItemProperty -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty -Path "HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Run"

# Add a new auto-start entry (example: notepad)
New-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "NotepadAuto" -Value "C:\Windows\notepad.exe" -PropertyType String

# Remove an auto-start entry
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "NotepadAuto"
```

### Files & Hashes

```powershell
# List files in a directory with name and size
Get-ChildItem C:\Windows\System32 | Select-Object Name, Length

# Get SHA256 hash of a file
Get-FileHash -Path "C:\Windows\System32\notepad.exe" -Algorithm SHA256
```

### Firewall Rules

```powershell
# List all inbound and outbound rules
Get-NetFirewallRule | Select-Object DisplayName, Direction, Enabled, Action, Profile

# Create a new inbound rule to allow TCP port 22
New-NetFirewallRule -DisplayName "AllowSSH" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow

# Remove a firewall rule by display name
Remove-NetFirewallRule -DisplayName "AllowSSH"
```

### Event Logs

```powershell
# Get the latest 20 system events
Get-EventLog -LogName System -Newest 20 | Select-Object TimeGenerated, EntryType, Source, Message

# Query Windows event log using Event ID (more flexible)
Get-WinEvent -LogName Security -FilterHashtable @{Id=4624} -MaxEvents 20 | Select-Object TimeCreated, Id, Message
```

## Registry Basics

* **HKLM (HKEY\_LOCAL\_MACHINE):** Machine-wide settings, applies to all users.
* **HKCU (HKEY\_CURRENT\_USER):** Per-user settings.
* **Common Run keys for persistence:**

  * `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
  * `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`

## Windows Defender Firewall

* Controls inbound and outbound traffic.
* Managed via Control Panel → Windows Defender Firewall or PowerShell (`Get-NetFirewallRule`).
* Key concepts:

  * Inbound rules: what traffic is allowed into the system.
  * Outbound rules: what traffic is allowed to leave the system.

## Event Viewer

* Logs system activity: boots, crashes, logons, permission changes.
* Categories:

  * **System:** Drivers, service events.
  * **Application:** Application errors, crashes.
  * **Security:** Logons, permission changes.
* Launch: `eventvwr.msc`

## Sysmon (System Monitor)

* Part of Sysinternals.
* Installs as a service + driver.
* Records:

  * Process creation/termination
  * Network connections
  * File creation/changes
  * Registry changes
  * DLL loads, thread creation, process access

### Example install

```powershell
# Install Sysmon with default config
.\Sysmon64.exe -accepteula -i

# Check Sysmon service
Get-Service -Name Sysmon64
```

### View Sysmon events

* Event Viewer → `Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

### PowerShell query examples

```powershell
# List last 50 process creation events (Event ID 1)
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterHashtable @{Id=1} -MaxEvents 50 | Select-Object TimeCreated, Id, Message

# List last 50 network connection events (Event ID 3)
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterHashtable @{Id=3} -MaxEvents 50 | Select-Object TimeCreated, Id, Message
```
