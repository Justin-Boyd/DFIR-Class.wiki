# PowerForensics

* A PowerShell forensics framework
* Works with FAT and NTFS
* Can be launched from live systems
* Depends mostly on master file table (MFT)

## PowerForensics Installation

![PowerForensics Installation](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/PowerForensics%20Installation.png)

* PowerForensics requires installation.
* PowerForensics is available in the PowerShell Gallery.
* Install the framework using: Install-Module -Name PowerForensics

## Operation Modes

* Live System
  * PowerForensics was initially developed as a forensic toolkit for live systems.
* Mounted Drive
  * PowerForensics can be used on mounted drives and non-mounted physical drives.
* Errors may occur in PowerForensics when parsing drives larger than 2 TB.

## Detecting Partitions

![Detecting Partitions](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Detecting%20Partitions.png)

* Analysis typically begins by identifying the partitions.
* Get-ForensicsPartitionTab le can detect partitions on a drive.
* Most images contain at least two partitions: system and boot.

## Files & Records

![Files & Records](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Files%20%26%20Records.png)

* You can use PowerForensics to view files and file information.
* It can also detect special files, such as $MFT and $Volume.

## Master File Table (MFT)

* A special file in NTFS systems that contains metadata for each stored file
* Changes dynamically when files are added or removed

## MFT Attributes

* Standard information  -  Information such as time stamps and link counts
* Attribute list  -  Location of additional attributes outside the MFT
* File name  -  Up to 255 characters
* Security descriptor  -  Who owns the file
* Data  -  Contains the data section of the file
* Object ID  -  Volume-unique ID used by link-tracking services
* Index root  -  Used to implement folders and other indexes

## PowerForensics Scripting

![PowerForensics Scripting](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/PowerForensics%20Scripting.png)

* Unlike regular browsing, PowerForensics lists files by parsing the MFT.
* It enables script-like functionality and smart searching.

## Analysis Capabilities

* Boot and Partitions
* NTFS and EXT4
* Windows Artifacts
* Windows Registry
* Application Cache

# Windows File Systems

## Boot Record Types

* MBR
  * Supports up to four partitions per storage device
  * Works only with storage devices of up to 2 TB
* GPT
  * Supports up to 16 exabytes
  * Supports up to 128 partitions

## What Is a File System?

* The method computers use to manage the storage and retrieval of data
* File systems isolate data on storage devices for easier and faster identification and access.

## FAT32 vs. NTFS

* FAT32
  * Introduced in 1977
  * Supports storage devices with up to 2 TB
  * Supports files of up to 4 GB
  * Non-recoverable
  * Cannot compress files

* NTFS
  * Introduced in 1993
  * Supports storage devices with up to 256 TB
  * Supports files of up to 256 TB
  * Recoverable
  * Can compress files without user interaction

## NTFS Specialties

* Journaling: Recording storage device activity
* Indexing: Enables quick access to files stored on devices
* Alternate Data Stream: More than one resource included in a single file

## Attributes

* NTFS uses attributes to save information regarding files.
* Attributes define data structures for raw bytes.
* Saved in files called $AttrDef

## Attribute Forensics

![Attribute Forensics](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Attribute%20Forensics.png)

* You can parse attributes in a file system using PowerForensics.
* The attributes list includes the mapping of data on the drive.

# Alternate Data Stream

## $DATA Attribute

* $DATA contains the data content of a file.
* By default, a file’s $DATA attribute is not assigned a name.
* The attribute has no minimum or maximum size limit.
* In NTFS, any file can have up to 1,024 different $DATA streams.

## What Is ADS?

* Alternate Data Stream
* Method of loading more than one data sector into a single file
* Works only with NTFS
* Typically used to hide files

## Creating ADS

![Creating ADS](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Creating%20ADS.png)

* By default, Explorer.exe can load only the default data of the file.
* Creating and loading data streams are done via CMD.
* To create an alternate stream, simply add :[stream] to a file’s name.

## ADS Execution

![ADS Execution](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/ADS%20Execution.png)

* Use the type command to read alternate data.
* You can execute data in an alternate stream.
* Execution does not depend on the main data’s type.

## ADS Identification

![ADS Identification](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/ADS%20Identification.png)

* Explorer does not display ADS, but CMD does.
* Use dir to display the contents of a folder.
* Dir /R displays the contents of a folder with an ADS (if it exists).

# ADS Forensics

## Manual MFT Extraction

* Analyzing the MFT is necessary to obtain ADS.
* MFT analysis will show sorted entries on the partition.
* A DD raw image is required, but .E01 will also work.

## MMLS

![MMLS](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/MMLS.png)

* MMLS is part of The Sleuth Kit.
* It displays the volume contents with start and end sectors.
* E01 images must be mounted first by running ewf_mount [image] [path]

## ICAT

![ICAT](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/ICAT.png)

* The second step is to extract the raw MFT from the partition.
* The ICAT tool will extract a raw and unparsed MFT.
* ICAT uses the sector’s offset and length to obtain data.

## analyzeMFT

![analyzeMFT](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/AnalyzeMFT.png)

* The final step is to parse the raw MFT to a readable file.
* Use analyzeMFT.py to parse the raw table to a CSV file.
* analyzeMFT is preinstalled in the SIFT workstation.

## ADS in PowerForensics

![ADS in PowerForensics](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/ADS%20in%20PowerForensics.png)

* PowerForensics can detect alternate streams.
* If provided with a volume, it will list all files with an ADS.
* If provided with a path, it will list all the streams of the file.

## Autopsy

![Autopsy](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Autopsy2.png)

* Autopsy is based on The Sleuth Kit.
* Autopsy automatically parses the MFT and shows ADS.
* Extract files by right-clicking and selecting Extract File(s).

# File Carving

## Deleted Files

* When a user deletes a file, it is not actually deleted.
* The file is marked as unallocated.
* The file will remain in the system until its sector is overwritten.

## File Carving

* Reassembles files from fragments when no metadata is available
* File carving can be used to recover partially overwritten files.
* Carving can sometimes detect poorly hidden files.

## Magic Numbers

* Header  -  File Type
* FF D8 FF E0 00 10 4A 46  -  jpg
* 49 46 00 01  -  jpeg
* 50 4B 03 04  -  zip, apk / jar, docx / xlsx / pptx
* 89 50 4E 47 0D 0A 1A 0A  -  png
* FF FB  -  mp3
* 43 44 30 30 31  -  ISO
* 4B 44 4D  -  VMDK

## Hex Editors

![Hex Editors](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Hex%20Editors.png)

* File headers can be viewed in any hex editor.
* Use the command xxd to instantly view the header.
* HxD is recommended for editing.

## Hiding Files

![Hiding Files](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Hiding%20Files.png)

* Most operating systems only pay attention to the first header.
* Multiple files may be hidden by concatenating hex data.
* Saving each hex section will result in a complete file.