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

* Some of the files contain a hard drive.
* Load the drive in VirtualBox and turn on the machine.

<details><summary>Answer</summary>
  <pre>
  When starting the VM, it will request a password for BitLocker. 
  </pre>
</details>

## Step 3

* Did you succeed in logging in to the machine?
* Where would you find the credentials needed to log in?
* Tip: Try to extract the credentials using the bulk_extractor tool.

<details><summary>Answer</summary>
  <pre>
  The given drive is encrypted using BitLocker. To investigate the machine, the forensics researcher should obtain a key to decrypt it.
The key may exist in the provided memory dump. The person who holds the information about the password, may use it several times while the machine is turned on.
The correct tool to use is the bulk-extractor.
1 – Copy memdump.mem to your Kali Linux machine.
2 – Run the following command: bulk_extractor memdump.mem -o dfir
Change the directory to the extracted directory: cd DFIR
Investigate the files extracted until you find the following information: cat url.txt and discover that the password is: "zaq1zaq1zaq1zaq1"
  </pre>
</details>

## Step 4

* Using the extracted credentials, unlock the OS and boot the machine.
* Which password would you use to log in with the Hacker’s account?

<details><summary>Answer</summary>
  <pre>
  As shown in the previous step, the Bitlocker password is: zaq1zaq1zaq1zaq1
After a researcher discovers the password, they should try to unlock the Windows machine using that password.
If you try the password again to log in with the user, you will notice that the user's password is the same as BitLocker's.
  </pre>
</details>

## Step 5

* Something was removed from the machine.
* Look at the Windows desktop for clues, such as what may have been previously installed and no longer exists.

<details><summary>Answer</summary>
  <pre>
  As can be seen in the Windows 10 OS desktop, a VirtualBox is installed, but it doesn’t contain any virtual machines:
When looking at the installed machines, you can see that the folder is empty and does not contain any virtual machines as well.
This looks suspicious and perhaps points to the conclusion that the machine was deleted.
  </pre>
</details>

## Step 6

* Use the Autopsy tool to look for deleted files (download to the VM if needed).
* Where might you find problematic files?
* Try to find such files that look suspicious, and recover them.

<details><summary>Answer</summary>
  <pre>
  Use Autopsy to recover missing files. Download and install it from: https://www.autopsy.com
Enter the website and click Download.
Choose the 64-bit version.
After the file is downloaded, run and install it.
At this point, if you run Autopsy in this environment, the operation will fail, since the hard drive is encrypted using BitLocker.
To successfully recover files, BitLocker should be disabled by right-clicking the C drive, selecting Manage BitLocker, and selecting Turn off BitLocker.
Wait for the decryption process to end. 
Then run Autopsy and click New Case.
Specify a case name, and for Base Directory, enter C:\, and click Next.
Specify a case number, and your details, and click Finish.
In the window that appears, select Local Disk, and click Next.
Click Select Disk, choose the local disk, and click OK.
In the Data Source window, click Next.
In the next window, make sure that all the options are selected (because you will need to recover files from the system no matter what types they are).
Click Next and wait until the process ends. Then click Finish.
After you click Finish, Autopsy will run an analysis of the hard drive, which may take some time.
When the analysis ends, Autopsy's menu will suggest parsed information discovered on the disk.

