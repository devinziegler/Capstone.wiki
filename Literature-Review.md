## Review of Prior Work on Malware Analysis


The major foundation of research concerning controlled malware execution is typically implemented within a dynamic sandbox environment that enables researchers to analyze malicious activities within isolated virtual systems. Several research studies have developed different technical implementations on the effective automation of malware detonation within sandboxed virtual machines to observe different runtime activities such as file changes, registry changes, and network communications. 

## Major Works

For example, researchers developed Cuckoo Sandbox to create an open-source framework based on automated dynamic analysis that enables malware execution with detailed behavioral reports [1]. Furthermore, TTAnalyze proposed a system-level emulation technique to monitor instruction-level traces within malware to effectively detect polymorphic malware activities. [3]. Although different studies contributed significantly to the development of behavioral malware analysis techniques, such research studies still primarily focused on runtime activities.


Further research extended large-scale sandbox data analysis and behavioral clustering of malware samples. For example, the Anubis sandbox platform provided advanced automated behavioral profiling and classification of malicious binaries using controlled execution environments [4]. Graziano et al. presented the analysis of data gathered from public dynamic analysis sandboxes to mine patterns of intelligence and identify shared behavioral traits among malware families [5]. Academic contributions in the development of custom sandbox environments further underlined that a separated virtual infrastructure is a desirable condition for controlled behavioral observation and safe experimentation.

Testing malware by design is a difficult task. Sand-boxed environments allow for more secure testing in a reduced risk environment. These environments are isolated from other systems to keep the malicious program from infecting unintended systems, this is especially important for zero day exploits when the exact intentions of the malware are unknown (9). Our project will expand on this source by not only creating a sandbox but executing malware inside it and analyzing the results. By isolating the target system, a controlled environment is created allowing for reproducible testing and capturing snapshots at any given time. Furthermore, our environment may have multiple machines in one sandbox to see how the malware replicates and moves laterally across a network. 


In a ThreatLabz report on Operation Neusploit, they examine a January 2026 campaign attributed to APT28 that exploited CVE-2026-21509 through malicious RTF documents targeting Central and Eastern Europe. The attack chain involved multi-stage payload delivery, including a dropper that deployed either MiniDoor, an Outlook VBA-based email stealer, or PixyNetLoader, a loader that established persistence through COM hijacking and scheduled tasks. PixyNetLoader ultimately extracted shellcode hidden within a PNG file using steganography and launched a .NET-based Covenant Grunt implant that communicated through legitimate cloud APIs for command and control.(2) Their report provides a detailed technical insight into modern malware staging, evasion, in-memory execution, and persistence mechanisms. However, even though this work was beneficial in documenting a real-world threat campaign, our work will still be necessary because this project focuses on intentionally deploying malware in a controlled environment to analyze infection and spread in real time rather than solely analyzing an observed attack from the past. 


CrowdStrike’s article provides an overview of malware analysis techniques, including static, dynamic, and hybrid approaches. It also covers cases such as malware detection, incident response, and threat hunting, highlighting the role of tools like CrowdStrike’s Falcon Sandbox in automating and enhancing analysis. Static analysis examines files for indicators like hashes and strings without running the code, while dynamic analysis involves executing the code in a sandbox to observe its behavior. Hybrid analysis combines both methods to detect more sophisticated malware. Falcon Sandbox provides insights into file, network, and memory activity, helping to identify evasive threats. While automation is key, manual code reversing remains crucial for uncovering hidden malware capabilities.(6) While this article is useful for understanding analysis techniques, our work is still needed as it deals with specific data rather than ideas or concepts. 


