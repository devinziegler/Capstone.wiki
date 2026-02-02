## Problem Statement

Persistence techniques allow malware to survive reboots and evade removal, making them a critical focus during incident response and forensic investigations. However, identifying persistence mechanisms manually can be time-consuming and error-prone, especially when malware blends into legitimate system behavior. Artificial intelligence offers an opportunity to assist analysts by identifying patterns associated with persistence techniques across multiple system artifacts. There is a need for an AI-assisted approach that helps detect and classify malware persistence mechanisms using forensic evidence collected from infected systems.

## Problem Solution

This project will execute malware samples inside a Windows virtual machine and collect forensic artifacts related to persistence, including registry keys, scheduled tasks, startup folders, and services. These artifacts will be labeled and used to train a machine learning model capable of identifying suspicious persistence behavior. The system will assist analysts by highlighting artifacts most likely associated with malware persistence based on learned patterns.

## Scope

* Windows VM setup with baseline snapshots

* Execution of malware samples that establish persistence

* Collection of forensic artifacts:

* Registry Run keys

* Scheduled tasks

* Startup folder entries

* Windows services

* Feature extraction and labeling

* Training a machine learning model to identify persistence-related artifacts

* Validation of model predictions against known persistence techniques

## References

1. MITRE ATT&CK – Persistence Techniques

2. NIST SP 800-86 – Integrating Forensic Techniques into Incident Response

3. Microsoft Windows Internals Documentation

4. Towards Data Science – Machine Learning for Malware Detection