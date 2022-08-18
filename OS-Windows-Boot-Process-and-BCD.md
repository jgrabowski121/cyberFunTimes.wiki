#### BIOS
* Will check to see if the MBR exists
* Only allows up to 4 partitions at a time

Bootmanager manages the boot process
* i.e, if you have multiple OS installed

Winload
* When loading from a hard power off (cold start)

Winresume
* When loading from hibernation
> Windows 10 has `fast boot` enabled by default    
  Hibernations saves the state of the RAM and reloads it when you start the computer again    
  You should restart once in a while to clean up RAM

#### UEFI
* Does not check if the GPT exists
* It will check if a drive contains the GPT

#### Pre-Boot Process
```
Post
    Bios
        MBR -> Volume Boot Sector 
                -> Bootloader (NTLDR.exe) Kernel 5
                -> Bootloader (Bootmgr.exe) Kernel 6+

    UEFI
        GUID Partition Table -> Boot Manager (Bootmgrfw.efi)
```
#### Boot-Process
```
Boot.ini (Legacy Kernel 5) 
               -> NTOSKRNL

BCD (Kernel 6+) -> Bootloader (Windload.exe/Winresume.exe)
                                               -> NTOSKRNL
                -> Bootloader (Winload.efi/Winresume.efi) 
                                               -> NTOSKRNL
```
Check what mode Windows was loaded in 
```
PS C:\windows\System32> bcdedit | findstr /i winload
path                    \windows\system32\winload.exe

PS C:\windows\System32> bcdedit | findstr /i winresume

```
#### Bcdedit
```
Windows Boot Manager
--------------------
identifier              {bootmgr}
device                  partition=C:
description             Windows Boot Manager
locale                  en-US
inherit                 {globalsettings}
default                 {current}
resumeobject            {2bd08882-0f8f-11e9-94b6-0002c9550dce}
displayorder            {current}
toolsdisplayorder       {memdiag}
timeout                 30

Windows Boot Loader
-------------------
identifier              {current}                       <----- This is the most important one
device                  partition=C:
path                    \windows\system32\winload.exe   <----- Which bootloader was used
description             Windows 10
locale                  en-US
inherit                 {bootloadersettings}
recoverysequence        {91061b50-0fa8-11e9-aa6e-00155d49334a}
displaymessageoverride  Recovery
recoveryenabled         Yes
allowedinmemorysettings 0x15000075
osdevice                partition=C:
systemroot              \windows
resumeobject            {2bd08882-0f8f-11e9-94b6-0002c9550dce}
nx                      OptIn
bootmenupolicy          Standard

```
```
bcdedit /set <field> <value>
```
msconfig 

-> Boot -> Select options

-> Services -> Check "Hide all Microsoft Services"