This article from the University of Halabja in Iraq explains that malware is malicious software that damages computer systems, steals data, and disrupts services, taking forms such as viruses, worms, spyware, adware, Trojans, bots, rootkits, backdoors, ransomware, and spam. It pays particular attention to ransomware, including the CovidLock malware that masquerades as a Covid‑19 tracking app, locks Android devices, and demands a Bitcoin ransom, but can be bypassed with a known PIN. The paper reviews technical countermeasures such as hardware and software firewalls, Microsoft and third‑party malware removal tools, antivirus and internet security suites (examples include  Windows Firewall, Kaspersky, Norton, McAfee), and a manual removal procedure using Task Manager, Process Explorer, and Autoruns to identify and delete malicious processes and files. It also stresses non‑technical defenses, especially staff training on malware awareness, safe email use, software updating, using original licensed software, and regular backups.(7) While this paper is useful, the majority of the issues rely on staff error and faulty programs. Our project will still be necessary as our focus relies on what happens after the malware is installed, and not how it was started. 



## Conclusion

In conclusion, while significant progress has been made in malware analysis through the development of controlled sandbox environments and automated behavioral analysis frameworks, gaps remain in fully understanding and responding to malware in real-time. Previous research, including major works such as Cuckoo Sandbox, Anubis, and TTAnalyze, has greatly contributed to the automation of dynamic analysis and the behavioral profiling of malware. However, these studies largely focus on runtime activities, often relying on historical attack patterns rather than direct interaction with malware in controlled, isolated environments. Our project aims to build upon their work by introducing a more comprehensive approach to malware testing, specifically by focusing on real-time execution within a sandbox and detailed monitoring of malware behavior, including how it would spread across multiple machines in a network. Unlike previous studies that primarily analyze past attacks or provide broad concepts, our work will provide a hands-on, reproducible testing environment, offering deeper insights into infection mechanisms, spreading strategies, and persistence methods. Ultimately, our approach enhances the understanding of current and future malware threats, providing valuable data for both researchers and cybersecurity professionals.






## References

1. Kent, Karen, et al. “Guide to Integrating Forensic Techniques into Incident Response.” CSRC, 1 Sept. 2006, csrc.nist.gov/pubs/sp/800/86/final#. 

2. Singh, Sudeep, and Roy Tay. “Operation Neusploit: APT28 Uses CVE-2026-21509: ThreatLabz.” Operation Neusploit: APT28 Uses CVE-2026-21509 | ThreatLabz, Zscaler, 3 Feb. 2026, www.zscaler.com/blogs/security-research/apt28-leverages-cve-2026-21509-operation-neusploit. 

3. Wong, Miuyi Yong. “An inside Look into the Practice of Malware Analysis.” An Inside Look into the Practice of Malware Analysis, 2021, blough.ece.gatech.edu/research/papers/ccs21.pdf. 

4. “Mitre ATT&CK®.” MITRE ATT&CK®, 12 Feb. 2015, attack.mitre.org/. 

5. Awasthi, Kriti. “Sandbox Analysis for Malware Detection Explained.” Fidelis Security, 20 July 2025, fidelissecurity.com/threatgeek/threat-detection-response/sandbox-analysis-for-malware-detection/. 

6. “Malware Analysis: Steps & Examples.” CrowdStrike, www.crowdstrike.com/en-us/cybersecurity-101/malware/malware-analysis/. 

7. Saeed, Mariwan Ahmed Hama. "Malware in computer systems: Problems and solutions." IJID (International Journal on Informatics for Development) 9.1 (2020): 1-8.

8. Azeem, M., Khan, D., Iftikhar, S., Bawazeer, S., & Alzahrani, M. (2024). Analyzing and comparing the effectiveness of malware detection: A study of machine learning approaches. Heliyon, 10(1), e23574. https://doi.org/10.1016/j.heliyon.2023.e23574 

9. Zalesskiy, Jack. “How to Create a Sandbox Environment (for Malware Analysis) .” ANY.RUN’s Cybersecurity Blog, 29 Feb. 2024, any.run/cybersecurity-blog/how-to-create-a-sandbox/. 

10. Behavioural Analysis of Malware Using Custom Sandbox Environments Master Thesis, projekter.aau.dk/projekter/files/320572089/10012020_Tarik_Muhovic_NDS_Master_Thesis.pdf. 
