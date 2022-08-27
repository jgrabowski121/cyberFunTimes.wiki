#### Process
A Program that executes

#### Discover Hidden Processes  
`Get-Process SMSS,CSRSS,LSASS | Sort -Property Id`   
`Get-Process | Select Name, Id, Description | Sort -Property Id`   
`Get-CimInstance Win32_Process | where -Property Name -Like *LSASS* | select *`   

`Get-CimInstance win32_process`  
`tasklist`  
`taskmgr`

#### View Handles  
`Get-Process -Name lsass | select -ExpandProperty modules`  
`Get-Process -Name lsass | select -ExpandProperty modules | Out-File C:\Users\andy.dwyer\Desktop    \handles.txt -Width 4096`   
`Get-Process -Name lsass | select -ExpandProperty modules | Format-Table`   
>Use get-process to view where it is coming from  

##### Priority Levels
`Get-Process | Select Name, Priorityclass`  
`Tasklist /m`

#### View hidden services
`win32_service`
`get-service`
```
sc.exe   
PS C:\windows\System32> sc.exe showsid power

`svchost.exe -k` Legitimate  


NAME: power
SERVICE SID: S-1-5-80-2343416411-2961288913-598565901-392633850-2111459193
STATUS: Active
```
>Must use the service name

svchost is the process that hosts all services

Process requires interaction  
Service runs in the background with minimal or no interaction  
Dynamic Link Library: Contains build in commands/ API. Contains pointers to resources that are used by other functions

#### Scheduled Tasks
schtasks /query | more  
Get-ScheduledTask | Select * | Select -First 5

```
PS C:\windows\System32> sc.exe showsid power

NAME: power
SERVICE SID: S-1-5-80-2343416411-2961288913-598565901-392633850-2111459193
STATUS: Active
```
#### View all processes
```
#Not sorted
Get-Process

#Sorted by PID
Get-Process | Sort -Property Id | more

#View all processes, but sort by PID and show properties I define
Get-Process | Select Name, Id, Description | Sort -Property Id | more

#View only the processes I define and sort by PID
Get-Process SMSS,CSRSS,LSASS | Sort -Property Id

#View the modules and DLLs used by a specific process at a specific file location
Get-Process chrome | foreach {$a} {$_.modules} | more
Get-Process -Name "*chrome*" | Select-Object -ExpandProperty Modules | more

#View only modules used by a chrome with "chrome" in the name at a given file location
Get-Process chrome | foreach {$a} {$_.modules} | Where-Object ModuleName -like '*chrome*' | more
Get-Process -Name "*chrome*" | Select-Object -ExpandProperty Modules | Where-Object ModuleName -like '*chrome*' | more

#Pipe it to the following to see the full file name
ft -wrap

#View all Win32 services
Get-Ciminstance Win32_service | Select Name, Processid, Pathname | more

```

#### Scheduled Tasks

```
#View all properties of the first scheduled task
Get-ScheduledTask | Select * | select -First 1


schtasks.exe /query /tn <task_name> /v /fo list
```

* Task Scheduler
* Autoruns
  * Reg Keys used for autorun  
```
HKLM\Software\Microsoft\Windows\CurrentVerstion\Run  <--- Local Machine
HKLM\Software\Microsoft\Windows\CurrentVerstion\RunOnce
HKLM\System\CurrentControlSet\Services

HKCU\Software\Microsoft\Windows\CurrentVerstion\Run   <--- Current User
HKCU\Software\Microsoft\Windows\CurrentVerstion\RunOnce


HKU\<sid>\Software\Microsoft\Windows\CurrentVerstion\Run <--- Specific User
HKU\<sid>\Software\Microsoft\Windows\CurrentVerstion\RunOnce

#Adjust the order in which services are loaded
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\ServiceGroupOrder
HKEY_LOCAL_MACHINE\CurrentControlSet\Control\GroupOrderList

```
```
netstat -anop
Get-NetTCPConnection
```
#### Sysinternals
* ProcessExplorer
  * this is colour coder 
  * Procmon.exe
* Autorun  
  * Scans the registry to look for entries for persistence

* _The registry will not say "File not found"_

* Process explorer
* tcpview64.exe

Check permissions of a file

```
Find effective permissions (sysinternals)  

UAC: User account control
 * GUI Only
* Registry Key

```
Registry Key for UAC:
```
"HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
```