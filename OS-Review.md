0. Pick the correct answer   

### Linux
Process validity: Why is it happening?

* Where am I?
* Who am I?
* What can I do? `sudo -l`  
* Whats going on?
* What is that?
* Why is that happening?
* How is that happening?
* Whats in there?

* Network 
  * `netstat`  
  * `sudo ss -ntlp`  
    * n port number
    * t tcp
    * l listening
    * p process
    >If you notice an odd port you can investigate using top/htop/ps -elf
  * `htop` tree view  
If PID of 1 look for services
/lib/systemd/system
/etc/systemd/system  
For ps use --forest  

### Persistence 
cronjobs  
* You will see a capitol C
* `sudo crontab -l -u <username>`  
* Check for jobs
  * `/var/spool/cron/crontabs` ->> user cronjobs  
  * If owned by root check;
    * `/etc/crontabs`  
    * `/etc/cron.d`  
    * ` var/spool/cron/crontabs`  

timers

init (system5)

configuration files
* /etc/bash_rc -> interactive non-login shells  
* ~/.bashrc   
* ~/.bash_profile  
* /etc/profile -> system wide for interactive login shells  
* ~/.profile  
* /etc/profile.d  
 __Should I raise my hand?? -->>> YES__

### Windows
* Look for strange ports
* tcpview ->> if you have sysinternals

Sysinternals
```
PS C:\> net use * http://live.sysinternals.com
Drive X: is now connected to http://live.sysinternals.com.

The command completed successfully.

PS C:\> Get-PSDrive

Name           Used (GB)     Free (GB) Provider      Root                                                                                                                                                                    CurrentLocation
----           ---------     --------- --------      ----                                                                                                                                                                    ---------------
Alias                                  Alias
C                  16.51         15.48 FileSystem    C:\
Cert                                   Certificate   \
Env                                    Environment
Function                               Function
HKCU                                   Registry      HKEY_CURRENT_USER
HKLM                                   Registry      HKEY_LOCAL_MACHINE
Variable                               Variable
WSMan                                  WSMan
X                  16.51         15.48 FileSystem    \\live.sysinternals.com\DavWWWRoot
Y                   7.74         24.26 FileSystem    \\file-server\warrior share
y                   7.74         24.26 FileSystem    \\file-server\warrior share
Z                  16.51         15.48 FileSystem    \\live.sysinternals.com\tools
z                  16.51         15.48 FileSystem    \\live.sysinternals.com\tools
```
`netstat -anb`  
`Get-NetTCPConnection`  

Check Process
* `Get-Process`  
  * Get all info 
    Get-Process svchost | select name,id,path

```
PS C:\> Get-Process svchost |select name,id,path

Name      Id Path
----      -- ----
svchost    8 C:\windows\System32\svchost.exe
svchost  752 C:\windows\system32\svchost.exe
svchost  760 C:\windows\System32\svchost.exe
svchost  784 C:\windows\system32\svchost.exe
svchost  804 C:\windows\system32\svchost.exe
```
Process Explorer
Autoruns
taskmanager

#### Logging
* Recycle bin
  * Get-ItemProperty 
* bam
* prefetch
* jump table
* user assist

#### Registry
* reg query
* get-item

#### Scheduled task
* Task scheduler ->> Do not look in Microsoft section
* autoruns (sysinternals)

#### Profiles
All Users, All Hosts | $PsHome\Profile.ps1
-- | --
All Users, Current Host | $PsHome\Microsoft.PowerShell_profile.ps1
Current User, All Hosts | $Home\[My]Documents\Profile.ps1
Current User, Current Host | $Home\[My ]Documents\WindowsPowerShell\Profile.ps1

>Check with text-path

Mechanism: What caused it to kick off (example in a run key)
* Do not look in drivers  
* Do not look in DLLs  
* Do not look in strings of DLLs  
* Do not look in binaries  
* You __Can__ look at .txt files and scripts  
