Process: A running application

#### View Processes
```
#snapshot of processes
ps -elf 

student@lin-ops:~$ ps -elf
F S UID        PID  PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY          TIME CMD
4 S root         1     0  0  80   0 - 56403 -      Jul25 ?        00:00:27 /sbin/init
1 S root         2     0  0  80   0 -     0 -      Jul25 ?        00:00:00 [kthreadd]
1 I root         4     2  0  60 -20 -     0 -      Jul25 ?        00:00:00 [kworker/0:0H]
1 I root         6     2  0  60 -20 -     0 -      Jul25 ?        00:00:00 [mm_percpu_wq]
1 S root         7     2  0  80   0 -     0 -      Jul25 ?        00:00:00 [ksoftirqd/0]
1 I root         8     2  0  80   0 -     0 -      Jul25 ?        00:00:47 [rcu_sched]
1 I root         9     2  0  80   0 -     0 -      Jul25 ?        00:00:00 [rcu_bh]
1 S root        10     2  0 -40   - -     0 -      Jul25 ?        00:00:05 [migration/0]
5 S root        11     2  0 -40   - -     0 -      Jul25 ?        00:00:07 [watchdog/0]
1 S root        12     2  0  80   0 -     0 -      Jul25 ?        00:00:00 [cpuhp/0]
1 S root        13     2  0  80   0 -     0 -      Jul25 ?        00:00:00 [cpuhp/1]




#live display of processes
top

student@lin-ops:~$ top

top - 12:38:57 up 28 days, 19:26,  1 user,  load average: 0.00, 0.00, 0.00
Tasks: 174 total,   1 running, 123 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.3 us,  0.2 sy,  0.0 ni, 99.5 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  6103212 total,  2519560 free,   540236 used,  3043416 buff/cache
KiB Swap:        0 total,        0 free,        0 used.  5264752 avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                             
12986 student   20   0  693076  52320  26116 S   1.7  0.9   0:30.72 terminator                          
12985 student   20   0  108312   3748   2396 S   1.0  0.1   3:47.93 sshd                                
 1081 root      20   0  301912   5456   4372 S   0.3  0.1   0:45.09 accounts-daemon                     
21030 student   20   0   44552   4020   3368 R   0.3  0.1   0:00.02 top                                 
    1 root      20   0  225612   6564   3900 S   0.0  0.1   0:27.52 systemd                             
    2 root      20   0       0      0      0 S   0.0  0.0   0:00.24 kthreadd                            
    4 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kworker/0:0H                        
    6 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 mm_percpu_wq                        
    7 root      20   0       0      0      0 S   0.0  0.0   0:00.73 ksoftirqd/0                         
    8 root      20   0       0      0      0 I   0.0  0.0   0:47.90 rcu_sched      
```
> In top; press f too add fields, get hierarchical view using shift + v

#### Notable PIDs
* PID 1: init/ systemd
* PID 2: kthreadd


#### PS command
* -N 
> Not option

