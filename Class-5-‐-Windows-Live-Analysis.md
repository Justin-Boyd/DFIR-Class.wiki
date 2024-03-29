# Live Forensics

* Analysis of system artifacts while a computer is powered on
* Memory dump
* Virtual storage drive imaging
* The main purpose is to acquire volatile data that would otherwise be lost if the computer was turned off.

## Significance of Live Forensics

* Some data may be lost when a computer is turned off.
* Over time, OS data may be overwritten.
* Some data may be encrypted when a system is shut down.

## Recoverable Artifacts

* Registry Entries
* File Logs
* Master File Table
* Browser History
* USB Devices

## Irrecoverable Artifacts

* PowerShell History
  * type (Get-PSReadlineOption).HistorySavePath
* Prefetch
* DNS Cache
* USB Devices
* During reboot, some artifacts may be partially deleted.

# USB History

## USB Devices

* USB is an industry standard for device connection, data transfer, and power supply.
* USB devices belong to one of several classes, including HID, storage, and others.

## USB Device Classes

* 01h  -  Audio devices (speakers, sound cards)
* 02h/0Ah  -  Communication devices (network card, modem)
* 03h  -  HID (keyboard, mouse)
* 06h  -  Image transfer device (PTP, MTP)
* 08h  -  Mass storage (USB flash drive, memory card)
* 09h  -  USB hub

## USB Logs

![USB Logs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/USB%20Logs.png)

* USB connections do not create specific logs or files.
* They trigger special events in Event Viewer.
* USB connection events can be viewed using USBDeview by NirSoft.

# DNS Cache

* Temporary database maintained by the computer’s OS
* Contains records of recent visits to websites and other internet domains

## Listing DNS Cache

![Listing DNS Cache](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Listing%20DNS%20Cache.png)

* Even in private mode, Windows maintains a cache database.
* ipconfig /displaydns displays the DNS cache in Windows.
* The records can help identify sites that were accessed in a non-monitored network.

# Browser Forensics

## Browser Investigation

* The purpose of a browser is to connect to the internet and facilitate a simple and friendly user experience.
* Browsers typically collect data about a user’s searches and other activities.
* Most of the collected data can be retrieved by analyzing the browser’s cache files.

## Browser Artifacts

* History
  * Includes entered URLs and webpages marked as favorites
* Cache
  * Files, images, scripts, and other media-related data
* In digital forensics, items related to browsing history and cache are known as web artifacts.

## Cache vs. History

* Cache
  * Stores images, cookies, etc
  * Harder to clear
  * The format is different among browsers
  * May not disclose visited sites
  * Not saved in private mode

* History
  * Stores only URLs
  * Easily cleared
  * The format is the same among browsers.
  * Explicit indication of visited sites
  * Not saved in private mode

## Artifact Locations

* Each OS stores browser data in different folders.
* Chrome URLs  -  \Users\[user]\AppData\Local\Google\Chrome\User Data\Default\History
* Chrome Favorites  -  \Users\[user]\AppData\Local\Google\Chrome\User Data\Default\Bookmarks
* Chrome Cookies  -  \Users\[user]\AppData\Local\Google\Chrome\User Data\Default\Cookies.db
* Firefox Cookies  -  \Users\[user]\AppData\Roaming\Mozilla\Firefox\Profiles \xxxxxxxx.default\cookies.sqlite

## Browser Cache

* Firefox
  * Stores cache that can be viewed by entering about:cache in the URL field
* Chrome
  * Stores cache in C:\Users\[user]\AppData\Local \Google\Chrome\User Data\Profile 1\Cache
* Cache can be stored by both the browser and the OS.

# Additional Browser Artifacts

## Google Analytics Cookies

* A method of tracking site visits, user activity, and other elements
* Include time stamps and visit counts

## Browser Search Terms

* Most modern browsers successfully save search terms.
* Some search terms can be derived from URLs.
* Example: https://google.com/search?q=digital+forensics&cad=h

## Browser Search History

![Browser Search History](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Browser%20Search%20History.png)

* Browsers save a user’s search history.
* You can view the search history by clicking the search input line.
* You can disable auto-complete searches in the browser settings.

## Browser Investigation Tools

* BrowsingHistoryView
  * A free tool that can read history data from Internet Explorer, Firefox, Chrome, and Safari
* Axiom
  * A tool that can carve deleted artifacts from image captures
* Other browser investigation tools are available, many of which are commercial.

## BrowsingHistoryView

![BrowsingHistoryView](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/BrowsingHistoryView.png)

* This lightweight tool helps cross-search browsing history.
* The tool is available from NirSoft.
* It does not display information such as cached credentials.

# Process Forensics

## Processes

* Instances of computer programs that are being executed
* Contain program code and activity

## Process Information

* PID
* Remote Connections
* File Systems Modifications
* Registry Changes
* DLL Changes

## Prefetch Files

* Applications executed in Windows create prefetch files.
* The files are used as cache for loading time optimizations.
* Even if a process is no longer active, the prefetch file may indicate previous executions.

## Prefetch Location

![Prefetch Location](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Prefetch%20Location.png)

* Prefetch files contain process activity cache.
* If not disabled, Windows stores prefetch files in C:\Windows\Prefetch.
* The files contain metadata regarding the application.

## WinPrefetchView

![WinPrefetchView](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/WinPrefetchView.png)

* WinPrefetchView is a tool used to analyze prefetch files.
* The tool is freely available from NirSoft.
* It can determine the file’s last execution and location.

# Recently Used

## Most Recently Used

![Most Recently Used](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Most%20Recently%20Used.png)

* Lists programs or documents that were recently accessed
* Allows users to quickly access the last files and documents that were worked on
* MRU lists are saved in dedicated registers.

## Registry

![Registry](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Registry.png)

* Stores information in key-value format
* The registry can help identify persistent threats that execute during boot.
* One of the keys is: HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run

## RunMRU

![RunMRU](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/RunMRU.png)

* The Run prompt uses the Most Recently Used (MRU) utility.
* The registry key is: HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
* Features such as Find and Printers also use MRU.

## AppCompatCache

![AppCompatCache](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/AppCompatCache.png)

* A registry key used to track compatibility issues
* Contains data about the file path, size, and modification
* The registry key is: HKLM\SYSTEM\CurrentControlSet\Control\SessionManager\AppCompatCache\AppCompatCache

## Jump Lists

![Jump Lists](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Jump%20Lists.png)

* Artifacts that can indicate a user’s interactions with the OS
* Jump lists track files accessed by a user and list them in the Recent menu group.
* Can also be viewed in Explorer’s Recent Items