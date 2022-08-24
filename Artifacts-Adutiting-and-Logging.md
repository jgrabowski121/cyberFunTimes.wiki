# Theses are some notes


#### Identify auditing activities

Windows Artifacts
>Anything left behind after code execution: Gives a historical analysis  
of the machine

* UserAssist
* Windows Background Activity Moderator (BAM)
* Recycle Bin
* Prefetch
* Jump Lists
* Recent Files
* Browser Artifacts

Getting user SID

```
get-wmiobject win32_useraccount | select name,sid <-- (PowerShell)
Get-LocalUser | select Name,SID <-- (PowerShell)
wmic useraccount get name,sid <-- (CMD.EXE ONLY)
```
##### USERASSIST
* Registry key that tracks the GUI-based programs that were ran by a particular user
* Use when looking for shortcuts
* View executable Files run
```
Get-ItemProperty 'REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}\Count'

#This will be encoded
# Decode in cyberchef (ROT13)
```

* View shortcut files executed
```
Get-ItemProperty 'REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{F4E57C4B-2036-45F0-A9AB-443BCFE33D9F}\Count'
```

##### Windows Background Activity Moderator (BAM)

* Gives the full file path of the exe that was run and the last time it was run
* Win Service that controls activity of background applications
* _If you see_ __C:\\__ _it was created by a user_
* For GUI loggin only
```
Get-Itemproperty 'HKLM:\SYSTEM\CurrentControlSet\Services\bam\UserSettings\*' (Windows 1709 & 1803)

Get-Itemproperty 'HKLM:\SYSTEM\CurrentControlSet\Services\bam\state\UserSettings\*' (Windows 1809 and newer)
```
##### Recycle Bin
```
* Can only view your own through the GUI
* Only contains files deleted normally through the GUI using File Explorer

gci 'C:\$RECYCLE.BIN' -Recurse -Verbose -Force | select *

PS C:\Users\student\Desktop\SysinternalsSuite> gci 'C:\$RECYCLE.BIN' -Recurse -Verbose -Force | select *


PSPath            : Microsoft.PowerShell.Core\FileSystem::C:\$RECYCLE.BIN\S-1-5-18
PSParentPath      : Microsoft.PowerShell.Core\FileSystem::C:\$RECYCLE.BIN
PSChildName       : S-1-5-18
PSDrive           : C
PSProvider        : Microsoft.PowerShell.Core\FileSystem
PSIsContainer     : True
Mode              : d--hs-
BaseName          : S-1-5-18
Target            : {}
LinkType          :
Name              : S-1-5-18
FullName          : C:\$RECYCLE.BIN\S-1-5-18
Parent            : $RECYCLE.BIN
Exists            : True
Root              : C:\
Extension         :
CreationTime      : 2/24/2022 1:33:23 PM
CreationTimeUtc   : 2/24/2022 1:33:23 PM
LastAccessTime    : 8/24/2022 1:45:25 PM
LastAccessTimeUtc : 8/24/2022 1:45:25 PM
LastWriteTime     : 2/24/2022 1:33:23 PM
LastWriteTimeUtc  : 2/24/2022 1:33:23 PM
Attributes        : Hidden, System, Directory

---------------------------------------------------------------------------------------


gci 'C:\$RECYCLE.BIN' -Recurse -Force

PS C:\Users\student\Desktop\SysinternalsSuite> gci 'C:\$RECYCLE.BIN' -Recurse -Force

    Directory: C:\$RECYCLE.BIN

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d--hs-        2/24/2022   1:33 PM                S-1-5-18
d--hs-        2/23/2022   9:59 PM                S-1-5-21-135952936-406499825-942129062-1003
d--hs-         1/3/2019  11:37 PM                S-1-5-21-564401803-3985374949-2546733337-500

    Directory: C:\$RECYCLE.BIN\S-1-5-18

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a-hs-        2/24/2022   1:33 PM            129 desktop.ini

    Directory: C:\$RECYCLE.BIN\S-1-5-21-135952936-406499825-942129062-1003

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a-hs-        2/23/2022   9:59 PM            129 desktop.ini

    Directory: C:\$RECYCLE.BIN\S-1-5-21-564401803-3985374949-2546733337-500

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a-hs-         1/3/2019  11:37 PM            129 desktop.ini


# **Use Single Quotes**
```
>$R files contain content of the file  
 $I files contain the location it was at
 The 6 chars following the ${I,R} will match
 i,e {$I123456 $R123456}


##### Prefetch
* Created by the windows operating system when an application is run from a specific location for the first time
* Only for files that have RAM
* Saves the last 1024 executables ran
* Only enabled by _default_ on Client boxes
* Keeps a copy of the entire binary 
  * __THIS IS USEFUL AF__
