# **Baseline Vulnerability Assessment Report**

### **Windows 10 Enterprise**

**Credentialed Vulnerability Assessment**

&nbsp;

**Assessment Date:** 2026-12-5

**Assessment Type:** Credentialed Scan

**Report Version:** 1.0

**Scanner:** Tenable Nessus

**Prepared By:** Mario Gozum / Analyst (Independent Security Assessment | Home Lab)

**DISCLAIMER: This vulnerability assessment was conducted in a controlled home lab using a Windows 10 Enterprise Evaluation virtual machine (version 21H2). The report focuses on selected findings to demonstrate vulnerability analysis, risk prioritization, and remediation recommendations. It is not intended to represent a comprehensive security assessment.**

**The operating system's end-of-life (EOL) status is acknowledged as a significant security concern but is treated separately from the patch-level findings discussed in this report.**

**For the purpose of this assessment, the analysis focuses on identifying and addressing individual security vulnerabilities under the assumption that the operating system remains within its supported lifecycle. Accordingly, recommendations focus on applicable security updates and configuration changes rather than operating system migration.**

## **1\. Executive Summary**

The assessment identified multiple vulnerabilities and security weaknesses affecting the operating system and installed components. Seven Critical plugin detections were selected for detailed analysis and consolidated into two findings involving missing Microsoft Windows and .NET Framework security updates. Other High and Medium severity findings were identified but were not examined in detail as part of this report.

## **2\. Assessment Scope and Methodology**

### Assessment Scope

The assessment focused on a single Windows 10 desktop:

- **Target IP:** `192.168.228.134`
    
- **Operating System:** Windows 10 Enterprise Evaluation, version 21H2
    
- **Assessment Type:** Credentialed vulnerability scan
    
- **Scanning Tool:** Tenable Nessus
    
- **Authentication:** Local Windows account using password-based authentication
    

The assessment was limited to the identified endpoint and did not include other systems or network infrastructure.

### Methodology

A credentialed vulnerability scan was performed using Tenable Nessus with the **Basic Network Scan** policy and the **Scan For All Web Vulnerabilities (quick)** scan type.

The scan was configured to scan all ports. Host discovery and assessment options retained their default settings. Password-based authentication was configured using a local Windows account, with all global credential settings enabled.

The scan completed in approximately 20 minutes, and Nessus reported successful authentication to the target.

The results were reviewed to identify reported vulnerabilities and security weaknesses, with attention to severity, supporting evidence, potential impact, and recommended remediation.

## **3\. Findings Summary**

<img src="./images/baseline-01.png">

| Severity | Count |
| --- | --- |
| Critical | 8   |
| High | 24  |
| Medium | 9   |
| Low | 0   |
| Informational | 188 |

&nbsp;

Seven Critical plugin detections were selected for detailed analysis and consolidated into two findings. The remaining Critical detection relates to the operating system's end-of-life status and is addressed separately in the assessment disclaimer.

&nbsp;

## **4\. Detailed Findings**

<img src="./images/baseline-02.png">

### Finding 1: Missing Microsoft Windows Security Updates

**Severity:** Critical  
**Nessus Reported CVSS:** 9.8  
**Affected Host:** 192.168.228.134

<img src="./images/baseline-03.png">

**Description**

Nessus identified that the Windows host is missing security updates. According to the plugin description, these updates address multiple vulnerabilities, including remote code execution (**RCE**) and local privilege escalation (**LPE**) affecting:

- Microsoft WDAC OLE DB Provider for SQL Server - RCE (CVE-2023-36402)
- Windows Pragmatic General Multicast (PGM) - RCE (CVE-2023-36397)
- Microsoft Protected Extensible Authentication Protocol (PEAP) - RCE (CVE-2023-36028)
- Windows Message Queuing Queue Manager - RCE (CVE-2026-100202)
- Network Policy Server (NPS) - RCE (CVE-2026-100222)
- Windows Text Shaping - RCE (CVE-2026-102210)
- Windows USB Mass Storage Class Driver - RCE (CVE-2026-68839)
- Microsoft UxTheme Library (uxtheme.dll) - RCE (CVE-2026-69276)
- Microsoft Windows Media Foundation - RCE (CVE-2026-69408)
- Windows RDP - RCE (CVE-2026-58594)
- Windows FTP Service - RCE (CVE-2026-49172)
- Windows Secure Kernel Mode - LPE (CVE-2026-42982)

**Evidence**

The Nessus plugin output reported that the following Windows system file had not been patched:

File\*\*:\*\* `C:\Windows\system32\ntoskrnl.exe`

