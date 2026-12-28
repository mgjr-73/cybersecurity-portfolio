# First Watch Findings and Module Answers
#### ⚠️ WARNING: The section below contains investigation notes, evidence details, and my answers to the module questions. Expand it only if you're comfortable with spoilers or want to compare your findings.

## Day 1: Reconnaissance (Completed 10/29/26)
<details>
  <summary><strong>Pcap Investigation</strong></summary>
  
  - Found evidence of an automated SYN scan from 67.205.138.164 targeting 104.248.231.191. 
  - Scan revealed ports 80 and 22 were open.
    
</details>

<details>
  <summary><strong>Splunk Investigation</strong></summary>
  
  Query output showed indication of automated web probes from two IPs:
  - 185.220.101.44 - 44 requests on 20 August, 06:00–06:10.
  - 67.205.138.164 - 42 requests on 21 August, 09:00–09:13.
  
  inconclusive as to which one is the attacker, although both conducted automated probes.
  
</details>

### Module Questions and Answers
<details>
  <summary>Q1. Which address ran the port scan, and which ports did it find open?</summary>
  
  - Based on the pcap investigation, 67.205.138.164 ran the scan and found ports 22 and 80 open.
</details>
<details>
  <summary>Q2. Roughly how fast was the scan? What does that rate tell you about how it was run?</summary>
  
  - Over a thousand packets in nine seconds indicate it was an automated scan.
</details>
<details>
  <summary>Q3. Why does the SYN scan leave no trace in the web log, while the Nmap script probes do?</summary>
  
  - SYN scans do not complete the TCP handshake hence, no connection, no web access log. The Nmap script probes, however, completed the TCP connection and sent HTTP requests, generating web server telemetry.
</details>
<details>
  <summary>Q4. Two sources probed the web server. What would you need to see before calling either of them “the attacker”?</summary>
  
  - We would need additional evidence linking either source to malicious activity before identifying it as the attacker. For example, follow-up requests indicating attempted exploitation, such as SQL injection, command   injection, or path traversal, could provide stronger evidence. At this point, the observed activity supports reconnaissance, but does not establish malicious intent or attribution.
</details>
<details>
  <summary>Q5. If you checked 67.205.138.164 in a threat-intelligence service, what could a result tell you — and what couldn’t it prove?</summary>
  
  - Checking the IP against open-source threat intelligence services like VirusTotal did not show any reports of malicious activity. However, the absence of threat-intelligence reports does not prove that the IP is benign. Further investigation is needed to determine the nature of its activity. An automated port scan and web probe raise some red flags, but the intent remains unclear.
</details>


## Day 2: Web Enumeration (Completed 11/4/26)
<details>
  <summary><strong>Pcap Investigation</strong></summary>
  
  - **Top talkers:** `67.205.138.164` (external source IP) → `104.248.231.191` (Odapeeka web server).
    
  - **Automated web enumeration:** Initial analysis using the `http.request` filter revealed activity consistent with automated web enumeration. The source generated 45,896 HTTP requests within approximately five seconds. The requested paths included common files, directories, and file extensions, suggesting the use of a wordlist containing commonly targeted filenames and paths.
    
  - **Tool identification:** The HTTP requests identified `gobuster/3.8.2` in the User-Agent header, providing further evidence of automated directory and file enumeration.
    
  - **robots.txt discovery:** The server's `robots.txt` file revealed `/staff`, `/backup`, `/config`, `/logs`, and `/admin` in its Disallow list. These paths provided the scanner with additional targets to investigate.
    
  - **Information disclosure through index.html:** Inspection of the homepage's HTML source revealed internal information, including the location of `db.conf`, the organization's CMS version, internal development notes, and a message from an IT staff member.
    
  - **Responses to enumerated paths:** Requests to the disallowed paths listed in `robots.txt` returned HTTP 301 redirects. Further activity or access to the underlying resources has not been established from the observations so far.
    
  - **Web server identification:** HTTP responses revealed the web server software and version as `nginx/1.18.0 (Ubuntu)`. This information could help an attacker research vulnerabilities or misconfigurations associated with that software version.
    
