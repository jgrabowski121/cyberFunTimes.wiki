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

View contents of all files in the recycling bin
```
Get-ChildItem 'C:\$recycle.Bin' -Force -Recurse | ForEach-Object { if (($_.Extension) -like ".txt") {if ($_.Name -like "`$R*") {Write-Host $_.Name -NoNewline ; Write-Host " --> " -ForegroundColor Green -NoNewline ; Get-Content $_.FullName } } }
```


##### Prefetch: Check First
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

PS C:\> gci -Recurse C:\Users\*\AppData\Roaming\Microsoft\Windows\Recent -ErrorAction Continue | select LastAccessTime, creationtime, fullname | ft -wrap  

                                                                                                              LastAccessTime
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
C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\Automatgci 'C:\$RECYCLE.BIN' -Recurse -Force
icDestinations\5f7b5f1e01b83767.automaticDestinations-ms 2/23/2022 9:59:55 PM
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
```
# This contains the location it was ran from

PS C:\windows\System32> gc "C:\Users\student\AppData\Roaming\Microsoft\Windows\Recent\It's_Here.lnk"
L        À      F›       QaÓ )ØQaÓ )ØQaÓ )Ø                          Ã PàOÐ ê:i¢ +00 /C:\                   Œ 1     YTMt PROGRA~1  t     ï¾‹LË¼Ux˜.   Z              J     ù¿P r o g r a m   F i l e s   @ s h e l l 3 2 . d l l , - 2 1 7 8 1      1     WT WIF4A9~1  ˆ       ï¾ŒL¥JU™.   ©                    ¯ W i n d o w s   D e f e n d e r   A d v a n c e d   T h r e a t   P r o t e c t i o n    h 2           WT  IT'S_H~1.TXT  L    ï¾WTWT.   Às                  ¯ I t ' s _ H e r e . t x t      {            /       z      
œæ    OS C:\Program Files\Windows Defender Advanced Threat Protection\It's_Here.txt  \ . . \ . . \ . . \ . . \ . . \ . . \ . . \ P r o g r a m   F i l e s \ W i n d o w s   D e f e n d e r   A d v a n c e d   T h r e a t   P r o t e c  i o n \ I t ' s _ H e r e . t x t < C : \ P r o g r a m   F i l e s \ W i n d o w s   D e f e n d e r   A d v a n c e d   T h r e a t   P r o t e c t i o n `      X       workstation1    ÀT¢½+õG¦Gf·Ù(YðåþÆ<T!í½-æð÷ß"     ÀT¢½+õG¦Gf·Ù(YðåþÆ<T!í½-æð÷ß"      E          9   1SPS±mD­pH§H@.¤=xŒ   h    H  [ŠS      
```

##### Recent Files
* Registry Key that will track the last files and folders opened and is used to populate data in “Recent” menus of the Start menu
* Overall key will track the overall order of the last 150 files or folders opened.

List the Files in Recent Docs
```
PS C:\windows\System32> gci 'REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs'


    Hive: HKEY_USERS\S-1-5-21-135952936-406499825-942129062-1003\Software\Microsoft\Windows\CurrentVersion\Explorer


Name                           Property
----                           --------
RecentDocs                     MRUListEx : {4, 0, 0, 0...}
                               0         : {72, 0, 109, 0...}
                               1         : {80, 0, 117, 0...}
                               2         : {73, 0, 116, 0...}
                               3         : {87, 0, 105, 0...}
                               4         : {84, 0, 104, 0...}
```
Convert File HEX to UNICODE
```
PS C:\windows\System32> [System.Text.Encoding]::Unicode.GetString((gp "REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt")."0")

Hmmmm.txt \2     浈浭⹭湬kD      뻯    .              Hmmmm.lnk 
```
Convert all of a users values from HEX to UNICODE
```
PS C:\windows\System32> Get-Item "REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt" | select -Expand property | ForEach-Object { [System.Text.Encoding]::Default.GetString((Get-ItemProperty -Path "
REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt" -Name $_).$_)}
H m m m m . t x t   \ 2           Hmmmm.lnk D     ï¾        .                             H m m m m . l n k   
       ÿÿÿÿ
I t ' s _ H e r e . t x t   h 2           It's_Here.lnk L         ï¾        .                             I t ' s _ H e r e . l n k   
```
##### Browser Artifacts
* Stores details for each user account
* History will record the access to the file on the website that was accessed via a link

```
# Must be in the SysteminternalsSuite
.\strings.exe 'C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Default\History'
```
* Find FQDNs in Sqlite Text Files
```
$History = (Get-Content 'C:\users\<username>\AppData\Local\Google\Chrome\User Data\Default\History') -replace "[^a-zA-Z0-9\.\:\/]",""

$History| Select-String -Pattern "(https|http):\/\/[a-zA-Z_0-9]+\.\w+[\.]?\w+" -AllMatches|foreach {$_.Matches.Groups[0].Value}| ft
```
##### Auditing 
```
auditpol /get /category:*

PS C:\Users\student\Desktop\SysinternalsSuite> auditpol /get /category:*
System audit policy
Category/Subcategory                      Setting
System
  Security System Extension               No Auditing
  System Integrity                        Success and Failure
  IPsec Driver                            No Auditing
  Other System Events                     Success and Failure
  Security State Change                   Success
Logon/Logoff
  Logon                                   Success
  Logoff                                  Success
  Account Lockout                         Success
  IPsec Main Mode                         No Auditing
  IPsec Quick Mode                        No Auditing
  IPsec Extended Mode                     No Auditing
  Special Logon                           Success
  Other Logon/Logoff Events               No Auditing
  Network Policy Server                   Success and Failure
  User / Device Claims                    No Auditing
  Group Membership                        No Auditing
.......
....
```
##### Windows Event Log
* Application: Contains events logged by applications
* Security: Contains events such as valid/ invalid logon attempts and other events related to resource use like creating, opening, or deleting files
* System: Contains events logged by system components, such as driver failures other system component to load during startup
* CustomLog: Contains events logged by applications that create a custom log.
Using a custom log enables an application to control the size of the log or attach ACLs for security purposes without affecting other applications

##### View event Logs
* Event Viewer (GUI)
View newest 10 System Logs
```
PS C:\Users\student\Desktop\SysinternalsSuite> Get-EventLog -LogName System -Newest 10

   Index Time          EntryType   Source                 InstanceID Message
   ----- ----          ---------   ------                 ---------- -------
    1187 Aug 24 14:59  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1186 Aug 24 14:54  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1185 Aug 24 12:33  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1184 Aug 24 12:00  Information EventLog               2147489661 The system uptime is 1097188 seconds.
    1183 Aug 23 21:23  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1182 Aug 23 21:14  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1181 Aug 23 19:39  Error       Microsoft-Windows...           20 Installation Failure: Windows failed to install the following update with error 0x80070643: Security Intelligence Update for Microsoft Defender Antivirus - KB226760...
    1180 Aug 23 19:39  Information Application Popup              26 CriticalAppShutdownCleanupTimeout
    1179 Aug 23 19:38  Warning     Microsoft-Windows...         2004 Windows successfully diagnosed a low virtual memory condition. The following programs consumed the most virtual memory: ctfmon.exe (3684) consumed 529117184 bytes, ...
    1178 Aug 23 19:38  Information Microsoft-Windows...           43 Installation Started: Windows has started installing the following update: Security Intelligence Update for Microsoft Defender Antivirus - KB2267602 (Version 1.373....
```
Check for message "Remote"

`Get-EventLog -LogName System -Message "Remote" | ft -wrap`  

View the entire message field  
`Get-Eventlog -LogName Security | ft -wrap`  

Search logs with multiple criteria  
`get-winevent -FilterHashtable @{logname="security";id="4624"} | select -first 5 | ft -wrap`  

##### Powershell Logging

###### Transcript
* Allows the capture of the input and output of Windows PowerShell commands into text-based transcripts.  
`Start-Transcript`  
* View Powershell console History
`Get-History`  
* View entire powershell History
`Get-Content "C:\users\$env:username\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt"`  

###### Script Block Logging
* Logging is enabled through the Turn on PowerShell Script Block Logging Group Policy setting in  
  * Administrative Templates → Windows Components → Windows PowerShell  
* Turn on script block logging via the Registry
  * reg.exe add HKLM\SOFTWARE\Wow6432Node\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging\ /v EnableScriptBlockLogging /t REG_DWORD /d 1 /f  

Find Last access time of a file
`$(Get-item <abs_path>).LastAccessTime`



