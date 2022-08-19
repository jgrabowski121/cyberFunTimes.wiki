#### Boot Process
Big Mike Got Killed In Russia

BIOS -Basic Input Output System  
MBR -Master Boot Record  
GRUB -Grand Unified Bootloader  
Kernel   
Init (SysV or SystemD)  
Runlevels   

* The machines BIOS or boot firmware loads and runs a boot loader
* The boot loader ("Grub" located )

### Notes
```
         Boot Process 
       Computer Turned on
   BIOS                UEFI
   MBR                 GPT
   GRUB                Grub.efi
        Linux Kernel
            Init
  SysV Init        Systemd Init
/sbin/init       /lib/systemd/systemd
     Bring System to 
        login state
```
#### Systemd



#### SystemV (System 5)
* The machine's __BIOS__ or boot firmware loads and runs a boot loader
* The boot loader ("Grub" located in MBR) finds the __kernel__ image on   
  disk, loads it onto memory, and starts it

`lsblk` 
>Tells us what disks are in the system and if/where they are mounted
 (/dev/sda in example below)
```
student@lin-ops:~$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   64G  0 disk 
└─sda1   8:1    0   64G  0 part /
sr0     11:0    1  506K  0 rom  
```

`df -h` 
>Locate where your disks are located 
```
student@lin-ops:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2.9G     0  2.9G   0% /dev
tmpfs           597M  976K  596M   1% /run
/dev/sda1        61G   40G   18G  70% /
tmpfs           3.0G     0  3.0G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           3.0G     0  3.0G   0% /sys/fs/cgroup
tmpfs           597M   28K  596M   1% /run/user/114
tmpfs           597M  4.0K  597M   1% /run/user/1001

```

`sudo xxd -l512` -g 1/dev/vda (/sda on our opstation)
>hexdump of MBR file

_Note:_ __NoOP 0x90__

`sudo parted -l`
Check if BIOS or UEFI

```
student@lin-ops:~$ sudo parted -l
Model: QEMU QEMU HARDDISK (scsi)
Disk /dev/sda: 68.7GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos                          <----------------- _mdos = BIOS gpt = UEFI_
Disk Flags: 

Number  Start   End     Size    Type     File system  Flags
 1      1049kB  68.7GB  68.7GB  primary  ext4         boot


Warning: Unable to open /dev/sr0 read-write (Read-only file system).  /dev/sr0
has been opened read-only.
Error: /dev/sr0: unrecognised disk label
Model: QEMU QEMU DVD-ROM (scsi)                                           
Disk /dev/sr0: 518kB
Sector size (logical/physical): 2048B/2048B
Partition Table: unknown
Disk Flags: 
```
_Note:_ Make a copy of your MBR
```
sudo dd if=<drive> of=<copy_name> bs=1 count=<count>

Ex for MBR: sudo dd if=/dev/sda of=MBRcopy bs=1 count=512

student@lin-ops:~$ sudo dd if=/dev/sda of=MBRcopy bs=1 count=512
512+0 records in
512+0 records out
512 bytes copied, 0.00152596 s, 336 kB/s

student@lin-ops:~$ file MBRcopy 
MBRcopy: DOS/MBR boot sector

# Read it with xxd command
student@lin-ops:~$ xxd MBRcopy 
00000000: eb63 9000 0000 0000 0000 0000 0000 0000  .c..............
00000010: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000020: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000030: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000040: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000050: 0000 0000 0000 0000 0000 0080 0100 0000  ................
00000060: 0000 0000 fffa 9090 f6c2 8074 05f6 c270  ...........t...p
00000070: 7402 b280 ea79 7c00 0031 c08e d88e d0bc  t....y|..1......
```
>This command makes a byte for byte copy

#### GRUB
__Grand Unified Bootloader__
* Configuration file `/boot/grub/grub.cfg`   
* GRUB menu allows your to pick which OS you want to load   
  * Can use this to get into single user mode on older systems

`cat /boot/grub/grub.cfg`
>View the Grub files configuration

#### Kernel 
* Manages the interactions between the OS and the hardware 

* Supports Modules   
`lsmod` 
>lists Kernel Mmodules

```
student@lin-ops:~$ lsmod
Module                  Size  Used by
tcp_diag               16384  0
inet_diag              24576  1 tcp_diag
binfmt_misc            20480  1
kvm_amd                86016  0
kvm                   610304  1 kvm_amd
irqbypass              16384  1 kvm
joydev                 24576  0
input_leds             16384  0
mac_hid                16384  0
serio_raw              16384  0
qemu_fw_cfg            16384  0
```
* Mounts the _root partition_ during boot  
* Hardcoded to Execute `/sbin/init`  
* Process 0
  * Makes a Daemon `kthreadd` PID 2
`ls -l /sbin/init`  <--- If there is a symboic link to systemd
```
student@lin-ops:~$ ls -l /sbin/init 
lrwxrwxrwx 1 root root 20 Nov 15  2019 /sbin/init -> /lib/systemd/systemd
```
`ps -p 1` <--- check if sysv or systemd
```
student@lin-ops:~$ ps -p 1
  PID TTY          TIME CMD
    1 ?        00:00:22 systemd
```
### System 5
#### Init
Starts processes and services
* __All__ processes will be a child process of Init

##### SysV Init
* Run levels
* Basic commands
* Loads in order

##### SysD Init
* Target Units

`cat /etc/inittab`
>check systems init config (only on a Sys5 dinosaur __Minas Tirith__)
* /etc/inet.d  
  * S and K files (S: Start K: Kill)

 ###### Run Levels
