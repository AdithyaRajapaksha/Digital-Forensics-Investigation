# Digital Forensics Investigation – XYZ Manufacturing Insider Data Theft Case

> **⚠️ IMPORTANT NOTICE**
>
> **This repository contains only the supporting files, screenshots, forensic images, commands, scripts, and evidence used throughout the investigation.**
>
> **The complete investigation, detailed explanations, analysis, findings, methodology, evidence interpretation, and final conclusions are fully documented inside the accompanying Digital Forensics Investigation Report.**
>
> **This repository should be considered the practical evidence repository that supports the report.**

---

# Overview

This repository contains the practical work, supporting evidence, forensic artefacts, screenshots, command outputs, simulated evidence files, and documentation produced during a Digital Forensics Investigation conducted for the fictional organisation **XYZ Manufacturing**.

The investigation follows internationally recognised digital forensic principles to determine whether confidential Research & Development intellectual property was unlawfully accessed, concealed, transferred, or exfiltrated by an insider.

The practical work demonstrates proper evidence handling, forensic acquisition, integrity verification, hidden data analysis, anti-forensic detection techniques, and forensic artefact examination while maintaining forensic soundness throughout the investigation.

---

# Case Scenario

XYZ Manufacturing is a mid-sized automotive components company responsible for developing proprietary engine technologies.

Following the appearance of a confidential prototype engine design on a competitor's website, the company initiated a digital forensic investigation to determine whether an insider was responsible for the intellectual property leak.

The primary suspect, **Daniel Cross**, possessed authorised access to confidential R&D material and was suspected of copying, concealing, and transferring sensitive files using both his workstation and a removable USB device.

The investigation focuses on analysing the seized desktop computer and USB flash drive while maintaining evidential integrity and full chain-of-custody procedures.

---

# Investigation Objectives

The primary objectives of this investigation were to:

- Preserve digital evidence using forensically sound procedures.
- Maintain an unbroken Chain of Custody.
- Acquire forensic images of seized devices.
- Verify evidence integrity using cryptographic hashing.
- Identify hidden, deleted, or concealed data.
- Detect anti-forensic activities.
- Analyse possible file transfer methods.
- Reconstruct user activity through forensic artefacts.
- Determine whether confidential intellectual property was copied or transferred.
- Produce evidence suitable for legal or organisational proceedings.

---

# Investigation Methodology

The investigation followed a structured forensic workflow consisting of:

1. Evidence Identification
2. Evidence Preservation
3. Chain of Custody Management
4. Forensic Imaging
5. Hash Verification
6. Evidence Protection
7. Hidden Data Analysis
8. Artefact Examination
9. Timeline Reconstruction
10. File Transfer Analysis
11. Anti-Forensic Detection
12. Documentation & Reporting

---

# Practical Work Included

This repository contains practical demonstrations covering:

- Digital Evidence Acquisition
- SHA-256 Hash Verification
- Forensic Imaging
- Evidence Integrity Validation
- Simulated Desktop Disk Images
- Simulated USB Evidence
- File Listing Verification
- Read-only Evidence Protection
- Hidden Data Analysis
- Slack Space Analysis
- Unallocated Space Analysis
- Registry Artefact Analysis
- Alternate Data Stream Investigation
- Hidden Partition Analysis
- File Carving Demonstrations
- Timeline Reconstruction
- USB Artefact Analysis
- Chain of Custody Documentation
- Anti-Forensic Detection
- Supporting Screenshots
- Linux Commands Used
- Investigation Documentation

---

# Digital Forensic Principles Applied

Throughout the investigation the following forensic principles were maintained:

- Evidence Integrity
- Repeatability
- Accountability
- Non-destructive Examination
- Cryptographic Verification
- Secure Evidence Handling
- Procedural Transparency
- Proper Documentation
- Controlled Access
- Forensic Soundness

---

# Tools & Technologies

The investigation utilised a range of forensic tools and Linux utilities, including:

### Operating System

- Kali Linux

### Digital Forensic Tools

- Autopsy
- Foremost
- Scalpel
- EnCase (Referenced)

### Linux Utilities

- dd
- sha256sum
- chmod
- ls
- mount
- hexdump

### Analysis Areas

- File System Analysis
- Registry Artefacts
- Slack Space
- Unallocated Space
- File Carving
- Hidden Data
- Timeline Analysis
- USB Analysis

---

# Repository Structure

```
Digital-Forensics-Investigation-XYZ-Manufacturing/

│
├── evidence/
│   ├── desktop/
│   ├── usb/
│   ├── hashes/
│   └── screenshots/
│
├── forensic-images/
│
├── recovered-files/
│
├── commands/
│
├── chain-of-custody/
│
├── documentation/
│
├── reports/
│
└── README.md
```

---

# Evidence Integrity

To preserve evidential integrity:

- Original evidence was never modified.
- Bit-by-bit forensic images were created.
- SHA-256 hashes were generated before and after imaging.
- Evidence was stored as read-only.
- All analysis was performed on forensic copies.

---

# Chain of Custody

Proper Chain of Custody procedures were maintained throughout the investigation by:

- Assigning evidence identifiers.
- Recording evidence transfers.
- Maintaining access logs.
- Documenting every examination stage.
- Restricting evidence access to authorised personnel.

---

# Hidden Data Investigation

The practical investigation examined multiple hidden locations including:

- Slack Space
- Unallocated Space
- Alternate Data Streams (ADS)
- Hidden Partitions
- Windows Registry Artefacts
- Deleted Files
- Metadata
- User Activity Artefacts

---

# Anti-Forensic Analysis

The investigation also evaluated common anti-forensic techniques including:

- Secure Deletion
- File Wiping
- Encryption
- Hidden Containers
- Timestamp Manipulation
- Log Clearing
- File Disguising
- Steganography Indicators

---

# File Transfer Investigation

Potential insider data exfiltration methods examined include:

- USB Storage Devices
- Network Shares
- Email Attachments
- Cloud Storage
- ZIP/RAR Archives
- Encrypted Containers

---

# Skills Demonstrated

This project demonstrates practical knowledge in:

- Digital Forensics
- Evidence Acquisition
- Chain of Custody
- Forensic Imaging
- Cryptographic Hashing
- Incident Investigation
- Insider Threat Investigation
- Evidence Preservation
- Hidden Data Recovery
- Linux Forensics
- Timeline Reconstruction
- File Carving
- Documentation
- Digital Evidence Analysis

---

# Academic Purpose

This investigation was completed as part of an academic digital forensics assignment.

The scenario, evidence, and investigation are intended solely for educational purposes to demonstrate accepted forensic methodologies and professional investigative practices.

---

# Disclaimer

This repository contains simulated forensic evidence produced within a controlled educational environment.

The project is intended exclusively for learning, research, and academic demonstration. It does not contain evidence from any real organisation or real criminal investigation.

---

# Author

**Adithya Rajapakshe**

Computer Security & Digital Forensics

---

# Report Notice

📄 **The full investigation report contains the complete analysis, explanations, evidence interpretation, findings, screenshots, methodology, and final conclusions.**

**This repository serves as the practical evidence repository supporting that report.**
