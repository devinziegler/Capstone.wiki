## Capstone topic 1
Controlled Malware Infection and Forensic analysis
## Problem Statement
Therefore, modern malware is capable of avoiding detection, remaining resilient after rebooting the systems, and manifesting little evidence for end users. For instance, it is extremely hard to understand how an attack happened or what data remains after a compromise. Even though it is common knowledge that malware analysis is well understood theoretically, few case studies have documented how a specific piece of malware affects an operating system and the evidence it leaves behind. It is not clear, in the absence of experiments, how investigators are supposed to find evidence after an attack or during a post-compromise forensic analysis. This illustrates the importance of performing controlled experiments of malware infections in a virtual environment
## Proposed Solution
The approach for the project will be the employment of virtual machines for safe infection with known samples of malware and subsequent forensic examinations and analysis. The virtual machine running the Windows environment will be utilized as the victim system, while additional virtual machines may be utilized for monitoring alongside the victim system. Prior to the malware’s execution, baseline system-state snapshot information will be obtained as well as any forensic information. The malware will then be injected using safe execution vectors such as a phishing email attachment.

After execution of this malware, system changes will involve analyzing file system access, registry modification, processes, persistence mechanisms, and network activities. The focus of this project will be on identifying malware artifacts that can be of great value to forensic examiners who will conduct an investigation on the system. The result of this project will be a case study on how malware impacts a system and what can be retrieved through carrying out a forensic investigation.
## Scope

## References