</details>

<details>
  <summary><strong>Splunk Investigation</strong></summary>
  
  - **Suspicious User-Agent Activity**. The first query identified repeated activity associated with suspicious User-Agents:

    - **8/21:** Two separate occurrences at 3 AM and 4 AM, each generating 225 events. Source: `odapeeka_access.log`; User-Agent: `feroxbuster`.
    
    - **8/25:** One occurrence at 8 PM, generating 225 events. Source: `odapeeka_access.log`; User-Agent: `feroxbuster`.
    
    - **8/26:** Two separate occurrences at 2 AM and 8 AM, each generating 225 events. Source: `odapeeka_access.log`; User-Agent: `feroxbuster`.
    
    - **8/22:** 77 events associated with the User-Agent `gobuster`, from source `fw:enrich`. This activity was correlated with the client IP `67.205.138.164` identified during the PCAP investigation.
    

  - **Failed HTTP Request Activity**. The second query revealed an average of 7–8 failed HTTP requests per minute. Combined with the identification of Gobuster in the first query, this further supports the assessment that automated web enumeration was taking place.

  - **Discovered Paths**. The third query investigated paths identified during the PCAP investigation to corroborate the findings. Not only were the previously identified paths corroborated, but additional paths were discovered:

    - `/.git`
    
      `/db`
    
    - `/portal`
    
    - `/uploads`
    
    These paths warrant further investigation to determine whether they expose sensitive information or resources that should not be publicly accessible.

  - **Conclusions**

    - Based on the findings, there is evidence of repeated automated web enumeration activity involving the Odapeeka web server. The activity is suspicious, particularly given the repeated use of enumeration tools such as Feroxbuster and Gobuster.

    - However, despite the suspicious nature of the activity associated with IP `67.205.138.164`, we cannot establish malicious intent based on the available evidence alone.

    - Further investigation is warranted to determine whether the discovered paths are intended to be publicly accessible, whether any sensitive resources were successfully accessed, and whether the activity was authorized.
  
</details>

### Module Questions and Answers
<details>
  <summary>Q1. How many requests did the scan make in the PCAP, and how many were not 404?</summary>
  
  - The scan generated 45,896 HTTP requests, of which only 12 received responses other than 404 Not Found.
</details>
<details>
  <summary>Q2. What User-Agent did the scanner send? Would a normal web browser send it?</summary>
  
  - The scanner identified itself as gobuster/3.8.2. A typical web browser would not normally send this User-Agent because it identifies a specialized directory and file enumeration tool.
</details>
<details>
  <summary>Q3. Which directories did robots.txt reveal, and how did the server answer when the scanner asked for each one?</summary>
  
  - The paths listed in robots.txt included / (Allow), /staff, /backup, /config, /logs, and /admin (Disallow). The disallowed paths returned HTTP 301 redirects, while / returned the homepage.
</details>
<details>
  <summary>Q4. Why is Query 2 still useful against a scanner that fakes its User-Agent?</summary>
  
  - Query 2 is still useful because it identifies suspicious behavior based on request patterns, frequency, and volume rather than relying solely on the User-Agent header, which can be spoofed.
</details>
<details>
  <summary>Q5. Name two changes that would have reduced what this scan revealed.</summary>
  
  - Two changes that could have reduced the information exposed or limited the scan's effectiveness are:  
    - Remove sensitive internal information from HTML comments and source code.  
    - Implement detection and response rules to identify and restrict automated web enumeration based on suspicious request patterns.
</details>

## Day 3: Initial Access (Completed 11/12/26)
<details>
  <summary><strong>Pcap Investigation</strong></summary>
  
  - TCP handshake and SSH handshake observed between client `67.205.138.164` and server `104.248.231.191`.
  - Could not establish whether authentication was successful.
    
</details>

