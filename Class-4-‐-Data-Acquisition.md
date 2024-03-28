# Data Acquisition

## State Capture

* To conduct a proper investigation, you must preserve the affected state.
* A capture enables understanding a threat and investigating it at the same time.
* A state capture assists in recording and preserving evidence.

## Capturable Evidence

* Hard Disk Drive (HDD) or Solid-State Drive (SSD)
  * The hard drive may contain file and log evidence.
* Memory
  * The memory is full of evidence of running processes.
* Capturing network traffic does not constitute preservation of evidence.

## Image Capture Pros & Cons

* Advantages
  * Provides an exact copy of the evidence
  * Used as a backup for the evidence
  * Artifacts can be extracted from the capture.
  * Allows creation of a static capture of the memory
  * All file details can be viewed in tables.

* Disadvantages
  * Sometimes, only a partial capture is possible.
  * Takes time to create a state capture
  * If the evidence was encrypted at the time of the capture, the resulting image will also be encrypted.
  * Memory cannot be inspected for changes.
  * Not the typical way to inspect data on a computer

## Acquisition Recommendations

1. Memory captures are better if the user is logged on.
2. Use sterilized media for acquisition.
3. Complete memory acquisition before drive acquisition.
4. System interaction should be minimal.
5. Choose the right capture format.
6. Some capture tools are more efficient than others.
7. Always capture to an external source.
8. Document the capture properly.

# Drive Capture

## Drive Sectors & Partitions

![Drive Sectors & Partitions](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Drive%20Sectors%20%26%20Partitions.png)

* Each drive is divided into sectors.
* Although some sectors may not be allocated, they can still include data.
* A partition is a logical, not physical, entity containing multiple sectors.

## Partial & Full Clone

* Full Clone
  * A full clone is the closest option to having the actual drive, but only some of the data on a drive is useful for forensics.
* Logical Image
  * A logical image narrows the search field.
  * Some evidence may be spread across multiple partitions.
* Capturing the state of an HDD or SSD is known as cloning.

## Capture Tools

* dd
* Clonezilla
* FTK Imager
* Acronis
* Falcon

## Capture Formats

* RAW
* ISO
* EWF
* dd
*The capture format is based on the media from which it is captured.

## The dd Tool

* A Linux CLI tool used to fully clone drives and partitions
* Typically used via a live media drive

## The dd Command

```
root@kali:~# dd if=/dev/sda of=/dev/sdb
root@kali:~# dd if=/dev/sda of=/dev/sdb bs=4096 conv=sync,noerror
```

* dd: data duplicator
* if: the source disk
* of: the target disk where the piped data is written
* bs and conv determine how data is copied.

## Capture from Live Media

![Capture from Live Media](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Capture%20from%20Live%20Media.png)

* Cloning is typically done through external media.
* This prevents accidental changes to the drive.
* It is also important to save the clone to an external drive.

# Advanced Capture Tools

## Clonezilla

![Clonezilla](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Clonezilla.png)

* Clonezilla is a live Linux distribution dedicated to cloning drives.
* Clonezilla uses its own format to save images.
* It can clone more than 40 computers at the same time.

## Clonezilla Capture Modes

![Clonezilla Capture Modes](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Clonezilla%20Capture%20Modes.png)

* Device-image: This option creates an image capture from an actual drive.
* Device-device: This option clones an entire drive or partition to another drive or partition.
* Remote-source: One of Clonezilla’s most important features is that it can clone over the network.

## FTK Imager

![FTK Imager](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/FTK%20Imager.png)

* FTK Imager is part of the Forensic Toolkit suite of tools.
* The tool can be installed on the OS or executed from live media.
* Although FTK is commercial, the imaging software is free.

## Cloning a Drive with FTK

![Cloning a Drive with FTK](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Cloning%20a%20Drive%20with%20FTK.png)

* In FTK Imager, the capture is done through an interactive wizard.
* The wizard prompts the user to choose the drive or partition to clone and the format.
* Typically, the raw (dd) format is used, and the image is fragmented.

## Forensic Image Formats

* E01
  * Provides compression per file checksum and password protection
* AFF
  * Stores the imaged disk as compressed segments for better saving and metadata of the image
* Unlike non-forensic images, forensic images provide additional features that do not alter content on the drive.

# Evidence Inspection

## Image Investigation

* The traditional way to investigate an image is to open it in a dedicated software tool.
* An alternative method is to create a VM based on the image.
* If a drive is encrypted, the preferred method of investigation is to create a VM based on the image.

## Autopsy

![Autopsy](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Autopsy.png)

* Autopsy uses forensic tools from The Sleuth Kit.
* Each case to be examined in Autopsy is created separately.
* A case can include multiple captures.

