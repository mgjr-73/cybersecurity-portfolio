# 🧪 Lab Environments

<p align="center">
   <kbd>
      <img width="591" height="445" alt="image" src="https://github.com/user-attachments/assets/6c3f8d5a-ddcb-4b4d-81f5-b2281935ae79" />
   </kbd>
</p>

These labs were built prompted by inspiration coming from watching a video, reading an article, learning platforms, or even asking AI one Saturday morning, "What no-cost to low-cost cybersecurity lab can I build over a weekend?".

Hopefully you can use the information here to jumpstart your own cybersecurity lab builds.

Happy building!!!


# Labs
- [Raspberry Pi 4 Cyber Lab](./Raspberry_Pi/)

  A headless physical device that runs 24/7 and only accessible via ssh. Initially built to learn OWASP web application security by running a docker instance of Webgoat/Webwolf. Yes, you can totally use a VM but where's the fun in that? Plus, you have to give up some of the RAM on your host machine. I presented this lab to the Cover6 Community Meetup - First Time Speaker session on 10/28/26. [Check out the slide deck HERE](./Raspberry_Pi/Raspberry_Pi_Cyber_Lab_15_Minute_Talk.md).

- [Small Business Vulnerability Assessment Lab](./Small%20Business%20Vulnerability%20Assessment/)

   A home lab that simulates a small office's network so I can practice a complete security assessment the way it would run for a real client: scope it, get authorization, scan it, verify the findings, write the report, fix the top issues, and re-scan to prove the fixes worked.

- [Wazuh Lab](../SOC-IR/MYDFIR/Wazuh-Challenge/)
  
  The Wazuh lab was built as part of a free 7-Day challenge by the [MYDFIR SOC Community](https://www.skool.com/mydfir-community/about). It involved deploying three virtual machines in VMWare: one Wazuh server and two endpoints with Wazuh agents. The exercises covered dashboard creation, simulated attacks to generate endpoint telemetry, detection and alert rule development, File Integrity Monitoring (FIM), and Active Response. This lab will serve as a foundation for future projects.

- [MYDFIR Forge Lab](../SOC-IR/MYDFIR/SOC_Accelerator/) 

   This lab was built in preparation for the SOC Accelerator course offered by the [MYDFIR Forge Community](https://www.skool.com/signup?ref=cd5ee62b10bc47bea1b4d0c17ba7be5f) (NOTE: This is separate from the MYDFIR SOC Community). The lab consists of five virtual machines running in VirtualBox: one Splunk server, two endpoints equipped with Splunk Forwarders, Suricata, and Zeek, and two isolated malware analysis VMs - REMnux and FLARE-VM.


&nbsp;

[Back to Main Page →](https://github.com/mgjr-73)