<details>
  <summary><strong>Splunk Investigation</strong></summary>
  
  Query output showed indication of automated web probes from two IPs:
  - On 8/23/26 37 login attempts were observed originating from `67.205.138.164` starting at `2:15:00` and ending at `2:19:50`.
  - Out of the 37 login attempts, 33 belonged to user `jchen`. 28 failed, 5 succeeded.
  - The 33 attempts from user `jchen` occurred within 4 seconds suggesting automated password guessing.
Further investigation is required to determine if user `jchen` conducted further actions after successfully logging in.
  
</details>

### Module Questions and Answers
<details>
  <summary>Q1. At what exact time did the attacker first log in, and to which account?</summary>
  
  - 2:17:40, jchen
    <img width="931" height="273" alt="image" src="https://github.com/user-attachments/assets/b85d7465-e462-498a-a9d8-1de8e7bce6dd" />

</details>

<details>
  <summary>Q2. How many failed attempts preceded the success? What does the timing tell you about the method?</summary>
  
  - Just to be sure there were no successful ones in the middle of the 28 failed attempts, I adjusted the query since the question says "preceded" which suggests time. I confirmed that all 28 came before the successful logins using the following query:
    
    ```spl
    index=odapeeka_incident sourcetype=linux_secure  (67.205.138.164 OR 104.248.231.191)
    | rex "(?<result>Failed|Accepted) password for (invalid user )?(?<user>\S+) from (?<src_ip>[0-9.]+)"
    | table _time user _raw
    | sort _time
    ```
    All 28 failed attempts preceded the successful logins. The failed and successful login attempts combined occurred within 4 minutes suggesting automated password guessing.
  
</details>

<details>
  <summary>Q3. Four attempts used accounts that don’t exist. What does that suggest about the attacker’s wordlist?</summary>

  - The usernames `admin`, `root`, `test`, and `oracle` suggest the attacker is using a generic wordlist containing common account names. However, the inclusion of `jchen` is interesting because it may indicate prior knowledge of a specific user on the target system. This could have come from reconnaissance or another source of information. It suggests the attacker may be combining generic username guessing with targeted account discovery.
  
</details>

<details>
  <summary>Q4. Why can’t the PCAP alone tell you the login succeeded?</summary>

  - SSH network communications are encrypted.
</details>

<details>
  <summary>Q5. Which control would most likely have stopped this: account lockout, key-only SSH, an alert on failures followed by success, or all three? Explain.</summary>

  - Account lockout could have helped prevent the 28 consecutive attempts against `jchen`, depending on the configured lockout threshold and duration. However, an attacker could potentially avoid triggering the lockout by adjusting the timing and frequency of attempts.

    Key-only SSH would eliminate password-based brute-force attempts as an authentication method, provided password authentication is disabled and the private key is not compromised.

    Finally, an alert for repeated authentication failures followed by a successful login would provide detection, allowing the SOC team to identify and investigate potentially compromised accounts. However, alerting alone would not prevent the successful login.

    Combining all three controls provides stronger protection by reducing the opportunity for password-based attacks, limiting repeated attempts, and improving the likelihood of detecting a successful compromise.
</details>

## Day 4: Command & Control (Completed 11/20/26)
<details>
  <summary><strong>Pcap Investigation</strong></summary>
  
  - 67.205.138.164 sent a total of 20 GET requests to Odapeeka web server (104.248.231.191)
  - The web server consistently responded with the same structure that contained JSON data, including sleep command and agent identifier jchen. The beacon parameter increment by 1 with each request-response flow.
  - Statistics show each request-response stream occurred at 30-second intervals with minimal jitter. 

    <kbd>
      <img src="./images/fw-d4-01.png">
    </kbd>
    These characteristics support periodic C2 beaconing behavior.
    
</details>