```
# first entry in folder
PS C:\windows\Prefetch> gci | select -first 5

    Directory: C:\windows\Prefetch

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        8/11/2022   7:20 PM                ReadyBoot
-a----        8/22/2022   7:45 PM           8129 ACCESSCHK.EXE-E5C61696.pf    <---- Dis is de file
-a----        2/23/2022   9:51 PM         334168 AgAppLaunch.db
-a----        8/22/2022   6:52 PM        1347977 AgCx_S2_S-1-5-21-135952936-406499825-942129062-1003.snp.db
-a----        4/15/2022   3:57 PM          51117 AgCx_SC4.db

gci -Path 'C:\Windows\Prefetch' -ErrorAction Continue | select * | select -first 5

PS C:\Windows\System32> gci -Path 'C:\Windows\Prefetch' -ErrorAction Continue | select * | select -first 1

PSPath            : Microsoft.PowerShell.Core\FileSystem::C:\Windows\Prefetch\ReadyBoot
PSParentPath      : Microsoft.PowerShell.Core\FileSystem::C:\Windows\Prefetch
PSChildName       : ReadyBoot
PSDrive           : C
PSProvider        : Microsoft.PowerShell.Core\FileSystem
PSIsContainer     : True
Theses are some notes
Mode              : d-----
BaseName          : ReadyBoot
Target            : {}
LinkType          :
Name              : ReadyBoot
FullName          : C:\Windows\Prefetch\ReadyBoot
Parent            : Prefetch
Exists            : True
Root              : C:\
Extension         :
CreationTime      : 1/4/2019 2:34:53 AM
CreationTimeUtc   : 1/4/2019 2:34:53 AM
LastAccessTime    : 8/22/2022 8:49:39 PM
LastAccessTimeUtc : 8/22/2022 8:49:39 PM
LastWriteTime     : 8/11/2022 7:20:58 PM
LastWriteTimeUtc  : 8/11/2022 7:20:58 PM
Attributes        : Directory
```
##### Jump Lists
* Allow users to “jump” or access items they have frequently or recently used quickly and easily.
```
gci -Recurse C:\Users\*\AppData\Roaming\Microsoft\Windows\Recent -ErrorAction Continue | select FullName, LastAccessTime

-------------------------

# Access  Time

PS C:\windows\System32> gci -Recurse C:\Users\*\AppData\Roaming\Microsoft\Windows\Recent -ErrorAction Continue | select FullName, LastAccessTime

FullName                                                                                                                  LastAccessTime
--------                                                                                                                  --------------
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations                                           8/24/2022 1:48:21 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\5f7b5f1e01b83767.automaticDestinations-ms 8/24/2022 1:48:21 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\9b9cdc69c1c24e2b.automaticDestinations-ms 8/24/2022 1:48:20 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\9d1f905ce5044aee.automaticDestinations-ms 8/24/2022 1:48:20 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\f01b4d95cf55d32a.automaticDestinations-ms 8/24/2022 1:48:21 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations                                              8/22/2022 8:05:31 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\590aee7bdd69b59b.customDestinations-ms       8/24/2022 1:48:20 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\7e4dca80246863e3.customDestinations-ms       8/24/2022 1:48:20 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\f01b4d95cf55d32a.customDestinations-ms       8/24/2022 1:48:20 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Hmmmm.lnk                                                       8/22/2022 7:33:27 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\It's_Here.lnk                                                   8/22/2022 7:37:23 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Public Downloads.lnk                                            8/22/2022 7:33:27 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\The Internet.lnk                                                8/22/2022 8:05:35 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Windows Defender Advanced Threat Protection.lnk                 8/22/2022 7:37:23 PM

-------------------------------------------------------------------------------------------------------------
-------------------------------------------------------------------------------------------------------------

# Creation Time

PS C:\windows\System32> gci -Recurse C:\Users\*\AppData\Roaming\Microsoft\Windows\Recent -ErrorAction Continue | select FullName, CreationTime

FullName                                                                                                                  CreationTime
--------                                                                                                                  ------------
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations                                           2/23/2022 9:59:31 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\5f7b5f1e01b83767.automaticDestinations-ms 2/23/2022 9:59:55 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\9b9cdc69c1c24e2b.automaticDestinations-ms 8/22/2022 7:33:26 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\9d1f905ce5044aee.automaticDestinations-ms 8/22/2022 8:05:35 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\f01b4d95cf55d32a.automaticDestinations-ms 2/23/2022 9:59:31 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations                                              2/23/2022 9:59:09 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\590aee7bdd69b59b.customDestinations-ms       2/23/2022 9:59:09 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\7e4dca80246863e3.customDestinations-ms       2/23/2022 9:59:31 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\f01b4d95cf55d32a.customDestinations-ms       2/23/2022 9:59:31 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Hmmmm.lnk                                                       8/22/2022 7:33:27 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\It's_Here.lnk                                                   8/22/2022 7:37:23 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Public Downloads.lnk                                            8/22/2022 7:33:27 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\The Internet.lnk                                                8/22/2022 8:05:35 PM
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Windows Defender Advanced Threat Protection.lnk                 8/22/2022 7:37:23 PM




```

