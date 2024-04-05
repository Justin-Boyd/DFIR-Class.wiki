# Linux Live Forensics

## Linux Forensics Methods

* In Linux, everything has file representation: memory, running processes, etc.
* Dead and live analysis are similar in many aspects.
* Most Linux-based data is not binary.

## Linux Forensics Acquisition

![Linux Forensics Acquisition](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Linux%20Forensics%20Acquisition.png)

* Static binaries are used for a minimal footprint on the system.
* Binaries should be loaded from a live CD.
* In most cases, such Rescue CDs are custom made.

## Static Binaries

![Static Binaries](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Static%20Binaries.png)

* Live CDs should be mounted as RO.
* Although the binaries are static, some may rely on other binaries to work.
* Busybox is also commonly used in such cases.

## Extraction Over NC

![Extraction Over NC](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Extraction%20Over%20NC.png)

* To prevent writing to disk, data acquisition should be done over the network.
* Netcat is typically used to send and receive the data.
* On the compromised host, a static binary of nc (Netcat) is used.

# Linux Live Acquisition

## Network Data Extraction

![Network Data Extraction](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Network%20Data%20Extraction.png)

* Netstat can be used to obtain network information.
* Netstat can show open and established sockets.
* This is useful when attempting to identify backdoors.

## Process Acquisition

![Process Acquisition](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Process%20Acquisition.png)

* ps is used in Linux to acquire process information.
* However, from a forensics perspective, lsof is better.
* Lsof lists are based on the files used by processes.

## Kernel Modules

![Kernel Modules](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Kernel%20Modules.png)

* Inspecting the kernel modules may reveal malicious activity.
* Kernel modules can be hidden and require a more thorough investigation.

## File Acquisition

![File Acquisition](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/File%20Acquisition.png)

* File extraction is possible over the network using dd.
* dd can copy files and partitions byte by byte.
* Using piping and input redirection, the data can be sent over the network.

# Linux File Systems

## Different Distribution File Systems

* Ubuntu
* Debian
* Linux Mint
* Red Hat

## Extended File System

* A family of file systems that includes Ext2, Ext3, and Ext4
* Ext4 is the most common file system in Linux distributions.
* Ext4 includes many features, such as journaling, space allocation, and others.

## Other File Systems

* XFS
  * Designed to span multiple storage devices
  * Divides the file system into mapped blocks of data
* BTRFS
  * Space-efficient file system
  * Supports compression and snapshots

## File System Comparison

* XFS
  * Architecture: B+ Tree
  * Introduced: 1994
  * Max volume size: 8 Ebytes
  * Max file size: 8 Ebytes
  * Snapshots: Planned

* EXT4
  * Architecture: Hashed B Tree
  * Introduced: 2006
  * Max volume size: 1 Ebytes
  * Max file size: 16 Tbytes
  * Snapshots: No

* BTRFS
  * Architecture: Extent Based
  * Introduced: 2009
  * Max volume size: 16 Ebytes
  * Max file size: 16 Ebytes
  * Snapshots: Yes

## Multiple File Systems

![Multiple File Systems](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Multiple%20File%20Systems.png)

* At any given time, Linux hosts multiple file systems.
* Among them are tmpfs, squashfs, and others.
* The systems can be viewed using df –T.

# File System Analysis

## Image Mounting

![Image Mounting](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Image%20Mounting.png)

* Captured images can be mounted directly in Linux.
* The losetup command is used to create a loop device.
* Loop devices can be mounted the same way as other devices.

## Journaling

* Keeps track of changes not yet committed to the file system
* Journaling can be done on an entire file or just its metadata.
* Was introduced in Ext3 and improved in Ext4

## JLS and JCAT

![JLS and JCAT](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/JLS%20and%20JCAT.png)

* The Sleuth kit provides tools to inspect the journal.
* JLS lists all the blocks, while JCAT prints information of a given block.
* The block data is usually unreadable but may include file names.

## Inode Structure

![Inode Structure](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Inode%20Structure.png)

* Inodes are the Linux equivalent of MFT.
* They map files to the system without file names and include time stamps.

## Inodes

![Inodes](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Inodes%20.png)

* Inodes can be viewed using the ils and ffstat commands.
* By default, ils only displays deleted nodes.
* Inodes can be viewed more elaborately on live systems.

## File System Debugging

![File System Debugging](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/File%20System%20Debugging.png)

* Linux has a special utility to debug file systems called debugfs.
* debugfs can also be used to recover files.

# Linux Memory Forensics

## Linux Memory

* RAM
  * Linux uses RAM in a similar way to Windows.
  * RAM can be investigated using Volatility.
* SWAP
  * The Linux equivalent to page file
  * Can be a file or an entire partition
* The swapon -s command can be used to check the location of the swap.

## fmem Kernel Module

![fmem Kernel Module](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/fmem%20Kernel%20Module.png)

* One way to create a memory dump is to use the fmem kernel module.
* The kernel module creates /dev/fmem, which can be captured.
* Because the memory is dynamic, issues may arise when using dd.

## LiME

![LiME](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/LiME.png)

* A more stable tool for memory dumping is LiME.
* LiME also supports mobile devices.
* A Python utility called LiMEaide enables remote memory dumping.

## Swap Digger

![Swap Digger](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Swap%20Digger.png)

* Swap Digger is a Bash script that automates swap analysis.
* The script looks up passwords and URLs.
* Swap Digger can operate on live systems and mounted captures.

# Process Investigation

* Processes in Linux have file representations.
* Process files include metadata associated with the process.
* Processes are mapped in the /proc/ directory.
* The /proc/ directory uses tmpfs, meaning the files are saved in volatile memory.

## Proc Directory

![Proc Directory](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Proc%20Directory.png)

* Each process listed by ps or lsof is mapped in /proc/.
* Process directories are based on their PIDs.
* Each folder contains additional files required for the processes to run.

## /proc/[PID] Content

* The folder structure in /proc/ includes useful information about processes.
* /proc/PID/cmdline  -  Command-line arguments
* /proc/PID/cpu  -  Current and last CPU in which it was executed
* /proc/PID/cwd  -  Link to the current working directory
* /proc/PID/environ  -  Environment variable values
* /proc/PID/exe  -  Link to the process executable
* /proc/PID/fd  -  Directory that contains all file descriptors

## Process Investigation

![Process Investigation](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Process%20Investigation.png)

* The first step in process investigation is to understand how the process is executed.
* The required information can be found in comm and cmdline.

## Maps and Descriptors

![Maps and Descriptors](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Maps%20and%20Descriptors.png)

* Two other useful commands are maps and fd.
* The maps command lists all loaded libraries.
* The fd command lists all file descriptors.

## Extracting the Executable

![Extracting the Executable](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Extracting%20the%20Executable.png)

* The executable for each process can be extracted using a cp.
* Extraction will work even if the executable was deleted.