```
0 Halt
1 Single User (root)  *I got the Power*   
2 Multi-user No Net  
3 Multi-User Net  
4 Multi-User for custom configs  
5 Multi-User Net & GUI  
6 Restart
```
Check what the system will do in Multi-User Net (3)
```
student@lin-ops:~$ ls -l /etc/rc3.d
total 0
lrwxrwxrwx 1 root root 15 Jan 31  2020 S01acpid -> ../init.d/acpid
lrwxrwxrwx 1 root root 17 Feb  4  2020 S01anacron -> ../init.d/anacron
lrwxrwxrwx 1 root root 16 Jan 31  2020 S01apport -> ../init.d/apport
lrwxrwxrwx 1 root root 13 Jan 31  2020 S01atd -> ../init.d/atd
lrwxrwxrwx 1 root root 16 Dec 15  2021 S01auditd -> ../init.d/auditd
lrwxrwxrwx 1 root root 26 Jan 31  2020 S01console-setup.sh -> ../init.d/console-setup.sh
lrwxrwxrwx 1 root root 14 Jan 31  2020 S01cron -> ../init.d/cron
lrwxrwxrwx 1 root root 14 Jan 31  2020 S01dbus -> ../init.d/dbus
lrwxrwxrwx 1 root root 14 Feb  4  2020 S01gdm3 -> ../init.d/gdm3
```
Check what the System would do in single user mode (1)
```
student@lin-ops:~$ ls -l /etc/rc1.d
total 0
lrwxrwxrwx 1 root root 20 Feb  4  2020 K01alsa-utils -> ../init.d/alsa-utils
lrwxrwxrwx 1 root root 13 Jan 31  2020 K01atd -> ../init.d/atd
lrwxrwxrwx 1 root root 16 Dec 15  2021 K01auditd -> ../init.d/auditd
lrwxrwxrwx 1 root root 18 Jan 31  2020 K01ebtables -> ../init.d/ebtables
lrwxrwxrwx 1 root root 14 Feb  4  2020 K01gdm3 -> ../init.d/gdm3
lrwxrwxrwx 1 root root 20 Jan 31  2020 K01irqbalance -> ../init.d/irqbalance

```
### SystemD

* Loads system in parallel and from binaries (faster and more secure)

#### Default Target
```
student@lin-ops:~$ ls -lisa /lib/systemd/system/default.target 
8499 0 lrwxrwxrwx 1 root root 16 Nov 15  2019 /lib/systemd/system/default.target -> graphical.target
```
```
Run Level       Target
0
1
2
3
4
5
6
```
Check the default target settings 
```
student@lin-ops:~$ cat /lib/systemd/system/default.target | tail -n 8
[Unit]
Description=Graphical Interface
Documentation=man:systemd.special(7)
Requires=multi-user.target
Wants=display-manager.service
Conflicts=rescue.service rescue.target
After=multi-user.target rescue.service rescue.target display-manager.service
AllowIsolate=yes
```
`/etc/systemd/system` <--- User created services   
`/lib/systemd/system` <--- Created by package maintainers
`/user/lib/systemd/system  ^^^                        ^^^

`systemctl` 
>Manage Systemd
```
student@lin-ops:~$ systemctl list-dependencies graphical.target
graphical.target
● ├─accounts-daemon.service                 <---- Wants (.service)
● ├─apport.service
● ├─gdm.service
● ├─grub-common.service
● ├─openbsd-inetd.service
● ├─proftpd.service
● ├─qemu-guest-agent.service
● ├─systemd-update-utmp-runlevel.service
● ├─udisks2.service
● ├─ureadahead.service
● ├─xinetd.service
● └─multi-user.target                       <---- Needs (Because its .target)
●   ├─anacron.service
●   ├─apport.service
```
Get the wants
```
student@lin-ops:~$ systemctl show -p Wants list-dependencies graphical.target
Wants=

Wants=proftpd.service openbsd-inetd.service qemu-guest-agent.service xinetd.service udisks2.service urea
```
View Unit files (Unit: Item that can be refferenced)
```
student@lin-ops:~$ systemctl list-unit-files 
UNIT FILE                                  STATE          
proc-sys-fs-binfmt_misc.automount          static         
-.mount                                    generated      
dev-hugepages.mount                        static         
dev-mqueue.mount                           static         
proc-sys-fs-binfmt_misc.mount              static         
sys-fs-fuse-connections.mount              static         
sys-kernel-config.mount                    static         
sys-kernel-debug.mount                     static         
acpid.path                                 enabled        
apport-autoreport.path                     enabled        
systemd-ask-password-console.path          static         
systemd-ask-password-plymouth.path         static         
systemd-ask-password-wall.path             static         
```
Use systemctl to locate and Enumerate a Unit
```
student@lin-ops:~$ systemctl cat graphical.target 
# /lib/systemd/system/graphical.target
#  SPDX-License-Identifier: LGPL-2.1+
#
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

[Unit]
Description=Graphical Interface
Documentation=man:systemd.special(7)
Requires=multi-user.target
Wants=display-manager.service
Conflicts=rescue.service rescue.target
After=multi-user.target rescue.service rescue.target display-manager.service
AllowIsolate=yes
```
#### /etc/environment
* Global/System wide
* Loaded at boot

#### /etc/profiles
* Used for interactive login shells (ssh into the system and authenticated)
* .profile for individual user
* Loaded at login
* System wide
* Customize the system 

#### /etc/bashrc
* Used for interactive non-login shells (ctrl-alt-t)
* System wide
* Customizes the system
* .bashrc for user

Locate First Partition
```
dd if=<infile> of=<outfile> bs=1 count=16 skip=446
```




