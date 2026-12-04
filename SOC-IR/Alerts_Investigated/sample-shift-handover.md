# Shift Hand-Off
SOC handoffs vary by organization, and most teams put them in a shift log or ticketing system. 

The common elements are:

- **Shift details**: who handed off, who receives it, and when.
- **Open cases**: status, verdict so far, and the next action with an owner.
- **Closed this shift**: a one-line verdict for anything resolved, so the next analyst doesn't reopen it.
- **Watch items**: things to monitor, like an active campaign or a rule that's noisy.
- **Environment notes**: outages, maintenance, or tuning changes that affect alerts.

&nbsp;

# Sample Shift-Handoff
The following is a mock hand-off from alerts I've investigated on different platforms. As mentioned above, SOC handoffs may vary from org to org so this is my best effort in coming up with one, based on what I was able to cobble together from online references.



## Shift Handoff 
**From**: Mario Gozum, Shift B (Night)

**To**: Ana Lyst, Shift A (Day)

**Time**: 2026-11-30, 07:45:00 (+05:00)

### Open cases

1. **SOC338, Lumma Stealer phishing (LetsDefend EventID 316)**

    - **Status**: Escalated to Tier 2. Endpoint contained.
    - **Verdict so far**: True Positive. Phishing email and link access confirmed.
    - **Not yet established**: whether the obfuscated PowerShell launcher (`mshta.exe`) executed, and whether a payload, persistence, or credential theft followed.
    - **Next actions (Tier 2)**: examine the launcher's command and process tree. Search other endpoints for windows-update[.]site and SMTP IP 132[.]232[.]40.201[.] Confirm the phishing email is removed from other mailboxes.
    - **Hold**: keep the endpoint contained until Tier 2 confirms it is safe to return to service.

2. **Suspicious Office outbound connection (MYDFIR lab exercise)**
    - **Status**: Escalation letter drafted. Waiting on client answers.
    - **Verdict so far**: Suspicious, likely malicious file. Endpoint compromise not confirmed.
    - **Client questions open**: Was the user expecting the document? Does the user recognize the source? Is there a business reason for the connection?
    - **Next actions**: check the endpoint for document execution, child processes, and document.LNK. Search for SHA-256 15ce7d3c...6646 and direct888[.]net in DNS and network logs. Validate indicators before blocking.

### Closed this shift

- **SOC167 EventID 117**: False Positive. The rule matched `ls` inside the word "skills" in a URL query. 
- **Recommendation**: match ls only in a command context. Detection owner to validate the revised rule.

### Watch items

- Phishing from lookalike senders such as update@windows-update[.]site. Check mail for similar domains.

### Environment notes

- None this shift.

&nbsp;

# References

Results for AI-assisted online search regarding shift hand-off templates: 
- [Passing the Baton: Shift Handovers Within Cybersecurity Incident Response Teams](https://journals.sagepub.com/doi/10.1177/15553434261476536)
- [Manage Shift Handover records](https://www.servicenow.com/docs/r/security-management/security-incident-response/manage-shift-handover-records.html)
- [Shift Operations & Handoff Standard](https://nutthakorn7.github.io/SOC-SOP/06_Operations_Management/Shift_Handoff.en/)
- [Shift Handover Log](https://nutthakorn7.github.io/SOC-SOP/11_Reporting_Templates/shift_handover.en/)
