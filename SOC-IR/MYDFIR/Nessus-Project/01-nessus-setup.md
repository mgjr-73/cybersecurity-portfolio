# Tenable Nessus in My Home Lab: Installation and First Scans
 
This write-up covers how I installed Tenable Nessus Essentials on the Ubuntu server that already runs my Wazuh SIEM setup(from the [Wazuh Challenge](../Wazuh-Challenge/readme.md)), ran my first host discovery and vulnerability scans, and then prepared the attached Windows endpoint for credentialed scanning.
 
## Lab Setup
 
| Component | Role |
|---|---|
| Ubuntu Server (`192.168.228.128`) | Wazuh server, now also hosting the Nessus scanner |
| Windows endpoint | Wazuh agent, scan target |
| Ubuntu endpoint | Wazuh agent, scan target |
| Tenable Nessus 10.12.7 (Essentials, free) | Vulnerability scanner |
 
Scan targets used for host discovery: `192.168.228.128`, `192.168.228.133`, `192.168.228.134`.
 
## Part 1: Installing Nessus
 
### Download the package
 
I pulled the Debian package straight onto the Wazuh server with curl using Tenable's download API:
 
```bash
curl --request GET \
  --url 'https://www.tenable.com/downloads/api/v2/pages/nessus/files/Nessus-10.12.7-ubuntu1604_amd64.deb' \
  --output 'Nessus-10.12.7-ubuntu1604_amd64.deb'
```
 
### Install it
 
Following Tenable's [Install Nessus on Linux](https://docs.tenable.com/nessus/Content/InstallNessusLinux.htm) guide, the package installs with `dpkg` and needs admin privileges:
 
```bash
sudo dpkg -i Nessus-10.12.7-ubuntu1604_amd64.deb
```
 
After successful installation, I verified the service was running.

<img src="./images/install-02.png">
 
### Initial configuration
 
With the service running, I browsed to the web UI to finish setup:
 
```
https://192.168.228.128:8834/
```

<img src="./images/install-01.png">

From there:
 
1. Chose Nessus Essentials.
2. Entered a name and email address to register and receive an activation code.
3. Entered the activation code.
4. Created the local Nessus admin account.
5. Waited for plugins to download and compile.
 
<img src="./images/install-03.png">
 
## Part 2: Guided Product Tour

I haven't used Nessus in quite a while so it was worth going through the product tour.

### Host discovery scan
 
- **My Scans > New Scan > Host Discovery**
- Entered the target IPs.
- Looked at the **Schedule** and **Notifications** options (scans can be set to recur and send alerts).
- Saved and launched.
 
### Reviewing the results
 
The results view has a few tabs worth knowing:
 
- **Summary:** scan details and a severity breakdown.
- **Hosts:** each discovered host with a bar showing findings by severity.
- **Vulnerabilities:** individual plugin findings (for host discovery, mostly informational items like the "Ping the remote host" result).
- **History:** past runs of the same scan.
 
### Vulnerability scan (Basic Network Scan)
 
- **Scans > New Scan > Basic Network Scan**
- Configured the General settings and target list.
- Looked at the **Credentials** tab (Host > Windows) and its default settings.
- Saved and launched.
 
### Analyzing vulnerability results
 
Things I practiced in the Vulnerabilities tab:
 
- Sorting findings by severity, name, or count.
   <img src="./images/install-05.png">
&nbsp;   
- Toggling grouping on and off. Grouped findings can show a **Mixed** severity label, which means the group contains findings at more than one severity. Drilling into the group shows the individual items.
   <img src="./images/install-08.png">
&nbsp;
- Drilling into findings to read the description, output, and solution.
   <img src="./images/install-04.png">
&nbsp;
- Checking the **Remediations** tab, which rolls findings up into suggested fixes.
   <img src="./images/install-07.png">
 
 
## Part 3: Scanning the Lab
 
### Wazuh comparison point
 
Before running Nessus against the endpoints, I pulled Wazuh's **Configuration Assessment** (SCA, Security Configuration Assessment) results for both the Windows and Ubuntu agents and exported the Windows results. This gives me a configuration-hardening view from Wazuh to set beside the vulnerability view from Nessus.
 
<img src="./images/install-06.png">

<img src="./images/install-09.png">
 
### Host discovery
 
Host discovery listed all three targets, but only `.128` and `.133` were available to select for scanning. I checked the Windows VM (virtual machine) and found it had gone offline. After bringing it back, I reran host discovery and then ran the scan.
 
<img src="./images/install-10.png">
 
### First vulnerability scan: mostly uncredentialed
 
The first Basic Network Scan ran **without credentials** against the endpoints. The Wazuh server itself showed as credentialed, which I attribute to Nessus running locally on that host.
 
### Reading the Auth column
 
The **Auth** column in Nessus results tells you whether credentialed checks worked, and it is reported **per protocol** (SMB, SSH, SNMP and so on). A single host can show SMB success and SSH failure at the same time.
 
| Status | Meaning |
|---|---|
| Pass / successful | Nessus logged in on that protocol. This does not guarantee it had enough rights for every local check. |
| Fail | Credentials were tried and rejected. |
| No credentials | The service was reachable, but no matching credentials were configured. |
| Insufficient privilege | Login worked, but the account could not run some checks. |
| Intermittent failure | Authentication worked at least once but failed on later attempts. |
| N/A | No authentication result was reported. This is not proof that credentials are correct. |
 
For troubleshooting, the host's authentication-status plugins and the **OS Security Patch Assessment** results show whether local checks actually ran and what blocked them.
 
> **Free version note:** Report and Export are DISABLED in Nessus Essentials.
 
## Part 4: Preparing Windows for a Credentialed Scan
 
