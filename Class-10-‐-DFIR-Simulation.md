# Scenario

## Capture the Flag!

* You are investigating the computer of a hacker, because police suspect he obtained sensitive information.
* This is a Capture the Flag challenge, in which you will need to find the “flag” at the end of the investigation.

# Resources

## What do you have?

* You were given the following files, taken from the hacker’s machine that was seized by the police:
  * memdump.mem
  * pagefile.sys
  * hacker'sWindows.ova

# Investigation Tasks

* Step 1: Study the Files
  * What does each file that you received represent?
* Step 2: Loading the Drive
  * Some of the files contain a hard drive.
  * Load the drive in VirtualBox and turn on the machine.
* Step 3: Credentials
  * Try to log in to the machine.
  * If you need credentials to log in, where would you find them?
  * Tip: Try to extract the credentials using the bulk_extractor tool.
* Step 4: Unlock the OS
  * Using the extracted credentials, unlock the OS and boot the machine.
  * Which password would you use for the Hacker’s account?
* Step 5: The Detective Work Begins
  * Something was removed from the machine.
  * Look at the Windows desktop for clues, such as what may have been previously installed and no longer exists.
* Step 6: Suspicion
  * Use the Autopsy tool to look for deleted files (download to the VM if needed).
  * Where would you find problematic files?
  * Try to find files that look suspicious, and recover them.
* Step 7: Recovery
  * Which file did you recover?
  * What type of file is it, and what type of data does it contain?
  * Extract the data.
* Step 8: View the Data
  * Which program can be used to open the data?
  * Open the data.
* Step 9: File Discovery
  * After opening the files in the relevant program, you will find a file within them.
  * What type of file is it?
  * Tip: Install any tool that can help you find out the type of file.
* Step 10: Rename the File
  * After finding out the type of file, rename it accordingly, and try to open it.
  * Did you succeed?
* Step 11: Find the Password
  * Search the system for a potential password.
  * Tip: Think of locations that may include the password in a log.
* Step 12: Success!
  * Use the password you discovered to open the encrypted file.
  * What did you find in it?

# Lab - CTF - DFIR Investigation

## Step 1

* What does each file most likely represent?

<details><summary>Answer</summary>
  <pre>
  1 – memdump.mem: As the name suggests, it is probably a memory dump from a machine.
  2 – pagefile.sys: As the name suggests, this is probably the pagefile file that contains additional memory stored in the drive.
  3 – hacker'sWindows.ova: Contains a VirtualBox machine packed in OVA format.
  </pre>
</details>

## Step 2

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 3

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 4

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 5

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 6

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 7

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 8

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 9

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 10

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 11

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>

## Step 12

* 

<details><summary>Answer</summary>
  <pre>
  
  </pre>
</details>