* -- forest
> Find the parents
```
student@lin-ops:~$ ps -Nlf --ppid 2 --forest
0 S gdm       1857  1587  0  80   0 - 83555 -      Jul25 tty1     00:00:00              \_ /usr/lib/gnom
0 S gdm       1859  1587  0  80   0 - 211644 -     Jul25 tty1     00:00:00              \_ /usr/lib/gnom
4 S root      1370     1  0  80   0 - 18077 -      Jul25 ?        00:00:00 /usr/sbin/sshd -D
4 S root     10332  1370  0  80   0 - 26424 -      Aug15 ?        00:00:00  \_ sshd: student [priv]
5 S student  10425 10332  0  80   0 - 27173 -      Aug15 ?        00:02:54  |   \_ sshd: student@pts/0
0 S student  10426 10425  0  80   0 -  5815 wait   Aug15 pts/0    00:00:00  |       \_ -bash
0 S student  10440 10426  0  80   0 - 172686 poll_s Aug15 pts/0   00:00:06  |           \_ /usr/bin/pyth
0 S student  10459 10440  0  80   0 -  5787 wait   Aug15 pts/1    00:00:00  |               \_ /bin/bash
```
View a certain number (8) of lines before a process
```
student@lin-ops:~$ ps -Nlf --ppid 2 --forest | grep -B 8 ps
0 S student  10677 10459  0  80   0 - 67451 futex_ Aug15 pts/1    00:03:48  |               |   \_ xfreerdp /u:student /v:10.50.39.104 /dynamic-resolution +glyph-cache +clipboard
0 S student  10467 10440  0  80   0 -  5780 poll_s Aug15 pts/2    00:00:00  |               \_ /bin/bash
0 S student  10475 10440  0  80   0 -  5780 poll_s Aug15 pts/3    00:00:00  |               \_ /bin/bash
0 S student  10483 10440  0  80   0 -  5780 poll_s Aug15 pts/4    00:00:00  |               \_ /bin/bash
4 S root     12901  1370  0  80   0 - 26999 -      Aug17 ?        00:00:00  \_ sshd: student [priv]
5 S student  12985 12901  0  80   0 - 27078 -      Aug17 ?        00:03:48      \_ sshd: student@notty
0 S student  12986 12985  0  80   0 - 173269 poll_s Aug17 ?       00:00:32          \_ /usr/bin/python /usr/bin/terminator
0 S student  13006 12986  0  80   0 -  5883 wait   Aug17 pts/5    00:00:00              \_ /bin/bash
0 R student  21037 13006  0  80   0 - 10069 -      12:42 pts/5    00:00:00              |   \_ ps -Nlf --ppid 2 --forest
0 S student  21038 13006  0  80   0 -  3716 pipe_w 12:42 pts/5    00:00:00              |   \_ grep --color=auto -B 8 ps
```
* -- context 4 
> 4 above and 4 below
```
student@lin-ops:~$ ps -Nlf --ppid 2 --forest | grep ps --context=4
4 S root     12901  1370  0  80   0 - 26999 -      Aug17 ?        00:00:00  \_ sshd: student [priv]
5 S student  12985 12901  0  80   0 - 27078 -      Aug17 ?        00:03:48      \_ sshd: student@notty
0 S student  12986 12985  0  80   0 - 173269 poll_s Aug17 ?       00:00:33          \_ /usr/bin/python /usr/bin/terminator
0 S student  13006 12986  0  80   0 -  5883 wait   Aug17 pts/5    00:00:00              \_ /bin/bash
0 R student  21044 13006  0  80   0 - 10069 -      12:45 pts/5    00:00:00              |   \_ ps -Nlf --ppid 2 --forest
0 S student  21045 13006  0  80   0 -  3716 -      12:45 pts/5    00:00:00              |   \_ grep --color=auto ps --context=4
0 S student  16667 12986  0  80   0 -  5807 poll_s Aug19 pts/6    00:00:00              \_ /bin/bash
0 S student  16677 12986  0  80   0 -  5779 poll_s Aug19 pts/7    00:00:00              \_ /bin/bash
0 S student  16686 12986  0  80   0 -  5779 wait   Aug19 pts/8    00:00:00              \_ /bin/bash
0 S student  17046 16686  0  80   0 - 11767 poll_s Aug19 pts/8    00:00:00                  \_ ssh andy.dwyer@10.50.27.97
```
#### htop
> F5: Tree  
  F2: Change fields

### Notes 
Kernel Space processes have access to everything
User space processes have a small pooled of reserved memory (wont bring down the whole system if it dies)

#### Process Ownership, EUID, RUID
##### EUID: Effective user ID
Defines the access rights for a process
##### RUID Real user ID
Who initiated a process
- The user that can kill a process

##### User
An entity that can run processes and own files

##### System Calls
An interaction between a process and the kernel
###### fork()
The kernel creates a nearly identical copy of the process
Capital C in chron is a child process (chronjob running)

###### exec() 
When a process calls exec(program), the kernel starts program, replacing the current process

###### Orphan process
* Parent process exited -> adopted by sbin/init or intid
  * All daemons are orphans
  * disown -a && exit #close a shell/terminal and force all children to be adopted

###### Zombie (defunct) 
* Completed process that is waiting on parent to ack or term
* Cant be terminated with kill
* Will have a 'Z' in the field
* Locate using htop in tree view



Set the max processes a user can run to x  
(prevent a fork bomb)  
`ulimit -u x`  

#### Daemons (Services)
* Program that runs as a background process
* All daemons are orphans
* Can be used for persistence (chronjobs)
`ps --ppid 1 -lf` <---- view all daemons

#### Jobs
```
`jobs` Display list of jobs running in the background
`kill %<job number>` Terminate by job #
`[ctrl-z]` or `kill -19` stop / suspend the job
`kill -9 <PID>` or `pkill -9 <process name>`
```
#### Cron Jobs
* Checks the directories /var/spool/cron, /etc/cron.d and the file /etc/crontab  
  once a min and executes matches

* Two types of Cron jobs
  * System Cron Jobs
    * Run as root
    * Perform system-wide maintenance tasks
    * Controlled by /etc/crontab

  * User cron jobs
    * Use `crontab` command to create user cron jobs
      * -e # edit my jobs
      * -l # list my jobs
      * sudo crontab -l -u <username> #list jobs for another user 
      * sudo crontab -e -u <username> #edit jobs for another user
    * Located in: `var/spool/cron/crontabs/<user>`
  
>Run with the permissions of the owner of the crontab file

