## Controlled Malware Infection and Forensic Analysis ##

A controlled malware experiment was carried out to examine the artifacts created during a phishing-based malware infection process. The approach taken in conducting the research outlined here employs a form of experiment whereby observations are made of system behaviors prior to and following the execution of malware to pinpoint differences caused by the infection. From there, the artifacts created during the malware infection process can be isolated and analyzed. The forensic artifacts created can then help shed light on the malware interaction with the system.

The object of this study is a Hancitor sample that is executed following a simulated phishing attack. Hancitor is a type of loader malware often distributed via phishing emails and used to deliver further malicious payloads onto systems that have become infected.
The experimental framework comprises a virtual machine and a sandbox based in the cloud. As for the virtual machine, Windows 10 VM can be utilized using ProxMox Virtual Environment software. Besides that, Any.run service will help to analyze malware on the basis of a safe sandboxed environment where any activity can be recorded.

In order to verify abnormal system behavior, the proposed approach will rely upon the comparison method, including baseline and post execution comparison. Prior to any further steps, the system has to be evaluated when in the normal condition and with no activities performed. Therefore, normal processes and system performance will be registered to form the baseline.

After that, in order to create a malware impact, it will be necessary to perform a phishing simulation. Specifically, the file with malware code will be executed on a Windows virtual machine in order to emulate a legitimate user's activity. Simultaneously, all types of activity of the system will be recorded during malware execution. The same malware will also run in a sandbox environment.

The figure Below shows important information on the Malware we will be deploying for our Simulation:
<img width="1347" height="1255" alt="image" src="https://github.com/user-attachments/assets/75f38f72-1896-43d1-838c-11966c971e0f" />


**Experimental Environment**

The analysis will be conducted using both a local virtualized system and a cloud-based sandbox to ensure comprehensive observation of malware behavior.

* Operating Systems:
 * Windows 10 Virtual Machine (primary analysis system)
 * Optional Linux environment for additional monitoring
* Platforms and Tools:
 * Proxmox Virtual Environment for isolated virtual machine setup
 * Any.run for real-time behavioral analysis
 * System monitoring tools (built-in OS tools and sandbox reporting features)
* Containment Measures:
 * Virtual machine isolated from host system
 * Snapshots created before execution
 * No execution on host machine
 * Sandbox used for secondary validation

**Malware Sample**

* Source:
Malware samples were obtained from https://github.com/ashemery/malware4edu to ensure safe and educational use.

* Type:
Phishing-delivered malware loader-style malware such as Hancitor 

* Delivery Method:
The malware will be executed as a simulated phishing attachment to replicate real-world attack scenarios.

* Verification:
The sample will be reviewed prior to execution to confirm it is suitable for controlled analysis and does not pose risk outside the testing environment.

**Analytical Procedure**

1. Environment Initialization
* Create Windows virtual machine in Proxmox
* Record baseline system state:
* running processes
* CPU/memory usage
* file system structure
* Take VM snapshot for recovery

**Malware Execution**

* Transfer malware sample into VM
* Execute sample as a simulated phishing attachment
* Observe system behavior during execution

**Sandbox Execution**
* Upload malware sample to Any.run
* Execute within Windows sandbox
* Monitor:
* process tree
* network activity
* file changes

**Artifact Collection**

Data collected will include:

* Process creation and parent-child relationships
* File system changes (created/modified files)
* Registry modifications and persistence mechanisms
* Network connections (IP addresses, domains)
* Indicators of compromise (IOCs)


**Post-Execution Analysis**

* Compare system state before and after execution
* Identify persistence mechanisms
* Analyze communication behavior
* Extract and document IOCs

**Data Analysis**

All collected artifacts will be analyzed using digital forensic techniques to assess:

*The nature and scope of system modifications.

*Evidence that would support attribution or timeline reconstruction during an investigation.

*Potential detection and mitigation strategies based on observed behavior.



**Post-Execution Analysis**

After the successful execution of the malware delivered through phishing attacks (Hancitor), an examination will be performed after its execution based on a comparison between normal behavior of the system and abnormal behavior following infection to detect the impact of the malicious software on the system. The examination will include identifying the processes created, files created, registry actions taken, and communications over the network due to the infection. Additionally, the effects will be cross-referenced with the observations made using the Any.run platform.