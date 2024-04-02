# Memory Analysis

* One of the most important sources of information.
* An entire area of expertise.
* Extremely useful in malware analysis.

## Memory Analysis Use Cases

* Fileless Malware
  * Some malware can run in memory without creating files in the system.
* Encrypted Systems
  * When loaded into memory, most information will be unencrypted.

## Decision Tree - Recap

![Decision Tree](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Decision%20Tree.png)

* Memory extraction is directly affected by the system’s state.
* Memory dumping is different in bare-metal and virtual systems.
* For bare-metal, the acquisition depends on whether the system is on or off.

## Dump Formats - Recap

* RAW
* Crash Dump
* Hibernation
* EWF
* AFF4

## Analysis Frameworks

* Volatility
  * A widely used framework for memory analysis and investigation.
* Rekall
  * A framework developed by Google and an alternative to Volatility.
  * Both frameworks feature similar functionality and commands.

## Six Investigation Steps

* 1 – Processes  -  Investigate rogue processes.
* 2 – DLL and Handles  -  Check DLLs used by various executables.
* 3 – Network  -  Check network activity and artifacts.
* 4 – Code Injection  -  Check for malware traces in memory.
* 5 – Rootkits  -  Check for signs of rootkits.
* 6 – Dump  -  Dump suspicious processes for in-depth analysis.

# Memory Identification

## KDBG for System Profiling

* Prior to analysis, the memory structure needs to be identified.
* Volatility uses the _KDDEBUGGER_DATA64 structure to detect the Windows version.
* Rekall uses global symbol information.

## Profile Identification

![Profile Identification](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Profile%20Identification.png)

* Detecting the correct profile is crucial for memory analysis.
* The locations of artifacts are different among OS’s.
* Volatility uses the imageinfo command.

## Memory Interaction

* Plugins
* The most common method is to analyze memory using Volatility.
* Volshell
* An advanced debug shell that interacts with memory.

## VM Metadata

![VM Metadata](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/VM%20Metadata.png)

* Memory obtained from VMs will have additional metadata.
* In a virtual block, this data is saved in a structure called DBGFCOREDESCRIPT OR...
* VMware metadata can be extracted using the vmwareinfo command.

## Image Conversion

![Image Conversion](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Image%20Conversion.png)

* Crash dumps and hibernation files cannot be read as is.
* They require conversion via the imagecopy command.

# Process Investigation

## Search Goals

* Parental Structures - Legitimate processes have identifiable parent tree structures.
* Hidden Processes - Some processes may attempt to hide their execution.
* Suspicious Details - Malicious processes will often attempt to copy the names and PIDs of legitimate processes.

## Pslist and Pstree

![Pslist and Pstree](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Pslist%20and%20Pstree.png)

* Pslist is a basic plugin used to view the process list.
* Pstree is more advanced and shows the process hierarchy as well.
* Alternatively, processes can be corelated using the PID and PPID values.
* Psxview can also be used to tell if a process is trying to hide.

## Legitimate Tree

![Legitimate Tree](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Legitimate%20Tree.png)

* Windows maintains an organized process hierarchy.
* Out-of-place processes are easily identifiable.
* For example, svchost.exe must be executed under services.exe.

## Suspicious Process Tree

![Suspicious Process Tree](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Suspicious%20Process%20Tree.png)

* In the case of Stuxnet, the malware created processes with illegitimate PPIDs.

# Network Investigation

## Network Connections

* Connscan
  * Scans for identifiable TCP connections in older versions of Windows.
* Sockets
  * Scans for all open sockets.
* Netscan can be used in more recent versions of Windows.

## Connections Lookup

![Connections Lookup](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Connections%20Lookup.png)

* If a suspicious connection is found, its IP can be looked up.
* The IP can also be correlated to a PID.

## Sockets

![Sockets](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Sockets.png)

* Sockets displays only local open ports.
* It shows both TCP and UDP ports.
* Not all ports detected by Conscan will be displayed by Sockets.
* Conscan and Sockets should be used as complementary plugins.

## URL Identification

![URL Identification](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/URL%20Identification.png)

* URLs represent network-related information not identified in memory.
* There is no available utility that can be used to scan for URLs.
* URLs can, however, be retrieved via Strings or Bulk Extractor.

# Code Injection Investigation

## DLL List

![DLL List](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/DLL%20List.png)

* In Windows, information can be obtained by inspecting DLLs.
* DLLs can indicate network activity or access to special system APIs.
* DLLs for specific processes can be viewed using Dlllist –p.
* Dlllist displays all DLLs loaded for a process in the system.

## Malfind

![Malfind](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Malfind.png)

* Volatility includes the Malfind plugin that detects possible code injection.
* Malfind detects executable sections in memory.

## Third-Party Plugins

* Volatility supports third-party plugins that can be used in more complex investigations.
* The plugins are helpful when analyzing sophisticated attacks.
* Hollowfind is a plugin used to detect process hollowing attacks.

# File & Process Dumping

## Process Dumping

![Process Dumping](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Process%20Dumping.png)

* This is an important technique in any investigation.
* Procdump allows dumping a process as an executable.
* The executable can then be further inspected and analyzed.

## DLL Dump

![DLL Dump](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/DLL%20Dump.png)

* Some DLLs loaded by processes can be dumped.
* DLLs should be dumped per process.
* A memory capture can contain thousands of DLLs.

## File Dumping

![File Dumping](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/File%20Dumping.png)

* Sometimes files are found in memory.
* Files in memory can be dumped using Dumpfiles.
* For Dumpfiles to work, the offset must first be found.
* Files loaded in memory are typically DLLs.

# System Investigation

## Environmental Variables

![Environmental Variables](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Environmental%20Variables.png)

* Environmental variables are always saved for each process, and may indicate where a process was executed from.

## Registry Keys

![Registry Keys](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Registry%20Keys.png)

* Some registry keys can be extracted from memory.
* One of the most common keys to check is winlogon.

## Command Line Data

* Cmdscan
  * Scans for a command line history buffer.
* Consoles
  * Scans for available console information.
* Consoles is not generally used in Windows.

## Additional Plugins

* evtlogs
* getsids
* iehistory
* modscan