After the virtual analysis environment is prepared, artifacts will need to be generated through controlled malware execution. The system will be configured to observe persistence-related artifacts using the following platforms.

* Proxmox Virtualization Environment
* Any.run Sandbox

## Proxmox Environment

Proceeding from the experiment design, the malware analysis procedure within the Proxmox environment will follow these steps:

* A Windows 10 virtual machine is created in the Proxmox environment
* A baseline snapshot of the VM is created before malware execution
* Baseline system activity such as running processes and network connections is recorded
* A malware sample is transferred and executed within the isolated VM
* System changes are monitored including registry modifications, scheduled tasks, and services
* Forensic artifacts are collected for later analysis
<img width="733" height="392" alt="image" src="https://github.com/user-attachments/assets/67854e8e-f1c7-4de5-8aba-31a39a28e388" />


## Any.run Sandbox Analysis

The Any.run sandbox will be used to observe malware behavior in an isolated analysis platform.

* The malware sample is uploaded to the Any.run sandbox
* A Windows analysis environment is selected
* System activity such as process creation, registry changes, and network traffic is monitored\
* Indicators of Compromise (IOCs) and behavioral data are collected from the sandbox report
* The results are documented for further forensic analysis
<img width="1207" height="720" alt="image" src="https://github.com/user-attachments/assets/0e50002a-80f9-45ee-a8bc-b30bb0fe6772" />