#### Proc dir
```
student@lin-ops:~$ la /proc
1      1067   12901  1587   1824   201    22   38   47   acpi         kallsyms      schedstat
10     10677  12985  16     1826   20715  230  385  48   buddyinfo    kcore         scsi
100    1078   12986  1618   1827   20783  24   39   49   bus          key-users     self
102    1079   12999  1656   1828   20807  25   4    52   cgroups      keys          slabinfo
103    1081   13     16667  1829   20951  26   40   53   cmdline      kmsg          softirqs
10332  1082   13000  16677  1830   20986  27   41   54   consoles     kpagecgroup   stat
10334  1083   13006  16686  1831   20998  28   42   6    cpuinfo      kpagecount    swaps
10335  1093   1359   17046  1832   21     30   43   688  crypto       kpageflags    sys
104    11     1365   1721   1839   21000  300  432  698  devices      loadavg       sysrq-trigger
10425  1100   137    1734   1844   21008  31   44   7    diskstats    locks         sysvipc
10426  111    1370   1739   1851   21051  32   441  8    dma          mdstat        thread-self
```
#### Check what files a process utilizes
```
student@lin-ops:~$ sudo lsof -p 10332
COMMAND   PID USER   FD   TYPE             DEVICE SIZE/OFF   NODE NAME
sshd    10332 root  cwd    DIR                8,1     4096      2 /
sshd    10332 root  rtd    DIR                8,1     4096      2 /
sshd    10332 root  txt    REG                8,1   790952  22055 /usr/sbin/sshd
sshd    10332 root  mem    REG                8,1    14464   9270 /lib/x86_64-linux-gnu/security/pam_env.so
sshd    10332 root  mem    REG                8,1    22872   9280 /lib/x86_64-linux-gnu/security/pam_limits.so
sshd    10332 root  mem    REG                8,1    10312   9284 /lib/x86_64-linux-gnu/security/pam_mail.so
                        
                                                                                                     ...
# Don't look at those above this (cwd, rtd, txt, mem)                                                                             
...
sshd    10332 root    0r   CHR                1,3      0t0      6 /dev/null
sshd    10332 root    1u   CHR                1,3      0t0      6 /dev/null
sshd    10332 root    2u   CHR                1,3      0t0      6 /dev/null
sshd    10332 root    3u  IPv4             757151      0t0    TCP lin-ops:ssh->192.168.241.193:60346 (ESTABLISHED)
sshd    10332 root    4u  unix 0xffff9a9634e6ac00      0t0 756129 type=DGRAM
sshd    10332 root    5u   CHR                5,2      0t0     87 /dev/ptmx
sshd    10332 root    6u  unix 0xffff9a962f35d400      0t0 756198 type=STREAM
sshd    10332 root    7w  FIFO               0,24      0t0    645 /run/systemd/sessions/653.ref
student@lin-ops:~$ 
```
#### View services on systemd
```
  student@lin-ops:~$ systemctl --type service
  UNIT                                 LOAD   ACTIVE SUB     DESCRIPTION                               
  accounts-daemon.service              loaded active running Accounts Service                          
  apparmor.service                     loaded active exited  AppArmor initialization                   
  apport.service                       loaded active exited  LSB: automatic crash report generation    
  atd.service                          loaded active running Deferred execution scheduler              
  auditd.service                       loaded active running Security Auditing Service                 
  blk-availability.service             loaded active exited  Availability of block devices             
  cloud-config.service                 loaded active exited  Apply the settings specified in cloud-confi
  cloud-final.service                  loaded active exited  Execute cloud user/final scripts          
  cloud-init-local.service             loaded active exited  Initial cloud-init job (pre-networking)   
  cloud-init.service                   loaded active exited  Initial cloud-init job (metadata service cr
 ```

##### Look for timers
```
student@lin-ops:~$ systemctl --type timer
UNIT                         LOAD   ACTIVE SUB     DESCRIPTION                           
anacron.timer                loaded active waiting Trigger anacron every hour            
fstrim.timer                 loaded active waiting Discard unused blocks once a week     
motd-news.timer              loaded active waiting Message of the Day                    
systemd-tmpfiles-clean.timer loaded active waiting Daily Cleanup of Temporary Directories

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.

4 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```
#### Persistence on Reboot 
`cat /etc/inittab`


    1  1678 root       20   0  4028  1056   988 S  0.0  0.1  0:02.49 /sauron    
 1678  4897 root       20   0  4028   640   580 S  0.0  0.0  0:00.00 /usr/local/bin/thenine
 4897  4898 root       20   0  4160    68     0 S  0.0  0.0  0:00.00 ________Nazgul________
 4898  4899 root       20   0     0     0     0 Z  0.0  0.0  0:00.00 thenine



 8216 root       20   0 21776  3468  3204 S  0.0  0.1  0:00.00 ├─ /bin/bash -c netcat -lp 3389 < /tmp/NMAP_all_hosts.txt
 8227 root       20   0 13600  1120  1016 S  0.0  0.0  0:00.00 │  └─ netcat -lp 3389

