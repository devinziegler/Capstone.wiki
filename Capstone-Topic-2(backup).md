## Problem Statement

Persistence techniques make it possible for a malware to always restart even after a reboot of a system. Persistence techniques are very instrumental during a forensic analysis; thus, they are a major focus of security analysis. Identifying these technologies using a manual method may take a very long period since these malware may seem to behave in a legitimate manner. AI provides a good chance to detect patterns related to persistence technologies across various system artifacts. A need exists for an AI-assisted mechanism aimed at identifying malware persistence technologies using forensic evidence obtained from infected systems.

## Problem Solution

In this project, the malware samples will be executed within a Windows virtual machine using a Windows operating system. Forensic evidentiary items related to malware persistence will be collected in the form of registry keys, scheduled tasks, startup folders, and services. These collected items will then be used to train a machine learning model that can be used to detect possible connections to malware persistence in the future.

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