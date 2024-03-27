# SOC Operation & Lifecycle

## SOC Relationship with IR

* SOC team isn’t responsible for incident handling.
* During an incident, SOC detects the event and notifies the IR team.

## Coordination: Who do we talk to?

* Management
  * Establishes response policy, budget, and staffing
* Information Assurance
  * Ensures security controls and policy enforcement
* IT Support
  * IT technical experts
* Legal Support
  * Ensures legal & policy compliance
* Public Affairs
  * Diplomatic communication with the public
* Human Resources
  * Insider threat situations, employees who violate policies
* BCP / DR
  * Works closely and in parallel with IRT
* Physical Security
  * Organization-wide drills regarding facilities

## SOC Model Criteria

1. 24x7x365 availability required?
2. Employee morale
3. Cost
4. Expertise
5. Turnover & burnout
6. Decision points
7. Private information & NDA
8. Investment planning
9. Tooling & correlation
10. Training, practice, and exercises

# Identification & Scoping

## Importance of Methodology

* Methodology
  * A predefined method of performing an action.
* Procedures
  * Guidelines and instructions.
* Incident Uniqueness
  * Every incident is unique, and procedures may not cover every possibility.

## Preparation for Attack Scenarios

* Estimate and prepare to address attack scenarios.
* Enumerate different attack scenarios.
* Test methodology.
* Develop procedures.
* Unknown Scenarios
  * We can’t know everything, so experience is always very important!

## Attack Scenarios

* External Media
  * Information obtained via USB or external drive
* Attrition
  * Defenses are gradually worn down, brute-force attack
* Web
  * Cross-site scripting
* Email
  * Phishing
* Impersonation
  * Man-in-the-Middle, social engineering
* Improper Usage
  * Violation of acceptable usage policy, disciplinary action by HR
* Loss / Theft
  * Stolen laptop or mobile device
* Espionage
  * Hired employees may be selling company secrets

## Incident Detection

* Automation & Orchestration
  * Obtaining a timeline from host and network-based tools.
* Precursor
  * Information that indicates an attack may be imminent.
* Indicators
  * Pointers to an incident that may be underway.

## Undetected Incidents

* Undetected Incidents
  * Not all incidents are obvious or detected.
* Vigilance
  * Notice anything out of the ordinary? Do we have the right tools to discover an incident?
* Log & Artifact Retention
  * Long log retention and 3rd party experts.

## Incident Analysis & Priority

* Incident Analysis
  * Gather information, determine the incident’s scope of impact, produce an initial report.
* Prioritize Incidents
  * Prioritize by function, information sensitivity, and difficulty of recovery.
* Prioritizing Practice: Determine which incident should be handled first.

# Containment

* Containment
  * The process of endeavoring to stop the spread of a cyber intrusion.
* Scope & Strategy
  * The scope of the intrusion must be evaluated to apply an effective strategy.

## Containment Strategies

* Blocklist/Allowlist Filtering  -  Block or allow a specific IP address range for network access.
* Segmentation  -  Isolate infected networks from uninfected networks (less granular than blacklist/whitelist).
* Indicators of Compromise (IoC)  -  Use and implement patterns of known attacks to prevent attack propagation (e.g. IPS).
* Black Holing Shunt  -  DDoS traffic from a malicious network is dropped.
* Email Filtering  -  Email filter controls updated with signatures/IoCs of phishing emails.
* Host Isolation  -  Disconnect an infected system from the 

## Should We Sit and Wait?

* Delaying containment is not recommended.
* Be proactive and apply a containment strategy.
* Deception systems help containment and intelligence gathering.
* Apply containment as quickly as possible.

# Intelligence Gathering

* Threat Information
  * Information that helps understand how an attacker operates to improve protection.
* Threat Intelligence
  * Threat information that is processed and analyzed to devise more effective security measures.
* Threat intelligence is based on threat information and translates it into effective action.

## Threat Information

* Precursors  -  Point to a possible attack – vendor advisories, detection of vulnerability scanner, and recon attempts.
* Indicators  -  Point to a probable attack – malicious files reported in logs.
* Tactics, Techniques, Procedures (TTPs)  -  How an intruder attacks - specific tools, vulnerabilities, botnets, etc.
* Security Alerts  -  Typically sent by logs or SIEM.
* Indicators-of-Compromise (IoC)  -  Evidence of a specific attack.
* Protection Profiles  -  Systems must work with anti-virus apps, patches, and security upgrades.

## Threat Intelligence

* Cybersecurity is a team effort.
* Information and threat intelligence must be shared.
* Knowledge must be shared.
* Information sharing and analysis organizations (ISAO) should be consulted.

## Threat Intelligence Process

* Threat Information
  * Precursors, IoC, TTPs
* Team Review
  * Teams review threat information
* Synthesize & Report
  * Turn information into action
* Threat Intelligence
  * Distributed to and produced by ISAO

## Threat Hunting

* Know your system.
* Know your enemy.
* Proactively search for system IoCs.
* Review logs and other data for evidence and IoCs.
* Share information.

## Threat Hunting Process

* Knowledge
  * Know your system, and your enemy
* Search
  * Proactively seek evidence and IoCs
* Review
  * Review logs and data for IoCs
* Report
  * Summarize findings
* Sharing
  * Share threat information with the team

## Deception Systems

* Moving Target Defense
  * Diverts attacker resources to decoy systems.
* Intelligence Gathering
  * Enables gathering of TTPs.
* Although significant investment and training is required, the defensive yield will be worth it.

# Eradication

* Eradication involves total removal of an intruder.
* First comes evidence gathering and containment.
* Examples: malware destruction, image recovery.

# Chain-of-Custody

* Chain-of-Custody (CoC)
  * Critical process.
  * Document actions pertaining to forensic evidence.
* CoC Process
  * The process is employed in any field in which forensic evidence must be presented in a court of law.
* Any action that involves forensic evidence must be documented, or the bad guys will not be punished.

## CoC Process

* Acquisition
  * Acquire forensic evidence
* CoC Form
  * Bag and tag it!
* Evidence Locker
  * Evidence belongs in a safe!
* Check In / Out
  * Who, What, Where, When, Why, How (5W1H)

## CoC – The ‘Ws’ and ‘H’ of 5W1H

* CoC Form Updates
  * You must update CoC documentation with detailed information that must be 100% accurate!

* Why?  -  Why was the evidence accessed? (Example: to make a copy)
* Where?  -  What is the location at which the evidence was accessed?
* What?  -  What evidence was accessed? (Example: disk image)
* When?  -  When was the evidence accessed?
* Who?  -  Who handled the evidence?
* How?  -  Method or procedure used to handle the evidence. (Example:diskimageprocedure)

## NIST Sample Chain of Custody Form

![NIST Sample Chain of Custody Form](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/NIST%20Sample%20Chain%20of%20Custody%20Form.png)

* Your 5W1H and procedure should be documented in the form.

## CoC Form Completion Example

* What?
  * Procedure for imaging a disk taken from the safe.
* Who?
  * Name and title (Chief Investigator, Bob T.)
* Where?
  * 10 Incident Response Way, Hackville, 01010
* When?
  * Date and time (beware of time zones!)
* Why? / How?
  * Analysis (why), Specific procedure (how)

## The Procedure in CoC is Crucial

* Forensics experts are careful about details.
* It is important to acquire evidence prior to eradicating a malicious agent.
* Other professionals must be informed of what was done to the evidence via the CoC form.