Useful information can be found anywhere, but there are a few guidelines that may shorten the search process.
1. Due to the fact that the hacker used BitLocker, he/she may have used additional encryption on their own files. A researcher can search for additional encrypted files in the system, but this method will not yield any results in this exercise.
2. Due to the fact that people usually connect to a certain website that may save cookies for future connection, a researcher may use one of those cookies if they are valid. This method will take a lot of time, without any guaranty of success.
3. A researcher may find useful information in the deleted file. This method can take a lot of time, due to the fact that there are many files, and the target to search for is unknown.
However, some clues may be found based on the browsing history.
Enter the web history to discover some information.
As shown in the web downloads, there was a file named NOYB.zip that was downloaded from IP address 192.168.0.105:1337
This looks suspicious, and the researcher should recover the file.
In addition, if you look at the history, you will notice that the file named NOYB.zip also exists in Dropbox and a Google drive link:
Dropbox: https://www.dropbox.com/s/yb6fbvdcj1l08lg/NOYB.zip?d=0
Google Drive: https://drive.google.com/file/d/1Q0To_D8nDyCUGJyanIHxQzlO4zUnNesn/view
At this point, a researcher may enter Dropbox, and see that the file isn’t there anymore.
However, it can be seen that the NOYB.zip file was uploaded to the location of the Google Drive link.
Download the file, and note that if you try to recover the file in Autopsy, you will not be able to due to its size.
Go to file types and search for the file by extension.
Select Archives and search for NOYB.
As can be seen, the file does not exist there
  </pre>
</details>

## Step 7

* Which file did you recover?
* What type of file is it, and what type of data does it contain?
* Extract the data.

<details><summary>Answer</summary>
  <pre>
  As the extension of the recovered file suggests, this is a .zip file that can be opened via the default Windows zip extractor.
The .zip file contains additional VirtualBox machines that can be imported.
Extract the files to your desktop using drag and drop from the .zip file to your host.
  </pre>
</details>

## Step 8

* Which program can be used to open the data?
* Open the data.

<details><summary>Answer</summary>
  <pre>
  Since this is an OVA file, we should try running it using VirtualBox.
Import the OVA machine to VirtualBox.
Run the machine.
As can be seen on the desktop, there is an encrypted file without an extension.
  </pre>
</details>

## Step 9

* After opening the files in the relevant program, you will find a file within them.
* What type of file is it?
* Tip: Install any tool that can help you find out the type of file.

<details><summary>Answer</summary>
  <pre>
  To open the file, you will need to know the file type, using one of several techniques:
You can run a Brute-Force for well-known file types – This method will take a long time, without any guaranty that the file type will be found.
Another technique is to use an online analysis tool, but the investigation is classified and an online tool may compromise investigation details.
Another way is to examine the file's hex signature using the HxD tool. Open HxD and drag and drop the "Totally not a secret note" file into it.
By examining the first four bytes of the file, you can see that they are: 50 4B 03 04
To check the signature, students should find a list of well-known file signatures via Google search. For the purpose of this lab, they can use: https://en.wikipedia.org/wiki/List_of_file_signatures
Search for the relevant signature.
The discovered file type is zip
  </pre>
</details>

## Step 10

* After finding out the type of file, rename it accordingly, and try to open it.
* Did you succeed?

<details><summary>Answer</summary>
  <pre>
  Edit the file's name and add the extension .zip.
Right-click and select Rename.
Add the .zip extension.
By opening the file in the Windows zip extractor, you can see that the file is encrypted and requests a password.
  </pre>
</details>

## Step 11

* Search the system for a potential password.
* Tip: Think of locations that may include the password in a log.

<details><summary>Answer</summary>
  <pre>
  A potential password can be anywhere in the investigated system. One possible way of discovering it, is to choose a Brute-Force technique to find it. Although this method does not require system investigation, it may take too much time.
Another technique is to search the system for files that contain the word "pass" or "password" (maybe the hacker forgot to eliminate such a file that will help us investigate the system).
In addition, as discovered before in the memory dump, the user searched for a specific password to check if it is safe. That means that the researcher may find information in the browser history.
To view the browser's history, run the BrowsingHistoryView tool.
By examining the results, you can see there is a search that contains a password phrase, and the password is H4ck3r13371337
  </pre>
</details>

## Step 12

* Use the password you discovered to open the encrypted file.
* What did you find in it?

<details><summary>Answer</summary>
  <pre>
  Double-click the zip file.
Double-click the file, and enter the discovered password.
The secret note will appear.
  </pre>
</details>