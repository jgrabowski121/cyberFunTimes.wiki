### Volatile Memory 

* Non-persistent

* Requires power to maintain the stored information; it retains its contents while powered on but when     the power is interrupted, the stored data is immediately lost
  * RAM

### Non-Volatile Memory

* Persistent
* Does not require a continuous power supply to retain the data stored in a computing device
  * HDD
  * USB

* Data that has not been stored on disk yet is present in memory
* Files that have been deleted or modified can be scraped from RAM and used as evidence or for timelining an attack
* Examples: 
  * Bash history is written to .bash_history once the terminal session is terminated, however each command that has been ran during the current terminal session resides in RAM and can be viewed using the bash plugin
  * If the ~/.bash_history has been deleted, using the same method as above we can still retrieve all commands executed
  * Logs that have been deleted or modified can be read and scraped from memory using the mfind mcat & mls plugins

Memory Analysis
* Analyzing a system’s RAM to determine information about running programs, the operating system, and the overall state of a computer

Order of Volatility 

1. CPU registers, cache 
2. Routing table, ARP cache, process table, kernel stats, memory
3. Temporary file systems (Temp folder)
4. Disk 
5. Remote logging and monitoring data
6. Physical configuration, network topology
7. Archival media - backups

### Volatility (Tool)
* Memory Analysis framework
* Volatility provides cross-platform solutions on Windows, Mac OSX, and Linux
* Each operating system has its own memory acquisition tool called Persistent Memory (pmem)
  * Linpmem
  * Winpmem
  * OSXpmem

#### Profiles
* What is a profile?
  * A Profile provides Volatility with a memory layout based on the kernel of the machine upon which it’s created. This ensures Volatility is able to parse the memory image appropriately and return expected data when given a command
  * Volatility hosts a profile repository with most known Windows builds; however, their Linux profile selection     
     * Cloning the repository to a local machine is possible for offline analysis needs
  * The best practice is to create your own profile for Linux machines

```
 .\volatility_2.6_win64_standalone.exe -f <filename> 

#Options
--profile<profile>

#Plugins
# Syntax plugOne;plugtwo
imageinfo <--- to get profile


PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem imageinfo
Volatility Foundation Volatility Framework 2.6
INFO    : volatility.debug    : Determining profile based on KDBG search...
          Suggested Profile(s) : WinXPSP2x86, WinXPSP3x86 (Instantiated with WinXPSP2x86)
                     AS Layer1 : IA32PagedMemoryPae (Kernel AS)
                     AS Layer2 : FileAddressSpace (C:\Users\andy.dwyer\Desktop\Memory Analysis\cridex.vmem)
                      PAE type : PAE
                           DTB : 0x2fe000L
                          KDBG : 0x80545ae0L
          Number of Processors : 1
     Image Type (Service Pack) : 3
                KPCR for CPU 0 : 0xffdff000L
             KUSER_SHARED_DATA : 0xffdf0000L
           Image date and time : 2012-07-22 02:45:08 UTC+0000
     Image local date and time : 2012-07-21 22:45:08 -0400
```
plist
```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 pslist
Volatility Foundation Volatility Framework 2.6
Offset(V)  Name                    PID   PPID   Thds     Hnds   Sess  Wow64 Start                          Exit
---------- -------------------- ------ ------ ------ -------- ------ ------ ------------------------------ ------------------------------
0x823c89c8 System                    4      0     53      240 ------      0
0x822f1020 smss.exe                368      4      3       19 ------      0 2012-07-22 02:42:31 UTC+0000
0x822a0598 csrss.exe               584    368      9      326      0      0 2012-07-22 02:42:32 UTC+0000
0x82298700 winlogon.exe            608    368     23      519      0      0 2012-07-22 02:42:32 UTC+0000
0x81e2ab28 services.exe            652    608     16      243      0      0 2012-07-22 02:42:32 UTC+0000
0x81e2a3b8 lsass.exe               664    608     24      330      0      0 2012-07-22 02:42:32 UTC+0000
0x82311360 svchost.exe             824    652     20      194      0      0 2012-07-22 02:42:33 UTC+0000
0x81e29ab8 svchost.exe             908    652      9      226      0      0 2012-07-22 02:42:33 UTC+0000
0x823001d0 svchost.exe            1004    652     64     1118      0      0 2012-07-22 02:42:33 UTC+0000
0x821dfda0 svchost.exe            1056    652      5       60      0      0 2012-07-22 02:42:33 UTC+0000
0x82295650 svchost.exe            1220    652     15      197      0      0 2012-07-22 02:42:35 UTC+0000
0x821dea70 explorer.exe           1484   1464     17      415      0      0 2012-07-22 02:42:36 UTC+0000
0x81eb17b8 spoolsv.exe            1512    652     14      113      0      0 2012-07-22 02:42:36 UTC+0000
0x81e7bda0 reader_sl.exe          1640   1484      5       39      0      0 2012-07-22 02:42:36 UTC+0000
0x820e8da0 alg.exe                 788    652      7      104      0      0 2012-07-22 02:43:01 UTC+0000
0x821fcda0 wuauclt.exe            1136   1004      8      173      0      0 2012-07-22 02:43:46 UTC+0000
0x8205bda0 wuauclt.exe            1588   1004      5      132      0      0 2012-07-22 02:44:01 UTC+0000
```
pstree
```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 pstree
Volatility Foundation Volatility Framework 2.6
Name                                                  Pid   PPid   Thds   Hnds Time
-------------------------------------------------- ------ ------ ------ ------ ----
 0x823c89c8:System                                      4      0     53    240 1970-01-01 00:00:00 UTC+0000
. 0x822f1020:smss.exe                                 368      4      3     19 2012-07-22 02:42:31 UTC+0000
.. 0x82298700:winlogon.exe                            608    368     23    519 2012-07-22 02:42:32 UTC+0000
... 0x81e2ab28:services.exe                           652    608     16    243 2012-07-22 02:42:32 UTC+0000
.... 0x821dfda0:svchost.exe                          1056    652      5     60 2012-07-22 02:42:33 UTC+0000
.... 0x81eb17b8:spoolsv.exe                          1512    652     14    113 2012-07-22 02:42:36 UTC+0000
.... 0x81e29ab8:svchost.exe                           908    652      9    226 2012-07-22 02:42:33 UTC+0000
.... 0x823001d0:svchost.exe                          1004    652     64   1118 2012-07-22 02:42:33 UTC+0000
..... 0x8205bda0:wuauclt.exe                         1588   1004      5    132 2012-07-22 02:44:01 UTC+0000
..... 0x821fcda0:wuauclt.exe                         1136   1004      8    173 2012-07-22 02:43:46 UTC+0000
.... 0x82311360:svchost.exe                           824    652     20    194 2012-07-22 02:42:33 UTC+0000
.... 0x820e8da0:alg.exe                               788    652      7    104 2012-07-22 02:43:01 UTC+0000
.... 0x82295650:svchost.exe                          1220    652     15    197 2012-07-22 02:42:35 UTC+0000
... 0x81e2a3b8:lsass.exe                              664    608     24    330 2012-07-22 02:42:32 UTC+0000
.. 0x822a0598:csrss.exe                               584    368      9    326 2012-07-22 02:42:32 UTC+0000
 0x821dea70:explorer.exe                             1484   1464     17    415 2012-07-22 02:42:36 UTC+0000
. 0x81e7bda0:reader_sl.exe                           1640   1484      5     39 2012-07-22 02:42:36 UTC+0000

```
Note: __Explorer should not be a parent of anything___

