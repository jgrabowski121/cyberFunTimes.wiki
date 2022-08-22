#### Process
A Program that executes

#### Discover Hidden Processes
`Get-Process SMSS,CSRSS,LSASS | Sort -Property Id`
`Get-Process | Select Name, Id, Description | Sort -Property Id`

`Get-CimInstance win32_process`
`tasklist`
`taskmgr`

svchost is the process that hosts all services

Process requires interaction  
Service runs in the background with minimal or no interaction  
Dynamic Link Library: Contains build in commands/ API. Contains pointers to resources that are used by other functions  
