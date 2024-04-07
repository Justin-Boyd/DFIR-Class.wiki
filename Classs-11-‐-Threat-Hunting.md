# Threat Hunting & Intelligence

## Threat Hunting

* Threat hunting is a proactive approach to handling cyberattacks.
* Its aim is to protect an organization from covert cyberthreats.
* It typically is performed by Tier 3 SOC personnel.
* The average breach can go undetected for more than six months.

## Threat Intelligence

* Threat intelligence is based on learning from other’s mistakes.
* Forensic researchers can learn about new exploitation techniques from public sources.
* Threat intelligence involves much more than simply reading an article about a breach.

## Threat Hunting vs. Threat Intelligence

* Threat intelligence involves obtaining threat-related information from various sources.
  * The technique is used to improve the level of security in an organization.
* Threat hunting involves the discovery of seemingly undetectable breaches.
  * The process investigates anomalies and suspicious activity.
* Threat hunting includes forensics, log parsing, and research.

## Hunting for Threats via CVEs

![Hunting for Threats via CVEs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Hunting%20for%20Threats%20via%20CVEs.png)

* As part of threat hunting, a researcher may look for well-known CVEs.
* A potential attack vector for a computer may be a documented CVE.
* Search engines for CVEs include [https://cve.mitre.org/](https://cve.mitre.org/)

## Tracking Breaches

* Tracking CVEs is often not enough.
* More information must be gathered online.
* By sharing information about breach IOCs, a researcher can easily find potential attack vectors.
* The vectors can be used to compromise a network.

## Indicators of Compromise

* An important part of dealing with a threat is obtaining IOCs.
* IOCs help determine if an organization was harmed by a threat that was implemented.
* IOCs can also be used to distinguish false positives.

# Threat Exchange

## Known Threat Exchanges

* IBM X-Force
* AlienVault OTX
* CrowdStrike
* Facebook

## AlienVault Open Threat Exchange

![AlienVault Open Threat Exchange](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/AlienVault%20Open%20Threat%20Exchange.png)

* Different threat exchange platforms exists in the market.
* Their aim is to share information about newly discovered threats.
* AlienVault OTX is an example of a platform that shares information regarding threats: [https://otx.alienvault.com](https://otx.alienvault.com)

## AlienVault OTX IOCs

![AlienVault OTX IOCs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/AlienVault%20OTX%20IOCs.png)

* AlienVault OTX provides a list of discovered IOCs.
* It also offers a way to search for IOCs.

## Threat Hunting Cycles

![Threat Hunting Cycles](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Threat%20Hunting%20Cycles.png)

* Threat hunting is often divided into separate categories.
* The hunt in each category will include different targets.
* A hunt cycle can be created to change the focus of the threat hunting process periodically.

# Malware Forensics

## Malware

* Many types of malware have been developed.
* Each type behaves differently.
* Malware activity can be discovered by analyzing the behavior of a computer.

## Suspicious Behavior

* Increased Traffic
* Accessed File Types
* Service Inspection
* Domain Identification
* Persistence

## Identifying Suspicious Behavior

* To identify malware activity, you must monitor suspicious system behavior continuously.
* You can use several tools to monitor such behavior, including Wireshark and PowerShell.

## Zeek

* Zeek is a framework used to parse, normalize, and correlate logs.
* It focuses on extracting security-related information from logs to detect anomalies.
* Zeek was previously known as Bro.
* Zeek can read PCAP files and extract useful security-related fields from them.

## Zeek Logs

![Zeek Logs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Zeek%20Logs.png)

* Zeek can monitor traffic on its own or investigate PCAP files.
* Zeek outputs log files in a structured format with predefined names.
* Zeek can also be used online to parse small PCAP files.

## Persistence

* Malware may use persistence techniques to preserve a foothold in a compromised computer.
* Persistence techniques may also constitute IOCs.
* Although many persistence techniques exist, malware developers typically stick to just a few.
* Since persistence is performed using high-level privileges, many types of malware launch privilege escalation attacks.

## Common Hiding Mechanisms

* Many hiding techniques are detailed at: [https://attack.mitre.org/tactics/TA0003/](https://attack.mitre.org/tactics/TA0003/)
* Registry Keys  -  Regedit can be used to hide and launch programs automatically.
* Scheduled Tasks  -  A task can be scheduled to run a malicious payload.
* Services  -  A malware service can be added to the system.
* Startup Folder  -  Malware can be hidden in a startup folder.
* AppCert DLLs  -  DLLs that run in every process can be infected.
* Bootkit  -  MBR can be manipulated to load malware upon restart.

## Analysis Process

* Find  -  Find persistent malware.
* Analye  -  Analyze the file’s hash and extract IOCs.
* Others?  -  Check if other machines are infected.
* Anomaly  -  Find anomalies, such as suspicious IPs.
* Conclusion  -  Should you continue to investigate the incident or not?

## Hiding from Analysis

* Many malware developers use well-known techniques for persistence.
* Some persistence methods are very difficult to monitor
* For example, advanced malware can use process hollowing as a hiding technique.

## Process Hollowing

* Main  -  Open the main process in suspend mode.
* Copy  -  Open a malware and copy its contents.
* Paste  -  Paste the copied contents to the process’s memory.
* Run  -  Run the hollowed process with the new content.

## Process Hollowing Video

[![Process Hollowing Video](http://img.youtube.com/vi/5IyGiEajltM/0.jpg)](https://www.youtube.com/watch?v=5IyGiEajltM)