<details>
  <summary><strong>Splunk Investigation</strong></summary>
  
  - Two client IPs were observed communicating with the Odapeeka server. `185.220.101.44` and `67.205.138.164`.
  - `185.220.101.44` was observed conducting web scans and nothing further. 
  - IP address `67.205.138.164` has consistently shown progressive activity since Day 1.
  - The following interesting HTTP requests were observed from client `67.205.138.164`
    - `GET RANSOM_NOTE.html` x9
    - `POST /upload/exfil.tar.gz.enc` x1
    - `GET /c2/beacon.php?id=jchen&beacon=23&ts=1787541090` x24

    <kbd>
      <img src="./images/fw-d4-02.png">
    </kbd>

    <kbd>
      <img src="./images/fw-d4-03.png">
    </kbd>

  - For the `beacon.php` requests, the first one was observed on `8-24-26 at 02:59:59`. Last one at `03:11:30`. A total of 11 minutes and 31 seconds. Each request occurring at an average of 30 second intervals, with a jitter of 1.4 seconds. 
  - For the `RANSOM_NOTE.html` requests, the first one was observed on `8-27-26 at 5:05:00`. `Last one at 05:10:20`. A total of 5 minutes and 20 seconds. Each request occurring at an average of 40 second intervals, with 0 jitter.
  
</details>

### Module Questions and Answers
<details>
  <summary>Q1. How many check-ins were there, over what period, and at what average interval? </summary>

  - 24 requests, over 11m31s, with an average interval of 30s

</details>

<details>
  <summary>Q2. Which way do these requests travel, and how do you know from the log format? </summary>

  - The requests are inbound to the Odapeeka web server. The clientip field identifies `67.205.138.164` as the requesting client, and the raw HTTP log records `GET` requests to `/c2/beacon.php`. The available logs establish the direction of the requests, but do not show the corresponding HTTP responses.
  
</details>

<details>
  <summary>Q3. What does the id=jchen parameter suggest, and why is it only a suggestion? </summary>

  - user `jchen` was established from Day 3 as the account that was compromised and had a successful login result. It doesn't mean `jchen` is the one actually conducting the activity.
  
</details>

<details>
  <summary>Q4. What would you need (which sensor or log) to see outbound connections from Odapeeka? </summary>

  - Firewall logs can show outbound connections, including destination IPs and ports. DNS logs can provide additional context by showing outbound queries and the domains being resolved. EDR telemetry may also provide browser history, process activity, and network connection details that help identify which applications or processes initiated outbound communication. Correlating these sources can establish a much richer picture of outbound traffic behavior than relying on firewall logs alone.

</details>

<details>
  <summary>Q5. Write a one-line detection idea for this pattern that doesn’t rely on the URL being called “beacon.” </summary>

  - Rather than relying on URL strings, we need to detect behavior. For beaconing, we can write a detection that identifies an internal host making repeated HTTP requests to the same external destination at regular intervals over a defined observation window. We can calculate the time between consecutive requests and use the consistency of those intervals (jitter) to identify potential beaconing behavior. If the pattern meets defined thresholds for the minimum number of requests and timing consistency, the detection can generate an alert for further investigation.
  If I'm using Splunk as my SIEM, I would use the query from this module as a starting point for building the detection and eventually tuning it to account for legitimate recurring traffic.

</details>


## Day 5: Internal Reconnaissance (Completed 12/19/26)
<details>
  <summary><strong>Pcap Investigation</strong></summary>
  
  - Analysis of the provided pcap file contained 145 captured packets, with majority of communications occurring between 67.205.138.164 and 104.248.231.191, mostly consisting of encrypted communications via SSH.

    <kbd>
      <img src="./images/fw-d5-01.png">
    </kbd>
    &nbsp;
      <kbd>
      <img src="./images/fw-d5-02.png">
    </kbd>
    
 - We know from previous days that 67.205.138.164 has conducted suspicious activity towards Odapeeka server 104.248.231.191.
 - Since the communications were encrypted through SSH, we could not inspect the application-level contents of the sessions. However, the available network metadata provided context about the communicating hosts and their activity. Additional host telemetry was needed to investigate possible internal reconnaissance.
    
</details>