## Autopsy Features

![Autopsy Features](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Autopsy%20Features.png)

* Autopsy includes many tools to enhance the analysis of captured images.
* These tools include hash lookup, file carving, metadata extraction, and others.
* The tools can extract important data and index data for faster queries.

## OSFMount

![OSFMount](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/OSFMount.png)

* OSFMount allows you to mount local dd image files in Windows.
* It reads the disk partition bit for bit.
* By default, image files are mounted as read-only.
* OSFMount supports disks that are mounted in RAM.

## Preservation

* A critical part of any cyber investigation is the isolation and preservation of digital evidence in its original state.
* Preservation of evidence helps both the investigation and the legal process that may follow.

## Hashing 

* Hashing can verify file integrity.
* Hashing both the capture source and the captured image can prove a file’s authenticity.
* In a criminal investigation, hashes can be used in a court of law to provide evidence of integrity.

# Virtual Drives

## Physical vs. Virtual Drives

* Physical
  * Contains RAW data
  * No format, only bytes
  * The drive has a constant size.
  * A single unit of data
  * A device with mechanical components

* Virtual
  * Contains RAW + VM data
  * Different formats for different vendors
  * Space can be dynamically allocated.
  * Can be split across files
  * A file within the file system

## Virtual Drive Formats

* VHD
* VMDK
* VDI
* VHDX

## Image Splitting

* Virtualization software may split a drive into multiple files.
* To perform an investigation, you will need all the files.
* Splitting is done to increase read and write speeds.

## Format Conversion

![Format Conversion](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Format%20Conversion.png)

* You can convert virtual drives from one format to another.
* qemu-img is used for this purpose.
* qemu-img supports many formats and versions.

# Memory Dumping

## Decision Tree

![Decision Tree](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Decision%20Tree.png)

* Memory extraction is dependent on the system type.
* Memory dumping is different for bare-metal and virtual systems.
* For bare-metal, the acquisition depends on whether the system is on or off.

## Memory Dumping Tools

* MWMT
* FastDump
* FTK Imager
* WinPmem
* The primary difference among memory-capturing tools is the formats they support.

## Commercial Tools

![Commercial Tools](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Commercial%20Tools.png)

* Not many memory acquisition tools exist in the market.
* You can use PCI devices, but there are not many for memory capturing, and they are expensive. 

## Memory Dump Formats

* RAW
* Crash Dump
* Hibernation
* EWF
* AFF4

## Dumping Memory in FTK Imager

![Dumping Memory in FTK Imager](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Dumping%20Memory%20in%20FTK%20Imager.png)

* Use tools like FTK Imager and DumpIt to capture memory in a non-virtual system.
* The main benefit of FTK Imager is that it can capture the page file.
* Capture memory using FTK Imager via the Memory Capture icon in the menu at the top.

## Volatility

* Volatility is a popular framework used for memory analysis and investigation.
* It includes various Python-based tools for memory artifact extraction.
* Google’s Rekall rivals Volatility but currently is not as popular.

# Virtual Memory Dumping

## Virtual vs. Physical Memory

* Physical
  * Contains RAW data
  * No format, only bytes
  * The memory has a constant size
  * Requires tools for capture
  * A device with mechanical components

* Virtual
  * Contains RAW and VM data
  * Different formats for different vendors
  * The memory can be dynamically allocated.
  * Can be captured by a hypervisor
  * An allocated area within the memory

## VMware Memory

![VMware Memory](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/VMware%20Memory.png)

* VMware automatically creates a memory dump whenever a snapshot is taken.
* Memory files typically will be in .vmem, .vmsn, and .vmss formats.
* The .vmem files contain both the memory schema and metadata.

## Memory Capture in VirtualBox

![Memory Capture in VirtualBox](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Memory%20Capture%20in%20VirtualBox.png)

* VirtualBox memory acquisition is more technical than other memory acquisitions.
* VirtualBox starts the VM in debug mode.
* The memory is captured in the debug console.

# Memory in Other Locations

## Crash Dumps

![Crash Dumps](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Crash%20Dumps.png)

* When the Windows operating system crashes, it creates a memory dump.
* The size of the memory dump can be defined in the system settings.
* When the computer recovers, a memory.dmp file will appear in the %systemroot% directory.

## Hibernation

![Hibernation](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Hibernation.png)

* Windows hibernation files are compressed memory files.
* Use Volatility’s imagecopy tool to convert hibernation files.
* Hibernation files are classified as system files and are hidden by default.

## Windows Page Files

![Windows Page Files](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Windows%20Page%20Files.png)

* Page files store data when the RAM is low on space.
* Although page files may contain useful data, they are not memory files.
* A page file is often investigated by extracting strings.