# Wazuh Challenge Day 1: Deploying the Wazuh Server

Day 1 of my Wazuh challenge was all about getting the foundation in place. I built an Ubuntu Server virtual machine (VM) in VMware Workstation, installed Wazuh as an all-in-one server, and turned on archive logging so every event sent to Wazuh is stored and searchable, not just the ones that trigger alerts.

## Lab Setup

| Component | Details |
|---|---|
| Host machine | Dell Precision 7510 |
| Hypervisor | VMware Workstation 26H1 |
| Server OS | Ubuntu Server 24.04.4 LTS (Long Term Support) |
| VM resources | 2 vCPUs, 8 GB RAM, 100 GB disk (split into multiple files) |
| Network | NAT (Network Address Translation) |
| Hostname / IP | `wazuh-ubuntu-svr` / `192.168.228.128` |
| Wazuh | 4.14, all-in-one install (indexer, server, dashboard) |

## Part 1: Install VMware Workstation

My laptop was on Workstation 25H2, and the latest release was 26H1, so I logged in to my account and grabbed the new version. One new thing: the download page now asks for a home address and company before it lets you download. I entered "personal" for company.

### Verify the installer hash

Before installing I checked the hash. The download site listed an MD5 (Message Digest 5) value of `83f9b6cc7cf0e74ad3b15ccca27860af`, so I compared it in PowerShell:

```powershell
Get-FileHash -Algorithm md5 ".\VMware-Workstation-Full-26H1-25388281.exe"
```

```
Algorithm Hash                             Path
--------- ----                             ----
MD5       83F9B6CC7CF0E74AD3B15CCCA27860AF C:\Users\...\VMware-Workstation-Full-26H1-25388281.exe
```

The hashes matched, and the install went through with no issues.

## Part 2: Build the Ubuntu Server VM

I downloaded `ubuntu-24.04.4-live-server-amd64.iso` from the Ubuntu Server download page and created a new VM with these settings:

- **Hardware compatibility:** Workstation 25H2 or later
- **Processors:** 2 processors, 1 core each
- **Memory:** 8 GB
- **Network type:** NAT
- **I/O controller and disk type:** recommended defaults
- **Disk:** new virtual disk, 100 GB max, split into multiple files

   <img src="./images/wazuh-01.png">

During the Ubuntu install I kept the defaults, with one exception: I selected **OpenSSH server** when prompted so I could manage the box remotely. After the install finished, I rebooted into Ubuntu Server and adjusted the VM settings in VMware.


### Confirm network access

The login banner showed the server's IP address on `ens33`:

```
IPv4 address for ens33: 192.168.228.128
```

Then I confirmed I could SSH (Secure Shell) in from my Windows host:

```powershell
ssh <user>@192.168.228.128
```

<img src="./images/wazuh-02.png">

Working over SSH is much nicer than the VM console, especially for copying output.

### Update the system

```bash
sudo apt-get update && sudo apt-get upgrade
```

## Part 3: Download the Windows 10 ISO

The Windows 10 VM will be the endpoint I monitor later in the challenge. I searched for the Windows 10 ISO and downloaded Microsoft's Media Creation Tool to build it.

## Part 4: Install Wazuh

I followed the **Quickstart** guide on the Wazuh site (Install > Quickstart), which uses a single script to install the indexer, server, and dashboard on one machine.

One gotcha: I could copy and paste FROM the VM console but for some reason I couldn't paste into it, so I typed the command by hand:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The install finished with a summary showing the dashboard URL and the generated admin credentials:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: <generated password>
INFO: Installation finished
```

Copy that password somewhere safe right away. If you miss it, it's saved in the install files archive:

```bash
tar -xf wazuh-install-files.tar
# then look for wazuh-passwords.txt
```

I logged in to the dashboard at `https://192.168.228.128`. No agents were registered yet, but the server was already generating alerts from monitoring itself.

<img src="./images/wazuh-03.png">

## Part 5: Enable Archive Logging

