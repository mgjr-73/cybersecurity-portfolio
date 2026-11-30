This investigation LAB was part of MYDFIR SOC Accelerator Day 38 focusing on evidence gathering using Open Source Intelligence (OSINT). 

Interested in joining MYDFIR? [Sign Up!](https://www.skool.com/signup?ref=cd5ee62b10bc47bea1b4d0c17ba7be5f)

Read on for the investigation details or [skip to the Sample Escalation Lette](#sample-client-escalation-letter).

# The Alert
```plaintext
Title: Suspicious Office Outbound Connections
Time: 2024-01-05 14:04:23 UTC
Hostname: DESKTOP-AHG74N
User: Bobby
Process: C:\Program Files\Microsoft Office\Office16\WINWORD.EXE
Outbound Connection: 5.180.114.198:443
File Hash: 15ce7d3c879975ca81777cf58f47409283e34ec1fe8e966fde608bc7eda16646
```
# OSINT Investigation

## IP Reputation

- **Current reputation**: VirusTotal and AbuseIPDB did not indicate significant current malicious activity. AbuseIPDB reported a 0% abuse confidence score with no abuse reports.

   ![VirusTotal IP reputation check](images/mydfir_osint1/mydfir-d38-01.png)

   ![AbuseIPDB IP reputation check](images/mydfir_osint1/mydfir-d38-02.png)

   Cisco Talos returned a neutral classification.
   ![Cisco Talos IP reputation check](images/mydfir_osint1/mydfir-d38-03.png)


- **Infrastructure ownership**: VirusTotal, AbuseIPDB, and Talos identify the IP address as belonging to EDIS Infrastructure, an Austrian hosting and internet infrastructure provider (ASN AS57169). This identifies the network provider, not necessarily the party operating the destination service.

   ![VirusTotal Historical WHOIS](images/mydfir_osint1/mydfir-d38-04.png)

- **Historical DNS activity**: VirusTotal Passive DNS records show that the IP resolved to domains associated with `direct888[.]net` around the alert date of `January 5, 2024`. Some historical records showed higher vendor detection counts than the current IP reputation results.

   ![VirusTotal Passive DNS](images/mydfir_osint1/mydfir-d38-05.png)

- **Historical context**: The alert is dated `January 5, 2024`, while the latest VirusTotal analysis shown in the investigation is from `November 2026`. Current reputation results may not reflect the IP's reputation or activity at the time of the alert.

- **Assessment**: Current IP reputation is inconclusive. However, historical DNS associations provide additional leads for investigating the destination infrastructure. The IP's historical association with suspicious domains warrants further investigation, but does not independently establish that the outbound connection was malicious.

## File Reputation
- **File identification:** The SHA-256 hash provided in the original alert identifies an Office Open XML document in VirusTotal.
    
- **Detection results:** VirusTotal reported 36/65 security vendors detecting the sample, with multiple vendors classifying it as a Trojan. This provides strong evidence that the file is malicious or at least highly suspicious.

   ![VirusTotal file reputation](images/mydfir_osint1/mydfir-d38-06.png)
    
- **File history:** VirusTotal reports a creation timestamp of January 4, 2024, and a first submission date of January 5, 2024. The submission date coincides with the alert date, although this does not establish when or where the file was first introduced to the organization.
    
- **Related files and names:** VirusTotal lists several filenames associated with the sample, including names containing the beginning of the alert's SHA-256 hash. The full hash should be compared before treating any similarly named file as an identical sample.

   ![VirusTotal related filenames](images/mydfir_osint1/mydfir-d38-07.png)
    
- **Network relationships:** The sample's VirusTotal relations include contacted URLs and domains associated with `direct888[.]net`. These relationships provide additional indicators for network searches. They do not independently establish that the client's endpoint contacted every listed URL or domain.

   ![VirusTotal URLs and domains](images/mydfir_osint1/mydfir-d38-08.png)
    
- **Dropped files:** VirusTotal reports a Windows shortcut file named `document.LNK` among the sample's dropped files. Its target, command-line arguments, and execution behavior would need to be examined to understand its purpose.

   ![VirusTotal dropped files](images/mydfir_osint1/mydfir-d38-09.png)
    
- **Threat intelligence:** VirusTotal community references and IBM X-Force related intelligence associate the sample with SideWinder APT activity. This is a potential threat actor association, not independently confirmed attribution.
    
- **Assessment:** The file has a strong malicious reputation based on multiple vendor detections and associated threat intelligence. Its relationships with suspicious domains and other artifacts provide useful investigative leads. Further endpoint investigation is necessary to establish whether the file was executed and what activity occurred on the affected host.

## Verdict
**Assessment**: Suspicious activity with a likely malicious file association. Endpoint compromise not confirmed.

OSINT findings indicate that the Office document identified by the alert's SHA-256 hash has a strong malicious reputation, with multiple security vendors classifying it as a Trojan. VirusTotal also identifies relationships between the sample and suspicious domains, while VirusTotal community references and IBM X-Force intelligence suggest a possible association with SideWinder APT activity.

Although current IP reputation results are inconclusive, historical DNS records provide additional context linking the destination infrastructure to suspicious domains around the alert date.

Based on these findings, the alert warrants escalation and further endpoint investigation. However, the available OSINT does not establish whether the document was opened or executed, whether malicious code initiated the outbound connection, or whether the endpoint was successfully compromised. These questions require corroboration from endpoint and network telemetry.

## Recommendations:

- Even though IP reputation was inconclusive, the investigation surfaced suspicious domain infrastructure associated with the IP. Validate the domain and IP indicators before blocking outbound traffic.
- Search historical and current outbound network and DNS traffic to identify other endpoints that communicated with the IP and associated domains.
- Search endpoints for files matching the identified SHA-256 hash, associated filenames, and other related indicators, including `document.LNK`. Preserve evidence and validate matches before quarantining or removing confirmed malicious files.
- Review MITRE ATT&CK for techniques associated with SideWinder activity, including relevant detection opportunities and mitigation procedures. Treat the actor association as unconfirmed.
- If endpoint investigation confirms compromise, perform appropriate containment, eradication, and recovery procedures.


# Sample Client Escalation Letter
Hello,

We are escalating a security alert involving a suspicious outbound connection initiated by Microsoft Word on one of your endpoints.

### 1\. Alert Summary

- **Date/Time:** January 5, 2024, 14:04:23 UTC
    
- **Hostname:** DESKTOP-AHG74N
    
- **User:** Bobby
    
- **Process:** WINWORD.EXE
    
- **Destination IP:** 5.180.114.198:443
    
- **File SHA-256:** 15ce7d3c879975ca81777cf58f47409283e34ec1fe8e966fde608bc7eda16646
    

### 2\. Investigation Findings

Our OSINT investigation identified the following:

- The destination IP currently has inconclusive reputation results. However, historical DNS records associate it with domains that received higher detection counts around the alert date.
    
- The Office document identified by the alert's SHA-256 hash has a VirusTotal detection ratio of 36/65, with multiple security vendors classifying it as a Trojan.
    
- The file has relationships with suspicious domains and URLs, including infrastructure associated with `direct888[.]net`.
    
- VirusTotal community references and IBM X-Force intelligence suggest a possible association with SideWinder APT activity. This attribution has not been independently confirmed.
    
- VirusTotal reports a Windows shortcut file named `document.LNK` among the sample's dropped files.
    

### 3\. Analyst Assessment

The file's reputation and associated infrastructure indicate a likely malicious document. The reported outbound connection from Microsoft Word is therefore concerning and warrants further investigation.

At this stage, we have not established whether the document was opened or executed on the endpoint, whether malicious code initiated the connection, or whether the endpoint was successfully compromised.

### 4\. Recommended Actions

We recommend:

1.  Preserve the suspicious document and relevant endpoint evidence for investigation.
    
2.  Investigate the endpoint for document execution, child processes, command-line activity, file creation, registry modifications, and persistence mechanisms.
    
3.  Search endpoint, DNS, and network telemetry for the identified file hash, associated filenames, IP address, and validated domains.
    
4.  Assess whether other endpoints exhibit similar activity.
    
5.  Consider isolating the endpoint if evidence of active compromise is identified.
    
6.  Evaluate blocking validated malicious indicators at the network and endpoint levels.
    

### 5\. Information Requested

To assist with the investigation, please confirm:

- Was the user expecting or working with the identified Office document?
    
- Does the user recognize the document or its source?
    
- Are there any known business activities that would explain the outbound connection?
    
- Has the endpoint exhibited unusual behavior or other security alerts around the reported time?
    

Please let us know if you authorize further endpoint investigation and any necessary containment actions.

Regards,

Security Operations Team