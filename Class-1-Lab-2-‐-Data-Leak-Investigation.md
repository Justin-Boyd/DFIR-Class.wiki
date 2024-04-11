# Task

A data leak occurred in your organization. The CEO gave you a formatted flash drive that was found lying around and said it was suspected of having been used to leak sensitive documents. The CEO asks you to find the original leaked files and the owner of the drive.

Recover the data from the drive and find the drive’s owner.

The “Evidence” folder contains the image that was leaked and a raw copy of the flash drive. Recover the leaked image, analyze the metadata of the image to see if it matches the leaked file, and get the owner’s information.

## Step 1

* Make sure Windows VM is running.

## Step 2

* Drag all the provided files to the machine and extract all the compressed files.

[Evidence.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940007/Evidence.zip)
[exiftool-11.81.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940008/exiftool-11.81.zip)
[hashmyfiles-x64.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940009/hashmyfiles-x64.zip)
[testdisk-7.2-WIP.win.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940010/testdisk-7.2-WIP.win.zip)

```
Make sure the provided files were copied to the machine.
Right-click the compressed Evidence folder and select Extract All.
Click Extract.
Right-click the compressed testdisk-7.2-WIP.win file and select Extract All.
Click Extract.
The extracted folder will pop up on the screen.
In the desktop, right-click the compressed hashmyfiles-x64 file, and select Extract All.
Click Extract.
In the Desktop, right-click the “exiftool-11.81” compressed file and select Extract All.
Click Extract.
The extracted folder will pop up on the screen.
```

## Step 3

* Extract the data from the raw drive image file

```
Navigate to the testdisk-7.2-WIP directory and run the qphotorec_win file.
In the User Account Control window, click Yes.
The GUI version of PhotoRec will open.
Choose the Add a raw disk image option in the media selection field.
Choose the raw image located in the Desktop\Evidence folder.
Make sure Whole: Extract files from whole partition is selected.
Click Browse to set a destination for the extracted files.
Select the Evidence folder located on the desktop, and click Select Folder.
Make sure the configuration is correct and click Search.
Wait for the process to end, and then open the destination folder to see the recovered images.
Open the recup_dir.1 folder.
```

## Step 4

* Compare the hash of the leaked file and the suspected files to verify they are the same.

```
From the extracted hashmyfiles-x64 folder, run the HashMyFiles application.
In the menu bar click File and select Add Files.
Open the leaked file in the Evidence folder. 
Add more files by clicking the File menu, and selecting Add Files.
Navigate to the recup_dir.1 folder and load the files.
Compare the hashes of the files and note that they are identical, which means they were not tampered with.
```

## Step 5

* Try to find any data that can lead to the owner of the drive.

```
Move the file from the extracted exiftool-11.81 folder to the Desktop\Evidence\recup_dir.1 folder that contains the recovered files.
Change the name of the file to not include (-k). Then right-click the file, and select Rename.
Click in the navigation field, type cmd, and press Enter to open a command prompt from within the folder.
Run exiftool f0011328.jpg to display metadata info.
Note that personal images in the recovered drive include metadata about the owner.
Finding that data will reveal details about who created the file, its timestamp, and more.
```

## Step 6

* Who is the owner of the drive?

```
The owner is: Joe’s iPhone 
```