By default, Wazuh only indexes events that match a rule and raise an alert. Turning on archives tells Wazuh to keep **everything** it receives, which is what I want for hunting and investigation later.

### Step 1: Configure the Wazuh manager

Edit `/var/ossec/etc/ossec.conf` and set `logall` and `logall_json` to `yes`.


Then restart the manager:

```bash
sudo systemctl restart wazuh-manager.service
```

### Troubleshooting: the manager wouldn't start

My first restart failed:

```
× wazuh-manager.service - Wazuh manager
     Active: failed (Result: exit-code) since Tue 2026-08-04 19:37:47 UTC; 22s ago
...
wazuh-maild: ERROR: (1235): Invalid value for element 'logall_json': yes:.
wazuh-maild: ERROR: (1202): Configuration error at 'etc/ossec.conf'.
wazuh-maild: CRITICAL: (1202): Configuration error at 'etc/ossec.conf'.
wazuh-maild: Configuration error. Exiting
...
Failed to start wazuh-manager.service - Wazuh manager.
```

The error pointed right at the problem. I had a stray colon after `yes` in the `logall_json` line (`yes:` instead of `yes`). After removing it, the manager came up cleanly:

```bash
sudo systemctl restart wazuh-manager.service
sudo systemctl status wazuh-manager.service
```

```
Active: active (running) since Tue 2026-08-04 19:46:12 UTC
```

<img src="./images/wazuh-04.png">

### Step 2: Configure Filebeat

Filebeat is what ships the archived events to the indexer. In `/etc/filebeat/filebeat.yml`, set archives to enabled under the Wazuh module:

```yaml
filebeat.modules:
  - module: wazuh
    alerts:
      enabled: true
    archives:
      enabled: true
```

Then restart Filebeat:

```bash
sudo systemctl restart filebeat.service
sudo systemctl status filebeat.service
```

<img src="./images/wazuh-05.png">

### Step 3: Create the index pattern in the dashboard

1. Open the menu > **Dashboard Management** > **Dashboards Management**.
2. Click **Index patterns** and create a new one.
3. Enter `wazuh-archives-*` as the pattern. It matched my index, `wazuh-archives-4.x-2026.08.04`.
4. Set the time field to `timestamp`.
5. Click **Create index pattern**.

<img src="./images/wazuh-06.png">

Now, in **Discover**, I can switch to the `wazuh-archives` pattern and see every event Wazuh receives.

## Part 6: Snapshot the Server

With everything working, I took a VMware snapshot of the Ubuntu server. If I break something later in the challenge, I can roll back to a clean, working Wazuh install instead of starting over.

## Bonus: Extend the Dashboard Session Timeout

The dashboard's default cookie and session timeout is 900000 ms (15 minutes). With a long, randomly generated password, logging back in that often gets old. To extend it, switch to root and edit `/etc/wazuh-dashboard/opensearch_dashboards.yml`:

```yaml
opensearch_security.cookie.ttl: 1800000
opensearch_security.session.ttl: 1800000
```

1800000 ms is 30 minutes.

<img src="./images/wazuh-07.png">

## Lessons Learned

- **Verify what you download.** Checking the installer hash takes ten seconds and confirms the file wasn't tampered with or corrupted.
- **Enable SSH during the OS install.** It saves time later and lets you copy and paste commands instead of retyping them in the VM console.
- **Read the error message.** The manager failure looked scary, but the log named the exact element and the bad value. One character was the whole problem.
- **Archives need two changes.** The manager has to write archives (`ossec.conf`) and Filebeat has to ship them (`filebeat.yml`). Then you need an index pattern to see them.
- **Snapshot before you experiment.** A clean baseline makes the rest of the challenge much less risky.
- **Save the generated password immediately.** And if you miss it, it's in `wazuh-install-files.tar`.

## References

- [Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh archives (logall and logall_json)](https://documentation.wazuh.com/current/user-manual/manager/event-logging.html)
- [Ubuntu Server download](https://ubuntu.com/download/server)
- [Video walkthrough](https://youtu.be/fKWrY-Wbq2A)