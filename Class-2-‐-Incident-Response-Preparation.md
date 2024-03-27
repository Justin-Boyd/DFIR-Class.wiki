# Defining Assets

## Asset Definition

* Item of value related to organizational objectives
* Can be a computer or data
* Assets have interrelated characteristics such as value, criticality, and their involvement in business objectives.

## Asset Types

* Tangible assets
  * Physical items such as company vehicles, buildings, hardware, software, etc.
* Intangible assets
  * Intellectual property, patents, trademarks, etc

## Most Valuable Asset

* Employees are the most valuable assets.
* Employee skills represent 85% of a company’s asset values.

## Asset Protection

* What does secure mean in the cyber realm?
* Does cybersecurity provide 100% protection?
* Is there a single solution for all incidents?
* Is there a protection checklist for all assets?

# CIA Triad

## What Is CIA?

* Cornerstone of an organization’s security infrastructure
* Helps security practitioners with risk assessment and asset management
* Serves as a tool or guide for securing information systems

## CIA Definition

* Confidentiality
  * Ensures sensitive data is accessed only by authorized individuals
* Integrity
  * The certainty that data is trustworthy and accurate (unaltered)
* Availability
  * Guarantee of non-stop access to data

## Confidentiality Violation Scenario

* A popular website is breached. An attacker downloads the entire database, including usernames and passwords, and sells it in the darknet.
* Note: The data must not be changed, and the website is still up and running.
* This is a violation of confidentiality, because sensitive customer data was exposed to unauthorized individuals.

## Integrity Violation Scenario

* An attacker launches a successful SQL Injection attack on a financial website that changes stock values in a database for personal gain.
* This is an integrity violation based on data tampering and manipulation.

## Availability Violation Scenario

* Mirai Botnet performs DDOS attacks against large DNS providers, resulting in the inaccessibility of several high-profile websites.
* This is an availability violation because several websites were not accessible to legitimate customers.

## Additional Concepts

* Non-Repudiation
  * Provides proof of the origin and integrity of data
  * Can be achieved with digital signatures or timestamps
* Accountability
  * Tracks user activities during an incident
  * Enforced through audits

# Security Operation Center

## Management Strategies

* Top-Down Approach
  * Evaluate, manage, and execute business decisions made by high-level executives.
* Bottom-Up Approach
  * Employees share their ideas and market observations.

## SOC Responsibilities

* Responsible for the most critical IT systems in a company
* Detect, analyze, and respond to cybersecurity incidents
* Employ people with high-level skill in IT and cybersecurity

## SOC Roles

* Tier 1
* Tier 2
* Tier 3
* SOC Manager
* CISO

## Additional Roles in Case of a Breach

1. CEO
2. Public Relations
3. Board of Directors
4. System Team
5. Network Team
6. NOC
7. Help Desk
8. Outside Advisors

## RACI Table

* Responsible, Accountable, Consulted, Informed
* The table’s main purpose is project management.
* Used to assign roles and responsibilities for each incident alert

## RACI Example

![RACI Example](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/RACI%20Example.png)

* Each letter in the acronym represents a task responsibility level.

# Incident Response Plan

## SANS & NIST

* SANS
  * Private organization established in 1989
  * Offers research and education in the field of information security
* NIST
  * National Institute of Standards and Technology
  * Non-regulatory government agency that develops technology, metrics, and standards
  * Part of the U.S. Department of Commerce

## SANS Steps for Incident Response

* Preparation
  * Define critical security incidents.
  * Perform risk assessment.
  * Identify sensitive assets.
* Identification
  * Monitor IT systems and detect deviations from normal operation.
* Containment
  * Implement short-term containment and network segment isolation.
  * Shut down hacked servers.
* Eradication
  * Remove malware from infected systems.
  * Identify and fix the root cause.
* Recovery
  * Bring infected production systems back online.
* Lessons Learned
  * Prepare complete documentation of the incident.

## Ransomware Incident

* Preparation
  * Create blacklists of ransomware file extensions
  * Back up organization data.
* Identification
  * Monitor and look out for blacklisted extensions.
* Containment
  * Isolate infected workstations.
* Eradication
  * Re-image the system’s hard drive.
  * Fix vulnerabilities.
* Recovery
  * Restore the backup.
  * Search online for a decryption key and decrypt the workstation files.
* Lessons Learned
  * Create a report about the incident.

# Technical Preparation

## Preparing for an Incident

* Create a jump kit with tools to handle an event.
* Use CD-ROMs or flash drives with RO switches.
* Build an investigation VM for malware analysis.
* Work with snapshots after initializing the system.
* These steps are mandatory for ongoing incident management.

## Jump Kit Items

1. A powerful laptop
2. Packet sniffers
3. Screwdrivers, flashlights, tweezers, etc
4. USB drive with essential applications (read-only)
5. Blank media disk drive
6. Network cables
7. Network hub or tap
8. Write-blocking device(s) and hard drives

# Disaster Recovery Plan

## DRP Definition

* Outlines response strategies for unplanned events
* Helps minimize the effects of a disaster
* Earthquakes, fires, floods, cyberattacks, and others
* Determines which applications must always remain operational

## EC-Council Disaster Recovery Plan

1. Set clear recovery objectives.
2. Identify involved professionals.
3. Draft detailed network documentation.
4. Choose a data recovery technique.
5. Explicitly define an incident criteria checklist.
6. Document your entire disaster recovery procedure.
7. Regularly test your DRP.
8. Update your recovery plan continuously.

## Backup Sites

* A hot site is a backup site that’s up and running continuously and ready for immediate switchover.
* A warm site has servers and other resources for backup purposes but is not as ready for switchover as a hot site.
* A cold site, which is the cheapest option, does not always have the necessary equipment to enable the resumption of normal operation.

# GRC Compliance

## Governance Perspective

* Policies
  * Official statements that reflect the stance and direction of top-level management
* Standards
  * Acceptable level of quality
* Procedures
  * Describe each step required for specific tasks
* Guidelines
  * Recommendations or suggestions that are not necessarily mandatory

## Standards & Regulations

* GDPR
* ISO
* SOX
* HIPAA
* PCI DSS