# Task

* In this task, you will use the Autoruns tool to identify startup software and its location

## Step 1

* Transfer the Extra Files cited in the resources section above to the Windows 10 VM and unzip them.

[AnyDesk.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940068/AnyDesk.zip)
[Autoruns.zip](https://github.com/Justin-Boyd/DFIR-Class/files/14940069/Autoruns.zip)

```
Drag the provided files to the Desktop.
Right-click the Autoruns compressed file and select Extract All.
Click Extract.
```

## Step 2

* Use Autoruns64 to find programs that are marked for execution but are no longer installed.

```
Enter the Autoruns folder and launch Autoruns64.
Click Agree.
Note that if a program was registered in the registry for execution upon startup but was deleted without clearing the key, the computer will still try to execute it.
In Autoruns, such programs will be highlighted in yellow.
```


## Step 3

* Find registry keys that store startup locations (at least three keys).

```
In Autoruns, enter the Logon tab, which lists all the programs that will be triggered by the logon service.
Note the registry keys that were found:
Note that the keys may vary, depending on the OS version used.
```


## Step 4

* Install the provided AnyDesk software.

```
Launch the provided AnyDesk installer file.
Click “Install AnyDesk on this computer…”.
Click Accept & Install.
In the User Account Control window, click Yes.
During the installation, a Windows Security dialog will appear.
Click Install and wait for it to finish.
```


## Step 5

* Find folders in startup locations.

```
Refresh the data displayed in Autoruns by clicking the Refresh icon and note AnyDesk’s startup folder.
The Logon tab lists information about programs that will be triggered by the logon service. In this case, note the folders.
Most versions of Windows include:
- C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
- C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
```