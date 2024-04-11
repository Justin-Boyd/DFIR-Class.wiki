# Task

Answer the questions below, and explain which type of incident occurred, and how to handle it. Note that this is an exercise without precise answers, the aim of which is to promote logical thinking.

Explain and categorize each scenario below.

In each case, think of which actions should be taken to gather as much information as possible to manage the incident.

The questions require you to think "out of the box".

# Scenario A

Someone calls a security team in a large company, says he is a member of the IT department, and that he needs to connect to a specific computer to update something. A security official contacts the IT department to check if the caller is indeed an employee, and discovers that he is not. The official then reports the incident to the IR team while the caller is still on the line.

## Step 1

* What can this incident be regarded as?

```
The incident has the attributes of a Social Engineering attack.
```

## Step 2

* What steps can be taken to obtain additional information?

```
- Get the phone number of the caller, if possible, and check online if the number is known to be suspicious.
- Try to reveal more information about the caller.
- Check if the caller made other calls to other people in the company.
```

## Step 3

* What steps can be taken to handle the incident?

```
- Let the caller connect to a machine that is not connected to the network, and check what he does on the computer (Virtual Machine).
- Send the details to the police or relevant federal bureau.
- Raise the awareness level of employees.
```

# Scenario B

A company’s NOC team gets an alert that the company’s website was hacked and changed to a propaganda poster by what seems to be hacktivists.

NOC reports the incident to the IR team.

## Step 1

* What can this incident be regarded as?

```
The incident has the attributes of a Defacement attack.
```

## Step 2

* What steps can be taken to obtain additional information?

```
- Save the logs from the server and web service.
- Save the current state of the processes by capturing memory (RAM) for later investigation.
- Gather information about the IP address used to launch the attack.
```

## Step 3

* What steps can be taken to handle the incident?

```
- Shut down the server immediately (some companies will not want to do that, but it is still an option).
- Restore the website from a backup.
- Learn how the attack occurred and block the responsible service (if possible) until the service is fixed.
- Fix the vulnerability that made the attack possible.
- If it appears that the attack occurred from a privately owned IP, block it from reaching the website again for the next six months (or any other period of time you choose).
- Update the IDS, IPS, and WAF.
```

# Scenario C

Bob receives an email from his colleague, Alice, with an attachment that seems suspicious. When he asks Alice about the email, she says that she didn’t send it, and doesn’t know how her mail was used to send it. Bob and Alice contact the IR team and inform them about the incident.

## Step 1

* What can this incident be regarded as?

```
The incident can (most likely) be labeled a Trojan or Social Engineering attack.
```

## Step 2

* What steps can be taken to obtain additional information?

```
- Check if any other employee received the same mail. If yes, investigate on each machine how the mail was sent.
- Save the logs in Alice's computer and take a RAM snapshot.
- In Alice’s computer, perform a full scan using an anti-virus application.
```

## Step 3

* What steps can be taken to handle the incident?

```
- Investigate Alice's computer (check for the existence of malware).
- Study the malware (if found) and delete it. Block its IOCs (indications of compromise).
- Investigate the root cause of the attack (how Alice was involved), and if possible, block the root cause and fix the vulnerability.
- Implement employee-related security measures and raise the level of awareness.
- Install or update anti-virus products (if they are not currently installed or updated).
```