procdump
```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 procdump -p 1640 -D .
Volatility Foundation Volatility Framework 2.6
Process(V) ImageBase  Name                 Result
---------- ---------- -------------------- ------
0x81e7bda0 0x00400000 reader_sl.exe        OK: executable.1640.exe
PS C:\Users\andy.dwyer\Desktop\Memory Analysis>
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> gci   <---- note it is in the directory now


    Directory: C:\Users\andy.dwyer\Desktop\Memory Analysis


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----         3/1/2022   3:38 PM                volatility_2.6_win64_standalone
-a----       10/10/2011  12:42 PM      268435456 0zapftis.vmem
-a----         8/1/2012  11:23 PM      536870912 cridex.vmem
-a----        8/26/2022   1:36 PM          29184 executable.1640.exe
-a----       12/27/2016  10:02 AM       15794079 volatility_2.6_win64_standalone.exe
```
Get the Hash

```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> Get-FileHash .\executable.1640.exe

Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          5B136147911B041F0126CE82DFD24C4E2C79553B65D3240ECEA2DCAB4452DCB5       C:\Users\andy.dwyer\Desktop\Memory Analysis\executable.1640.exe

# Check in virus total
```
# memdump
```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 memdump -p 1640 -D .
Volatility Foundation Volatility Framework 2.6
************************************************************************
Writing reader_sl.exe [  1640] to 1640.dmp
```
Now use sysinternals to extract the sttrings
```
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 memdump -p 1640 -D .
Volatility Foundation Volatility Framework 2.6
************************************************************************
Writing reader_sl.exe [  1640] to 1640.dmp
PS C:\Users\andy.dwyer\Desktop\Memory Analysis> net use *\\live.sysinternals.com\tools
System error 67 has occurred.

The network name cannot be found.

PS C:\Users\andy.dwyer\Desktop\Memory Analysis> net use * \\live.sysinternals.com\tools
Drive Z: is now connected to \\live.sysinternals.com\tools.

The command completed successfully.
```
Now Look at the file using np++

Now Look at connections
```
# connections

PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 connections
Volatility Foundation Volatility Framework 2.6
Offset(V)  Local Address             Remote Address            Pid
---------- ------------------------- ------------------------- ---
0x81e87620 172.16.112.128:1038       41.168.5.140:8080         1484

# conscan: Includes recently closed connections

PS C:\Users\andy.dwyer\Desktop\Memory Analysis> .\volatility_2.6_win64_standalone.exe -f .\cridex.vmem --profile=WinXPSP2x86 connections
Volatility Foundation Volatility Framework 2.6
Offset(V)  Local Address             Remote Address            Pid
---------- ------------------------- ------------------------- ---
0x81e87620 172.16.112.128:1038       41.168.5.140:8080         1484
```
Looking for processes 
* pslist
* pstree
* psscan

Looking for dlls an exe is using
* dlllist
* dlldump

Network Artifacts
* connections
* conscan

Registry Analysis
* hivedump
* hivelist
* dumpregistry





