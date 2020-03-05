## Introduction to Windows Registry 
_Windows Registry_: a central repository/database for system and program settings. Every action is stored in the registry.  

Stored information:  
\- User details: name, password hash, SID, Groups, etc.  
\- Machine details: name, domain/workgroup, SID, etc.  
\- Hardware information: plugged into system, driver information, settings  
\- Software information (most): OS, configurations, settings, COM classes, Most Recently Used lists, mapped drive  configurations, security settings (local/group policies), startup programs, service information  

### Registry Hives
_Hive_: group of keys, subkeys, and values (kind of represent a directory, subdirectories, and files respectively). Values also have a type as a file would have a type (REG_SZ, REG_EXPAND_SZ) and everything will be named.   

Regedit reveals currently loaded hives:  
![image](https://user-images.githubusercontent.com/54545478/75286123-ecc9d900-57e5-11ea-8c34-f1fc84915ecf.png)  
![image](https://user-images.githubusercontent.com/54545478/75286299-492cf880-57e6-11ea-86e5-792eb5cf1862.png)  

To the right on the photo on the bottom are the values and their names, types, and data within the value. To the left are the keys and subkeys (stand in as files in themselves on the local machine), and this is all as shown by Registry Editor.   

_HKEY\_CLASSES\_ROOT_:  

_HKEY_CURRENT_USER_: keys related to the user that currently logged in and does not include the keys of other users on the same machine. Only run time 

_HKEY_LOCAL_MACHINE_:  
\- _BCD_: boot configurations  
\- _HARDWARE_: currently running and includes serial numbers and exists only in run-time  
\- _SAM_: security account manager, user logs, username/passwords, user & group info + password hint & synchronizes files across devices potentially   
\- _SECURITY_: security policies, password policies  
\- _SOFTWARE_: everything related to software, blends with SYSTEM, separates 32 bit and 64 bit applications  
\- _SYSTEM_: SYSTEM programs, blends with SOFTWARE      

_HKEY_USERS_: _DEFAULT_ (user template), User information (current user is also mapped at Current User) and each have their own NTUSER.dat  

#### Registry Hive Locations
All hives (except HKEY_CURRENT_USER) are stored at **%SystemRoot%\System32\Config**. HKEY_CURRENT_USER is stored at the user's profile folder. Currently loaded hives are found at **HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\hivelist** (contains the control sets - which one was active is important '001').

HKEY_CURRENT_USER has two file locations: C:\Users\[username]\NTUSER.dat and C:\Users\[username]\AppData\Local\Microsoft\Windows\UsrClass.dat.   
\- SID association with the Profile is found in the Key

If it is Win '98, the hives are User.dat and System.dat  
If it is Win ME, the hives are User.dat, System.dat, and Classes.dat  

![image](https://user-images.githubusercontent.com/54545478/75289615-ab88f780-57ec-11ea-8e60-adbd3e37038a.png)  

#### Registry Hive Hex View
Only tracks the time when something is modified inside of it but not what was modified or value what was updated (times are not tracked by regedit).  

![image](https://user-images.githubusercontent.com/54545478/75290077-a4161e00-57ed-11ea-862e-96a03d1d542e.png)  

### HKLM
#### SAM
_F Value Local_: timestamps 
![image](https://user-images.githubusercontent.com/54545478/75486137-fc7a2680-5979-11ea-8cf2-a8bd8fa461f1.png)
_F Value Microsoft_: Does not cache logon stamps
_V Value_: everything else about the user  
Users are stored under their user/relative ID written in hex.
\- Microsoft accounts are not stored permanently on the local device but in the Microsoft databases  
![image](https://user-images.githubusercontent.com/54545478/75484863-94c2dc00-5977-11ea-92f9-e04059d0a3a5.png)   
Log-ons are cached on the machine, and depending how the network and domain is set up, people can log into based on the Cached LogonInfo, which this is also what is used for push through authentication or Single-Sign-On (SSO).  

#### SECURITY
_Machine Name/SID_: Domain ID for local device (local domain)
_Domain Name/SID_: Domain ID for the network domain (domain domain) (Is not filled if there is no network domain).

#### SYSTEM
CurrentControlSet: volatile, virtual key which is mapped to one of the many control sets (ControlSet001, ControlSet002,..) and active control can be found at **HKEY_LOCAL_MACHINE\SYSTEM\Select** > Current

\- OS details  
\- Service Packs  
\- Computer Name (**HKLM\SYSTEM\CurrentControlSet\Control\ComputerName**)  
\- Last Shut Down Time_ in XP & 7 (**HKLM\SYSTEM\CurrentControlSet\Control\Windows** > ShutdownTime)  
\- Time Zone Information (**HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation**): TimeZoneKeyName, DaylightBias, Bias, ActiveTimeBias  

If installation date is after last shutdown time is because the install time recalls the last upgrade, and in Windows 8+ will show a date that is in the future and after the Windows was last shut down, and the value. 

How to find the **actual** install time: SAM>Domains>Account>F Value in Offset 08 to 0F and select the date interpreter and select between 32 bit and 64 bit

## CMD commands
Information about users

    net user [username]

Find user SID and usernames

    whoami
    whoami /user

Dump registry hives (run CMD as admin)

    reg save [hive location]\[file name]

\- FTK 

## Calculation
ELAM tool that prevents malware.  
FTK --> File > Protected Files > Password Recovery  
\- gets all of the users  
\- you have to recover UsrClass.dat manually  
Binary SID    
    
    S -  1 byte  -   1 byte  -   BIG DWORD  -   BIG DWORD  -  LIT DWORD
    S - Revision - Authority - SubAuthority - SubAuthority - SubAuthority
    S -     1    - 5(from 0) -      21      -   385255830  -  3372572413

## Errors
Dirty Hive Detected - No: No recent actions; Yes: load the transactions
## 