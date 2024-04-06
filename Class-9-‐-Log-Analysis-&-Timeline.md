# Log Overview

## What Are Logs?

* Logs can be created automatically by systems, but some require manual setup.
* Almost all apps and operating systems are generating logs or can be configured to generate logs.
* Some applications and devices differentiate between various types of logs.
* Logs can be found according to their file names or using GUI-based options.

## Why Use Logs?

* Store information that is not found elsewhere.
* Record useful information about certain events in the system.
* Logs can assist in the troubleshooting process when errors occur.
* Regarded as evidence in a court of law
* Required for many governance, risk management, and compliance (GRC) strategies
* Included in an incident response investigation

## Log Classification

* Informational
* Debug
* Warning
* Error
* Alert

## Common Log Generators

* Syslog  -  Used by Linux OS with TCP/UDP protocol on port 514
* SNMP  -  Network device management
* LEA  -  Proprietary checkpoint protocol
* Event Viewer  -  Used by Microsoft Windows
* Database  -  Many applications work with database event logs.
* SDEE  -  Backward compatiblewith RDEP

## Network Time Protocol (NTP)

* Syncs clocks across the network
* Ensures a more accurate event timeline
* Can operate locally or over the internet

## Timeline

* Constructs a picture of all key logged events
* Reveals the sequence of events
* Mandatory in many forensic reports

# Windows Logs

* Types: Application, service, security, and system
* Application and service logs include many useful logs, such as PowerShell and Terminal Services.
* Can be used to troubleshoot blue screen of death (BSOD) errors
* Can be used to investigate successful and failed logons

## Windows Event Viewer

![Windows Event Viewer](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Windows%20Event%20Viewer.png)

* Presents details of events (at the bottom of the window)
* Each event category has a unique ID.
* The details section displays events in XML format.

## Event Viewer Log Filtering

![Event Viewer Log Filtering](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Event%20Viewer%20Log%20Filtering.png)

* Enables faster viewing of essential event information
* Filters include date and time, event level, event ID, and more.
* It is also possible to filter by XML.

## Event IDs

* 4720  -  A user account was created.
* 4726  -  A user account was deleted.
* 4727  -  A security-enabled global group was created.
* 4624  -  A successful logon
* 1102  -  An audit log was cleared.
* 4732  -  A member was added to a security-enabled local group.
* 4725  -  A user account was disabled.
* 4625  -  An account failed to log on.

## Logon Type IDs

* 2  -  Interactive login
* 3  -  Network
* 4  -  Batch
* 5  -  Service
* 7  -  Unlock
* 8  -  Network clear text
* 10  -  Remote interactive
* 11  -  Logon with cached credentials

## PowerShell Logs

* Store historical PowerShell commands
* Two ways to view historical PowerShell records:
  * Open PowerShell and click the UP key.
  * Open the file at the following location: %AppData%\Microsoft\Windows\PowerShell\PSReadLine
* PowerShell history helps detect fileless attacks.

# Log Analysis

## Pre-Analysis Notes

* Define log analysis goals.
* Analyze logs to characterize the element that may be involved in an event.
* Use logs to choose appropriate tools for the investigation.
* Note that it is not recommended to search through a log line by line.

## Query Builder

* Microsoft Log Parser 2.2
  * CLI interface used to parse and investigate logs via SQL
  * Can extract data from text-based files, such as LOG, CSV, XML, and EVTX
* Log Parser Lizard
  * A built-in Microsoft Log Parser 2.2
  * User-friendly GUI with options to extract data from various types of logs

## Microsoft Log Parser 2.2

![Microsoft Log Parser 2.2](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Microsoft%20Log%20Parser%202.2.png)

* Can investigate Windows event logs from files or from the Event Viewer
* Supports many log types, including IIS, CSV, XML, and EVT

## Log Parser Lizard

![Log Parser Lizard](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Log%20Parser%20Lizard.png)

* The top pane is used for queries, and the bottom pane displays the results.
* Charts can be used to discover trends in the logs.

## Manual Log Review Limitations

* Aggregate vs. distinct logs
* Search through millions of logs
* Hard to see the big picture

# Linux Logs

## Linux Log Basics

* Logs are different in CentOS/RedHat and Ubuntu/Debian.
* Almost all log files are in the /var/log directory.
* To view or access the log files, you must have root permission.

## Linux Log File Contents

* /var/log/messages  -  Global system messages
* /var/log/kern.log  -  Data logged by the kernel
* /var/log/secure & /var/log/auth.log  -  Authentication and authorization privileges
* /var/log/cron  -  Active cron job data
* /var/log/dpkg.log & /var/log/yum.log  -  Logs data when a package is installed or removed
* /var/log/boot.log  -  Boot message data

## Linux Log Commands

* head  -  Reads the first 10 lines of a file
* tail  -  Reads the last 10 lines of a file
* more  -  Basic terminal paging program that displays contents page by page
* less  -  Like the more command but with search options
* grep  -  Searches for specific strings in files
* awk  -  Text processing program for better log viewing

# Statistical Analysis

## Introduction to Statistical Analysis

* Some events will not be noticed if they occur only once.
* When a malicious event occurs only once, it may appear to be a legitimate action.
* When malicious events occur in large volumes, it is much easier to detect them.
* Example: A user who sent 1,000 email messages in one week sends 10,000 more email messages.

## Frequency & Baseline

* Frequency
  * A spike in data over time may be considered abnormal behavior.
  * Data can be monitored by hour, week, month, and year.
* Baseline
  * Sets a standard for normal behavior for the purpose of comparison
  * Baseline example: The number of su commands used per hour each day

## Anomaly Detection

* Detecting events that did not previously occur in the
system
* Determining normal operations of users every hour to establish a baseline
* Using proprietary systems that offer user behavior analytics (UBA) to monitor unusual events
* Anomaly detection can trigger false positive alerts.

# Log Attacks

## Why Attack Logs?

* Attackers do not want to get caught.
* Removing evidence from the target is crucial to remaining anonymous.
* Information in logs about passwords, hosts, and users can be used during an attack.

## What to Attack

* The host in which logs are generated
* Transmitted logs 
* Agents that collect logs
* The database in which logs are stored
* Log attacks are aimed at disrupting a service or changing, deleting, and viewing log data.

## Windows Log Attacks

* Deleting Logs Using the Event Viewer
  * Not useful, since logs are generated when logs are deleted
  * SIEM monitors this type of event.
* Deleting Files from %system32%\winevt\logs
  * Requires high-level privileges
  * To execute this, the Event Log service must be disabled.
  * Doesn’t delete all recent logs

## Linux Log Attacks

* Unlike Windows, manipulating log files is easy in Linux.
* You must have sudo permission to modify logs.
* The following command modifies a log in a UNIX-like system: sudo nano /var/log/messages