An uncredentialed scan only sees what's exposed on the network. To get patch-level and local configuration findings, Nessus needs to log in. My Windows target is standalone (not domain-joined), so I followed Tenable's local account approach. Tenable's docs also describe a domain approach using a "Nessus Local Access" security group and a "Nessus Scan GPO" (Group Policy Object), which I reviewed but did not need here.
 
### 1. Create a dedicated local admin account
 
In **Computer Management**, I created a dedicated `nessus` local user and added it to the **Administrators** group.

<img src="./images/install-11.png">
 
A common mistake is creating a local account that gets Guest-level access when logging in remotely, which makes remote audits fail. The account should authenticate as itself (Classic sharing model, not Guest only).
 
### 2. Allow WMI through the firewall
 
Nessus relies on SMB (Server Message Block) and WMI (Windows Management Instrumentation).
 
- **Windows Defender Firewall > Inbound Rules > New Rule**
- Chose **Predefined > Windows Management Instrumentation (WMI)**
   <img src="./images/install-12.png">
- Enabled the WMI rules (ASync-In, WMI-In, DCOM-In)
   <img src="./images/install-13.png">
 
Tip from Tenable: these rules can later be scoped down by IP address to reduce abuse risk.
 
### 3. Handle UAC for local accounts
 
UAC (User Account Control) blocks remote admin actions for local accounts by default. I set UAC to **Never Notify** in User Account Control Settings, and added the registry value Tenable recommends as an alternative to disabling UAC:
 
```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
  LocalAccountTokenFilterPolicy (DWORD) = 1
```

<img src="./images/install-14.png">
<img src="./images/install-15.png">

### 4. Open File and Printer Sharing
 
- In `gpedit.msc`: **Local Computer Policy > Administrative Templates > Network > Network Connections > Windows Firewall > Standard Profile > Windows Firewall: Allow inbound file and printer exception** set to Enabled.
   <img src="./images/install-16.png">
- In Windows Firewall settings, enabled **File and Printer Sharing** so the scanner can reach TCP **139** and **445**.
 
### 5. Other prerequisites to know about
 
From Tenable's credentialed-check docs:
 
- **Remote Registry** must be running, or the scan policy can start it during the scan (the scan account needs admin rights for that).
- **Administrative shares** (`IPC$`, `ADMIN$`, `C$`) need to be available. Windows 10 disables `ADMIN$` by default.
 
### 6. Add Windows credentials to the scan
 
- **Scans > My Scans >** select the scan **> Configure**
- **Credentials > Host > Windows**
- Choose the authentication method and enter the SMB account username and password.
   <img src="./images/install-17.png">
&nbsp;
- Save, then launch the scan.
   <img src="./images/install-18.png">
 
## Lessons Learned
 
- **Hosts drop out quietly.** Discovery only offered two of three targets because the Windows VM had gone offline. Checking host state before scanning saves a wasted run.
- **Uncredentialed vs credentialed matters a lot.** The first scan was mostly uncredentialed, and the Auth column is the quickest way to tell.
- **Auth "pass" isn't the full story.** Login success doesn't mean every local check ran. The OS Security Patch Assessment plugins are the place to confirm.
- **Credentialed Windows scanning is mostly prep work.** Account type, WMI, UAC, firewall rules, Remote Registry, and admin shares all have to line up.
- **Lab-only shortcuts.** Disabling UAC and opening firewall rules is fine on an isolated lab VM, but in production I'd prefer the `LocalAccountTokenFilterPolicy` approach and IP-scoped firewall rules.

## Lab vs. Real-World Credentialed Scanning

The Windows prep in Part 4 was done by hand on a single standalone lab VM (virtual machine). That's fine for learning, but it isn't how credentialed scanning is set up in a real environment. Credentialed scanning is still standard practice in production, because uncredentialed scans miss most patch-level findings. What changes is who does the prep and how it gets done.

- **IT sets it up centrally.** In a domain, administrators push the prerequisites once through Group Policy, using a "Nessus Local Access" security group and a "Nessus Scan GPO" (Group Policy Object). The scanner then authenticates with a domain service account that is a local admin on the targets.
- **UAC changes usually aren't needed.** Remote UAC (User Account Control) filtering mainly affects local accounts. A domain account in the local Administrators group typically authenticates without disabling UAC or adding `LocalAccountTokenFilterPolicy`. That's a big reason my standalone setup needed extra steps.
- **Consultants request access instead of configuring it.** On a client engagement, the client provides a scan account or has their admins apply the prerequisites ahead of time, and the rules of engagement define it all. Larger organizations often store the scan account's credentials in a PAM (Privileged Access Management) vault, and the scanner retrieves them from there.
- **Agents avoid most of this.** Tenable's Nessus Agents run locally on each endpoint, so they don't need inbound SMB (Server Message Block) or WMI (Windows Management Instrumentation) access or remote credentials. They work well for laptops and hosts that are hard to reach over the network.

**Takeaway:** You wouldn't repeat these manual steps on client machines. Knowing what a credentialed scan depends on is still useful, though, because it's what you'd check first when a scan comes back with "Auth: Fail."
 
## References
 
- [Install Nessus on Linux](https://docs.tenable.com/nessus/Content/InstallNessusLinux.htm)
- [Credentialed Checks on Windows](https://docs.tenable.com/nessus/Content/CredentialedChecksOnWindows.htm)
- [Configure a Nessus Scan for Windows Logins](https://docs.tenable.com/nessus/Content/ConfigureNessusForWindowsLogins.htm)
- [Windows credential settings](https://docs.tenable.com/nessus/Content/Host.htm#Windows)
- [Enable "Start the Remote Registry service during the scan"](https://community.tenable.com/s/article/How-to-enable-the-Start-the-Remote-Registry-service-during-the-scan-option-in-a-scan-policy)
 
