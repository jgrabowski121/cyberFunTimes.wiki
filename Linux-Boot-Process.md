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

#### Notes
>         Boot Process 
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

`df -h' 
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





