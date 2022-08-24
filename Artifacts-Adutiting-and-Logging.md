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
* Win Service that controls activity of background applications
```
Get-Itemproperty 'HKLM:\SYSTEM\CurrentControlSet\Services\bam\UserSettings\*' (Windows 1709 & 1803)

Get-Itemproperty 'HKLM:\SYSTEM\CurrentControlSet\Services\bam\state\UserSettings\*' (Windows 1809 and newer)
```

##### Recycle Bin
```
gci 'C:\$RECYCLE.BIN' -Recurse -Verbose -Force | selec

gci 'C:\$RECYCLE.BIN' -Recurse -Force
```