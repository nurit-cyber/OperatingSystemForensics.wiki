## Intro to Operating System Forensics
#### Windows Domain 
Domains consist of three general types of computers: DC, Member Servers, Client Computers  
#### User Accounts
Every user account has an SID, which records the accounts actions.   
![image](https://user-images.githubusercontent.com/54545478/72842611-b937e400-3c66-11ea-811c-d7627a35a94b.png)  
The SID can be found by the following 

    CMD: whoami /user
    WMIC: wmic useraccount get,sid
    WMIC + Username: wmic useraccount where name="USER" get sid
### Windows Artifacts - Recycle Bin
Windows 98: DRIVE:\RECYCLED  
Windows 2k, XP, NT: DRIVE:\RECYCLER  
Windows Vista, 7+: DRIVE:\$RECYCLE.BIN  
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
## Prefetch & Superfetch
Location - C:\Windows\Prefetch
Double click on a file --> system will monitor the application when trying to be executed and see what libraries and details that are needed to be prepared to start the file and recorded into a prefetch file. This usually happens with one file per application or program on the device to make the boot time faster. However, this is not tied to users who have executed the file.   

Prefetch: [APPLICATION].EXE-[8 RANDOM CHARACTERS].pf  
\- if the same application creates two different 8 random characters that do not match, they were probably run from different locations  
Superfetch databases extensions are Ag***.db  

Prefetch files on SSDs will be disabled because most of the time they slow down the performance. On servers, prefetch files will be disabled because usually servers are running the majority of the time if not all of the time.  

Prefetch files are also good for seeing whether malware has been run on the device. They also can be used to check for entries when an application has been loaded.    
#### Prefetch Details
File carving with 010, scalpel, 
File signatures:  
\- XP: 11 00 00 00 followed by ascii SCCA  
\- Vista/7: 17 00 00 00 followed by ascii SCCA  
\- 8/8.1: 1A 00 00 00 followed by ascii SCCA  
\- 10: MAM (ascii) followed by 0x04  
#### Forensic Significance
Prefetch files contain the following:  
\- File paths for files/folders accessed during the first 10 seconds of application was run  
\- Number of times application was run with time stamps  
\- Last time application was run  
\- Media information for volumes accessed (volume serial # and creation date). This means that even if it was a USB, it will track the serial number of the USB drive.   

Windows 8+ will only track the time stamps for the last 8 times. 
#### Investigations with Prefetch
Creation date: first time it was run  
Modification time: the last time the application was run (Last 8 time stamps recorded from Windows 8+)  

Only can be deleted if they are factory reset, manually deleted (system privileges), or if 1024 applications after the last time that the original application could be run.  
Most likely in order to achieve the last one, a script would need to be run.  
#### Prefetch Format
#### Disable Prefetch
\- HKLM\SYSTEM\CurrentControlSet\Control\SessionManager\Memory Management\PrefetchParameters  
EnablePrefetcher  
\- 0 = Disabled  
\- 1 = Application launch prefetching enabled  
\- 2 = Boot prefetching enabled  
\- 3 = Application launch and boot enabled  
3 by default  
