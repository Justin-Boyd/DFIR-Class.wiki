# Introduction to DFIR

## Digital Forensics & Incident Response

* Digital Forensics (DF)
  * Examining and analyzing artifacts after a cyberattack
* Incident Response (IR)
  * Performing actions when a security breach occurs
* DFIR
  * Investigating and responding to a cyberattack after an incident

## What Is Digital Forensics?

* Revealing and collecting all electronic data without modifying or contaminating it
* Preserving evidence and reconstructing past events

## What Is Incident Response?

* Confronting and managing a security breach or attack
* Reducing damage and the cost of the recovery effort

## What Is Threat Hunting?

* Active defense
* Proactively searching for threats

## DF vs. IR vs. TH

* Digital forensics
  * After an attack
  * Find evidence
  * Host and network
  * Tier 3 in an SOC

* Incident response
  * During an attack
  * Reduce further damage
  * Host and network
  * Tier 2 in an SOC

* Threat hunting
  * All the time
  * Find undetected threats
  * Host and network
  * Tier 3 in an SOC

## DFIR Timeline

![DFIR Timeline](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/DFIR%20Timeline.png)

* IR planning should be done prior to an attack.
* The average time for an attack to be detected is 6 months.
* Digital forensics relies on data collected during IR.

# Incident Response Planning

## Incident Responder Responsibilities

* Establish an effective incident response plan (IRP) and maintain its effectiveness based on potential threats.
* Investigate current and past incidents and analyze them.
* Provide recommendations according to analyzed incident findings.

## IR Execution

* Successful IR
  * A good plan will provide a response for any relevant issue.
* Following the Steps
  * The plan should include various steps, such as containment and eradication.

## Six Stages

1. Preparation
2. Identification
3. Containment
4. Eradication
5. Recovery
6. Lessons Learned

# DFIR Process

## What Is Evidence?

* In a court of law: Anything you saw, heard, or said that proves something occurred
* In digital forensics: Log records, files, processes, etc.

## Example of Evidence

![Example of Evidence](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Example%20of%20Evidence.png)

* Autoruns identifies possible startup locations.
* Startup programs can be evidence of persistent malware.
* The programs reside in known folders and registry keys.

## DFIR Process

1. Collect evidence
2. Examine collected data
3. Analyze important artifacts
4. Report the findings

## DF Analysis Types

* Dead Analysis
  * Analyzing powered-off computers
  * May include analysis of cloned drives
* Live Analysis
  * Analyzing powered-on computers

## Targeted Artifacts

* Files on a Drive
* Memory Artifacts
* Processes
* Log Files
* Cached Data

## DF Domains

* Network Forensics
  * Focuses on gathering data about traffic passing through network equipment
* Host Forensics
  * Focuses on gathering data regarding hosts, such as files or memory

# DFIR Toolset

## Acquisition Tools

* dd (Data Dump): Drive Acquisition
  * A Linux utility for managing and converting storage drives
* FTK Imager: Drive and Memory Acquisition
  * Advanced forensic GUI-based program that enables multiple operations on images
* DumpIt: Memory Acquisition
  * A memory acquisition tool often used in Windows-based systems

## Drive Inspection Tools

* Autopsy: Open-Source
  * Autopsy is part of the sleuth kit collection of Python tools used for forensic investigations.
* FTK: Proprietary
  * Includes tools for cloned drive inspection
* EnCase: Proprietary
  * Includes many advanced features for image inspection

## Memory Inspection

* Volatility Framework
  * Open-source collection of Python tools supported by both Linux and Windows
* Rekall
  * Open-source framework for advanced forensic and incident response
* Not many tools exist that can perform computer memory forensics.

## Data Carving

![Data Carving](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Data%20Carving.png)

* Bulk Extractor
  * Attempts to recover files without using a file system structure
* HxD
  * Although not carving software, it is commonly used to view raw data.
* PhotoRec
  * A powerful carving tool mainly focused on media files

## Process Investigation

![Process Investigation](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Process%20Investigation.png)

* A key step in DFIR is investigating processes of infected systems.
* In Windows, this can be done using Sysinternals tools.
* The tools include a process explorer and process monitor.

## Network Forensics

* Wireshark: Static Analysis
  * Operates on data that was already captured
* NetworkMiner
  * Focuses more on artifact recovery than protocol analysis
* If network monitoring was not configured prior to an attack, it will only be relevant for memory artifacts (MA).

## Customized Tools

* Some tools can only be used for specific devices, such as DVRs.
* Some forensic tools are custom-made for dedicated parsing.
* Hashing is a common identification method
* Can prove the identity of specific files

# DFIR Use Case

## DF Scenario: Data Leak

![DF Scenario: Data Leak](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/DF%20Scenario%20Data%20Leak.png)

* DF can be used to prove data leak events.
* File carving can be used to identify if files existed on media devices even after deletion.
* Hashing can be used to verify file identification.

## PhotoRec

![PhotoRec](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/PhotoRec.png)

* Files deleted from a drive are not necessarily destroyed.
* They can often be recovered using special software.
* Tools like PhotoRec can parse drive images without accessing the file system.

## Metadata and EXIF

![Metadata and EXIF](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Metadata%20and%20EXIF.png)

* Files contain metadata hidden from the user.
* Metadata can include information regarding camera model and location.
* Tools like ExifTool can read this data and help the investigation.

## What Is EXIF?

* Includes GPS coordinates, camera models, and the exact time a photo was taken
* Can be used as evidence when an investigator recovers photos

# DFIR Environment

## DF Distributions

* Computer Aided INvestigative Environment (CAINE)
  * Used mainly for acquisition and live forensics
* REMnux
  * Used mainly as a persistent forensics system for memory artifacts
* FLARE VM
  * Used mainly for malware analysis

## FlareVM

![FlareVM](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/FlareVM.png)

* Windows can be turned into a DF environment using the FlareVM script.
* The script installs and configures many MA and RE tools.

## SIFT Workstation

![SIFT Workstation](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/SIFT%20Workstation.png)

* SIFT is a virtual Debian appliance dedicated to DF.
* Developed by SANS, a leading cybersecurity training institution
* Comes as a pre-packed OVA

## CAINE Live

![CAINE Live](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/CAINE%20Live.png)

* CAINE is a distribution that runs from a live USB.
* Its main feature is the ability to run entirely from RAM.
* It enables real-time forensic acquisition.

## Benefits of Live USB

* An essential part of any forensics toolkit
* Used for data acquisition and live forensics

## NirSoft Launcher

![NirSoft Launcher](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/NirSoft%20Launcher.png)

* As with a live USB, most forensic distros include additional tools.
* The tools can be executed without booting the distro.
* NirSoft Launcher is an example of a unified interface for such tools.

# DFIR Scenarios

## DFIR for Social Engineering

* In phishing, SE refers to investigating the message and attached links.
* In real-world social engineering, the IR team can set up decoys.
* Traces are usually emails, messages, and suspicious links.
* The evidence is typically collected from employees.
* DF for social engineering is followed by threat hunting to determine whether other employees were also affected.

## DFIR for Web Server Defacing

* Detect if and how the defacing occurred.
* Restore the content of the original site from backup.
* Intrusion Detection
  * Detect the intrusion point.
* Identifying Persistence
  * Detect if any backdoors remain.

## DFIR for Trojan Delivery

*  Response depends on whether the trojan was already executed.
* If executed, it focuses on containment and eradication.
* Involves malware analysis
* Reveals actions the trojan performed in the system