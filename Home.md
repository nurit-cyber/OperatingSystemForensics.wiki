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