| Plugin ID: | Detected Version | Expected Version | Missing Update | KB Release Date | Associated CVEs |
| --- | --- | --- | --- | --- | --- |
| 185585 | 10.0.19041.3570 | 10.0.19041.3693 | [KB5032189](https://support.microsoft.com/help/5032189) | November 2023 | CVE-2023-36402, CVE-2023-36397, CVE-2023-36028 |
| 365467 | 10.0.19041.3570 | 10.0.19041.7802 | [KB5126657](https://support.microsoft.com/help/5126657) | October 2026 | CVE-2026-100202, CVE-2026-100222, CVE-2026-102210 |
| 343867 | 10.0.19041.3570 | 10.0.19041.7725 | [KB5122878](https://support.microsoft.com/help/5122878) | September 2026 | CVE-2026-68839, CVE-2026-69276, CVE-2026-69408 |
| 326867 | 10.0.19041.3570 | 10.0.19041.7548 | [KB5099539](https://support.microsoft.com/help/5099539) | July 2026 | CVE-2026-58594, CVE-2026-49172, CVE-2026-42982 |

The plugin determined the missing update based on the reported file version. Nessus explicitly notes that it did not test whether the listed vulnerabilities were exploitable.

**Potential Impact**

The missing security updates are associated with multiple remote code execution and local privilege escalation vulnerabilities. If the applicable vulnerable components are present and the relevant prerequisites are met, exploitation could allow an attacker to execute code on the affected system or elevate their privileges, potentially gaining greater control over the system and access to restricted resources.

**Recommendation**

Apply the appropriate Microsoft security updates to bring the Windows installation to a supported patch level. Verify the installed update and affected system component versions following remediation.

### Finding 2: Missing Microsoft .NET Framework Security Updates

**Severity:** Critical  
**Nessus Reported CVSS:** 9.8  
**Affected Host:** 192.168.228.134

<img src="./images/baseline-04.png">

**Description**

Nessus identified that the Windows host is missing .NET Framework security updates. According to the plugin description, these updates address multiple vulnerabilities, including denial-of-service (**DoS**), local code execution (**LCE**), security feature bypass vulnerabilities **(SFB)**, Privilege Escalation, and Information Disclosure. Some of these could enable man-in-the-middle (**MITM**) attacks, allow applications to incorrectly accept untrusted certificates, compromise an FTP server, or enable an attacker to perform remote code execution (**RCE**):

- Allocation of resources without limits or throttling - DOS (CVE-2026-47302)
- Stack-based buffer overflow - DOS (CVE-2026-50527)
- Protection mechanism failure - LCE (CVE-2026-50646)
- Denial of service - DOS (CVE-2023-36042, CVE-2024-21312)
- SFB in System.Data.SqlClient SQL data provider - MITM, potential interception and modification of TLS traffic (CVE-2024-0056)
- SFB in applications using X.509 chain-building APIs. Improper certificate validation could allow an application to accept an untrusted certificate (CVE-2024-0057)
- SFB in ASP.NET. Bypass of security checks protecting internal web applications, potentially allowing unauthorized access (CVE-2023-36560)
- Privilege escalation in the .NET Framework FTP component. An attacker could inject arbitrary commands into an FTP server (CVE-2023-36049)
- Information disclosure in .NET Framework. An attacker could obtain an ObjRef URI. Potential for RCE (CVE-2024-29059)

**Evidence**

The Nessus plugin output identified Microsoft .NET Framework 4.8 and reported that the installation was missing the following cumulative security update:

| Plugin ID | Component | Detected Version | Expected Version | Missing Cumulative Update | KB Release Date | Associated CVEs |
| --- | --- | --- | --- | --- | --- | --- |
| 329339 | Microsoft .NET Framework | 4.8 |     | [KB5101006](https://support.microsoft.com/help/5101006) | July 2026 | CVE-2026-47302, CVE-2026-50527, CVE-2026-50646 |
| 187901 | Microsoft .NET Framework 4.8  <br>(system.web.dll version check) | 4.8.4672.0 | 4.8.4690.0 | [KB5033909](https://support.microsoft.com/en-us/help/5033909) | January 2024 | CVE-2023-36042, CVE-2024-21312, CVE-2024-0056, CVE-2024-0057 |
| 185887 | Microsoft .NET Framework 4.8  <br>(system.web.dll version check) | 4.8.4672.0 | 4.8.4682.0 | [KB5031988](https://support.microsoft.com/en-us/help/5031988) | November 2023 | CVE-2023-36560, CVE-2023-36049, CVE-2024-29059 |

- Plugin 329339 - .NET Framework Security Updates  
    <img src="./images/baseline-05.png">
- Plugin 187901 – .NET Framework Security Updates and `system.web.dll` Version Check
    <img src="./images/baseline-06.png">
- Plugin 185887 – .NET Framework Security Updates and `system.web.dll` Version Check  
    <img src="./images/baseline-07.png">

Additional References:

- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2023-36042
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-0056
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-0057
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-21312
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2023-36049
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2023-36560
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-29059

&nbsp;

The plugin determined the missing update based on the application's reported version. Nessus explicitly notes that it did not test whether the listed vulnerabilities were exploitable.

**Potential Impact**

The missing security updates are associated with multiple denial-of-service (DoS), local code execution (LCE), security feature bypass (SFB), privilege escalation, and information disclosure vulnerabilities. If the affected components are present and the relevant prerequisites are met, exploitation could allow an attacker to execute unauthorized code, disrupt resource availability, bypass application security controls, escalate privileges, or obtain information that could potentially facilitate further exploitation, including remote code execution (RCE).

**Recommendation**

Apply the appropriate Microsoft security updates to bring the .NET Framework installation to a supported patch level. Verify the installed update and affected system component versions following remediation.

&nbsp;

## **5\. Overall Assessment**

The Nessus vulnerability assessment identified multiple security weaknesses on the Windows 10 host, including 8 Critical, 24 High, and 9 Medium severity findings. An additional 188 Informational findings were reported, representing system and configuration observations that may provide useful context but do not necessarily require remediation.

Of the 8 Critical Nessus detections, 7 were selected for detailed analysis and consolidated into two report findings. The remaining Critical detection relates to the operating system's end-of-life status, which is acknowledged separately in the assessment disclaimer.

The selected findings highlight security weaknesses involving missing Microsoft Windows and .NET Framework security updates, as well as vulnerabilities that could affect system availability, code execution, application security controls, and information confidentiality. If the affected components are present and the relevant exploitation conditions are met, these weaknesses could expose the host to compromise or service disruption.

The assessment was performed using credentialed scanning, and Nessus reported successful authentication. This provided the scanner with access to local system information, including installed software and component versions, supporting the identification of missing security updates.

Overall, the results indicate that the host requires remediation, with priority given to the Critical and High severity findings. This report represents a point-in-time assessment of the selected host and does not establish that any vulnerability was successfully exploited or that the system was compromised.

&nbsp;

## **6\. Recommendations**

Based on the assessment results, the following actions are recommended:

1.  **Remediate selected Critical findings:** Prioritize the seven Critical findings analyzed in this report. Review the affected components and apply the appropriate vendor security updates or configuration changes. Where multiple findings involve the same software component, evaluate whether a newer cumulative update addresses multiple outstanding vulnerabilities.
    
2.  **Review remaining High and Medium findings:** Conduct additional analysis of the 24 High and 9 Medium severity findings. Validate their applicability, assess potential impact and exposure, and establish remediation priorities based on risk to the affected system.
    
3.  **Verify remediation:** Confirm that applicable security updates and configuration changes have been implemented. Validate affected component versions and perform a follow-up Nessus scan to determine whether the original findings have been resolved.
    
4.  **Establish ongoing vulnerability management:** Maintain a remediation tracking process to document identified weaknesses, responsible parties, remediation actions, target dates, and validation results. Reassess systems periodically to identify newly introduced or unresolved vulnerabilities.
    

Remediation should be performed through an appropriate change-management process, with testing before deployment where necessary to minimize operational disruption.

&nbsp;

## **7\. Validation / Retesting**

Following remediation, a follow-up vulnerability scan should be performed to verify that the identified security weaknesses have been addressed.

The validation process should include:

1.  **Verify update installation:** Confirm that the applicable Microsoft Windows and .NET Framework security updates have been successfully installed.
    
2.  **Verify component versions:** Where Nessus identified outdated file versions, verify that the affected components have been updated to the expected or newer applicable versions.
    
3.  **Perform a follow-up scan:** Rerun Nessus against the same target using the original scan configuration to maintain consistency with the initial assessment.
    
4.  **Compare scan results:** Review the new results against the original findings to determine whether the corresponding plugin detections have been resolved, remain present, or require further investigation.
    
5.  **Document outstanding findings:** Record unresolved vulnerabilities, remediation limitations, and any accepted risks or compensating controls for further review.
    

A finding should not be considered remediated solely because an update was installed. The follow-up assessment should provide evidence that the vulnerability detection is no longer present or that the identified weakness has otherwise been effectively addressed.

Retesting has not been performed as part of this assessment. Validation results should be documented following remediation and the subsequent scan.