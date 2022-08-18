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







