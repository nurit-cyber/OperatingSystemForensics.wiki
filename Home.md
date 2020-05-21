## Windows Table of Contents

[Windows Jump Lists Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Jump-Lists)  
[Windows LNK Files Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/LNK-Files)  
[Windows Prefetch Files Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Prefetch-&-Superfetch)  
[Windows Recycle Bin Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Recycle-Bin)  
[Windows Registry Hive Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Registry-Hives)  
[Windows Registry Basics Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Windows-Registry-Basics)  
[Windows Scheduled Tasks and Event Logs Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Scheduled-Tasks-and-Event-Logs)  
[Windows Shell Bags Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Shell-Bags-%5BIn-Progress%5D)  
[Windows Thumbnail Caches Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Thumbnail-Caches)  
[Windows USB Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/USB-Artifacts)  
[Windows Volume Shadow Copy Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Volume-Shadow-Copy)   
[Windows Search Artifacts](https://github.com/nurit-cyber/OperatingSystemForensics/wiki/Windows-Search-Artifacts-%5Bin-progress%5D)

## Intro to Windows Operating System Forensics
#### Windows Domain 
Domains consist of three general types of computers: DC, Member Servers, Client Computers  
#### User Accounts
Every user account has an SID, which records the accounts actions.   
![image](https://user-images.githubusercontent.com/54545478/72842611-b937e400-3c66-11ea-811c-d7627a35a94b.png)  
The SID can be found by the following 

    CMD: whoami /user
    WMIC: wmic useraccount get,sid
    WMIC + Username: wmic useraccount where name="USER" get sid
  
## Forensic Analysis of Cut, Copy, Paste Operations
USE UTC  
**M**odified  
**A**ccessed (Accessed timestamps do not change in Windows 10 if a file is opened)  
**C**reated  
**E**ntry Modified (needs some kind of Forensic Tool Kit)(Changes for every operation)  
One is for $SIA and another for $FNA  
#### Copying a file
Command line interaction with a file will present different changes than from the GUI or computer interface.    
\- created date - updated  
\- modified date - same  
\- accessed date - updated  
#### Moving a file 
\- created date - same (unless if volume changes, i.e. file moved from C: to D:)  
\- modified date - same  
\- accessed date - same (unless if volume changes, i.e. file moved from C: to D:)  
#### Modifying/Saving an existing file
\- created date - same  
\- modified date - updated  
\- accessed date - same  
#### Accessing a file
\- created date - same  
\- modified date - same  
\- accessed date - same (Updated on Windows XP and prior or non-NTFS volume)  
#### Command Line

    echo hello > hello

This creates a new file titled hello with the body being "hello"

## Tips and Tricks
### Tools
Tools from Eric Zimmerman always need to be unzipped by 1zip or else the files may be corrupted.  

It is possible to run a tool on a main machine against files in the VM.  

1. Open FTK Image to mount 
