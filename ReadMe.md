SNMPMonitor — Setup & Operations Guide
Automated SNMP status reporter for Brother Color MFC printers (and any RFC 3805
Printer MIB-compliant device). Queries toner levels and error states via SNMPv2c
and emails an HTML report through Microsoft 365.
---
Files
File	Purpose
`Invoke-SNMPMonitor.ps1`	Main script — run by the scheduled task
`config.json`	All settings: device IPs, OIDs, email recipients
`Save-SMTPCredential.ps1`	One-time credential setup (run as service account)
`Install-ScheduledTask.ps1`	Creates service account + scheduled task (run as admin)
`Invoke-SNMPWalk.ps1`	Discovery helper — walks an SNMP subtree to find OID indexes
---
Quick-Start (5 Steps)
Step 1 — Copy files to the server
```
C:\SNMPMonitor\
    Invoke-SNMPMonitor.ps1
    config.json
    Save-SMTPCredential.ps1
    Install-ScheduledTask.ps1
    Invoke-SNMPWalk.ps1
```
Step 2 — Discover your printer's exact OID indexes
Some Brother models use a different supply index order. Run the walk tool first:
```powershell
cd C:\SNMPMonitor
.\Invoke-SNMPWalk.ps1 -HostAddress 192.168.1.100 -RootOID 1.3.6.1.2.1.43.11
```
Look for rows like:
```
1.3.6.1.2.1.43.11.1.1.6.1.1     STRING   black
1.3.6.1.2.1.43.11.1.1.6.1.2     STRING   cyan
1.3.6.1.2.1.43.11.1.1.8.1.1     INTEGER  6000      <- Max capacity, black
1.3.6.1.2.1.43.11.1.1.9.1.1     INTEGER  4200      <- Current level, black
```
The trailing `.1.1`, `.1.2` etc. are the supply index numbers. Update
`config.json` to match if they differ from the defaults.
Step 3 — Edit config.json
```jsonc
{
  "Email": {
    "SMTPServer":    "smtp.office365.com",
    "SMTPPort":      587,
    "SenderAddress": "alerts@yourdomain.com",   // M365 mailbox or shared mailbox
    "Recipients":    ["you@yourdomain.com"],
    "SendOnlyOnAlert": false   // true = only email when toner is low or error detected
  },
  "Devices": [
    {
      "IPAddress": "192.168.1.100",   // ← Change to printer's actual IP
      ...
    }
  ]
}
```
> **Sender account**: use a dedicated mailbox (e.g. `alerts@`) or a shared mailbox.
> It must have SMTP AUTH enabled in Exchange admin (disabled by default for new
> tenants — see note below).
Step 4 — Install service account + scheduled task (run PowerShell as Administrator)
```powershell
cd C:\SNMPMonitor
.\Install-ScheduledTask.ps1 -InstallPath C:\SNMPMonitor -RunTime "07:00"
```
This creates a local user `svc_snmpmonitor` and registers the task to run daily
at 07:00 under that account with least-privilege (no admin rights needed).
Change `-RunTime` to any 24-hour time you prefer, e.g. `"08:30"`.
Step 5 — Save SMTP credentials (run as the service account)
The credential is encrypted with Windows DPAPI — it can only be decrypted by
the same user account on the same machine.
```powershell
runas /user:svc_snmpmonitor powershell.exe
# A new window opens as svc_snmpmonitor. In that window:
cd C:\SNMPMonitor
.\Save-SMTPCredential.ps1
```
Enter the sender email and password when prompted. The file `smtp_credential.xml`
is created in `C:\SNMPMonitor\` and is useless to any other account.
---
Microsoft 365 — Required Admin Steps
Enable SMTP AUTH for the sender mailbox:
M365 Admin → Users → Active users → select mailbox → Mail → Manage email apps
Enable Authenticated SMTP
Or use an App Password if MFA is enabled on the account:
My Account → Security info → Add sign-in method → App password
Use that app password in `Save-SMTPCredential.ps1`
Shared mailbox (recommended — no licence needed):
Create shared mailbox `alerts@yourdomain.com`
Grant your service/IT user "Send As" permission
Use the IT user's credentials but send from the shared mailbox address
Update `SenderAddress` in config.json accordingly
---
Manual Test Run
```powershell
# Run immediately, see output in console
cd C:\SNMPMonitor
powershell.exe -ExecutionPolicy Bypass -File .\Invoke-SNMPMonitor.ps1

# Run as the service account (simulates scheduled task)
runas /user:svc_snmpmonitor "powershell.exe -ExecutionPolicy Bypass -File C:\SNMPMonitor\Invoke-SNMPMonitor.ps1"
```
---
Adding More Devices or OIDs
Edit `config.json` and add another object to the `Devices` array:
```jsonc
{
  "Name":      "HP LaserJet — Reception",
  "IPAddress": "192.168.1.101",
  "Community": "public",
  "Supplies":  [ ... ],
  "Alerts":    [ ... ]
}
```
Each device gets its own email when there is an issue.
---
Log File
Default: `C:\SNMPMonitor\snmp_monitor.log`
Override by setting `"LogPath"` in `config.json`.  
Logs rotate automatically when they exceed 5 MB.
---
Common Brother MFC SNMP OIDs (Reference)
Printer MIB (RFC 3805) — prtMarkerSupplies
OID	Description
`1.3.6.1.2.1.43.11.1.1.6.1.X`	Supply name (STRING)
`1.3.6.1.2.1.43.11.1.1.8.1.X`	Max capacity
`1.3.6.1.2.1.43.11.1.1.9.1.X`	Current level (`-2`=unknown, `-3`=pct-based)
X = supply index (1=Black, 2=Cyan, 3=Magenta, 4=Yellow, 5=Drum — may vary).
HR MIB — Printer Status
OID	Description
`1.3.6.1.2.1.25.3.5.1.1.1`	hrPrinterStatus (3=idle, 4=printing, 5=warmup)
`1.3.6.1.2.1.25.3.5.1.2.1`	hrPrinterDetectedErrorState (bitmask, 0=OK)
Page Counter
OID	Description
`1.3.6.1.2.1.43.10.2.1.4.1.1`	Total page count
---
Troubleshooting
Problem	Solution
`No SMTP credential found`	Run `Save-SMTPCredential.ps1` as `svc_snmpmonitor`
Email sends but ends up in spam	Use a real M365 mailbox with SMTP AUTH; check SPF/DKIM
All toner values show `N/A`	Run `Invoke-SNMPWalk.ps1` — OID indexes may differ on your model
Task runs but no email	Check `SendOnlyOnAlert` in config.json; look in the log file
SNMP timeout	Verify the printer IP, community string, and that UDP 161 isn't firewalled
`Access denied` running task	Re-run `Install-ScheduledTask.ps1` as Administrator
