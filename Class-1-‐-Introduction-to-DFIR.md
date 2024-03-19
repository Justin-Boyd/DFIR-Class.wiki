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



# DFIR Environment



# DFIR Scenarios