<details>
  <summary><strong>Splunk Investigation</strong></summary>
  
  - The `linux_audit` logs contained 129 events.
  -  Audit telemetry showed a sequence of command executions under UID 1005 on August 25, 2026
  - Six commands were observed within the initial activity window: whoami, uname, cat, netstat, id, and ps. Several are consistent with host reconnaissance, including user identification (`whoami`, `id`), system information discovery (`uname`), process discovery (`ps`), and network connection discovery (`netstat`). The purpose of `cat` could not be established because the command arguments were unavailable.
    <kbd>
      <img src="./images/fw-d5-03.png">
    </kbd>
  - These executions occurred within  2 minutes and 30 seconds, at consistent 30-second intervals suggesting deliberate, sequential command execution, but it could also be scripted or automated.
  - Additional commands `tar` and `curl` ran after more than 24 hours after the `ps` command. Their purpose cannot be established from the available audit fields because command-line arguments and parent-process information are unavailable. It does not establish that they were part of one uninterrupted operation but they could be important in the following day.
    <kbd>
      <img src="./images/fw-d5-04.png">
    </kbd>

  
</details>

### Module Questions and Answers
<details>
  <summary>Q1. List the six commands in order and map each to an ATT&CK technique. </summary>

    | Time | Executable | Command | Possible investigative purpose | MITRE ATT&CK |
    | --- | --- | --- | --- | --- |
    | 03:20:00 | `/usr/bin/whoami` | `whoami` | Identify the current user | T1033: System Owner/User Discovery |
    | 03:20:30 | `/usr/bin/uname` | `uname` | Identify system information | T1082: System Information Discovery |
    | 03:21:00 | `/usr/bin/cat` | `cat` | Read file contents; target unknown | Cannot map it. Not enough information as to which file was being concatenated. |
    | 03:21:30 | `/usr/bin/netstat` | `netstat` | Inspect network connections | T1049: System Network Connections Discovery |
    | 03:22:00 | `/usr/bin/id` | `id` | Identify UID, GID, and group memberships | T1033: System Owner/User Discovery |
    | 03:22:30 | `/usr/bin/ps` | `ps` | Enumerate running processes | T1057: Process Discovery |

</details>

<details>
  <summary>Q2. What does auid tell you that uid alone might not?</summary>

  - The `auid` field identifies the original user associated with a login session. It generally remains associated with the original login even when the user changes their effective identity using `sudo` or another privilege-switching mechanism.

    `uid` identifies real user identity was associated with the process at the time. For example:

    1.  User `analyst` logs in with UID `1005`.
    
    2.  Linux Audit records `auid=1005` for processes associated with that login.
    
    3.  The user runs `sudo` and becomes root (`uid=0`, `euid=0`).
    
    4.  The audit identity generally remains `auid=1005`.

    This allows investigators to trace activity back to the original login identity even when a user changes privileges.
</details>

<details>
  <summary>Q3. What would the audit configuration need to record for you to know what `cat` read</summary>

  - The audit configuration would need to generate `EXECVE` records to capture command-line arguments. These records would show the arguments passed to `cat`, potentially revealing the filename or path it accessed. The host did not produce these records, so the available telemetry was insufficient to determine what `cat` read.

</details>

<details>
  <summary>Q4. How would you phrase the link between UID 1005 and jchen in an incident report?</summary>

  - Although the account name `jchen` was identified during the Initial Access investigation and associated with previously observed C2 activity, the available audit data does not establish a relationship between `jchen` and `UID 1005`. Additional host telemetry, such as account mappings and authentication records, would be required to confidently associate the observed command executions with a specific user.

</details>

<details>
  <summary>Q5. Why did the PCAP show none of this activity?</summary>

  - The PCAP contained encrypted SSH communications. The commands were executed on the host and recorded by Linux Audit, rather than transmitted as individually visible network events. Because the SSH session was encrypted, the PCAP did not expose the application-level contents of the session, including the commands being executed.

</details>

