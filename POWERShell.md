### Day 1 notes
```
-Force
-ErrorAction  <Continue> <Ignore> <Inquire> <SilentlyContinue> <Stop> <Suspend>
```
#### man
```
man update-help
get-help update-help
> 
NAME
    Update-Help
    
SYNOPSIS
    Downloads and installs the newest help files on your computer.
    
    
SYNTAX
    Update-Help [[-Module] <System.String[]>] [[-UICulture] <System.Globalization.CultureInfo[]>] [-Credential 
    <System.Management.Automation.PSCredential>] [-Force] [-FullyQualifiedModule <Microsoft.PowerShell.Commands.ModuleSpecification[]>] [-LiteralPath 
    <System.String[]>] [-Recurse] [-UseDefaultCredentials] [-Confirm] [-WhatIf] [<CommonParameters>]
    
    Update-Help [[-Module] <System.String[]>] [[-SourcePath] <System.String[]>] [[-UICulture] <System.Globalization.CultureInfo[]>] [-Credential 
    <System.Management.Automation.PSCredential>] [-Force] [-FullyQualifiedModule <Microsoft.PowerShell.Commands.ModuleSpecification[]>] [-Recurse] 
    [-UseDefaultCredentials] [-Confirm] [-WhatIf] [<CommonParameters>]
    
    
DESCRIPTION
    The `Update-Help` cmdlet downloads the newest help files for PowerShell modules and installs them on your computer. You need not restart PowerShell to 
    make the change effective. You can use the `Get-Help` cmdlet to view the new help files immediately.
    
    `Update-Help` checks the version of the help files on your computer. If you don't have help files for a module or if your help files are outdated, 
    `Update-Help` downloads the newest help files. The help files can be downloaded and installed from the internet or a file share.
    
    Without parameters, `Update-Help` updates the help files for modules in the session and for all installed modules that support Updatable Help. Modules 
    that are installed but not loaded in the current session are included. PowerShell modules are stored in a location listed in the `$env:PSModulePath` 
    environment variable. For more information, see about_Updatable_Help (./About/about_Updatable_Help.md).
    
    You can use the Module parameter to update help files for a particular module. Use the UICulture parameter to download help files in multiple 
    languages and locales.
    
    You can also use `Update-Help` on computers that aren't connected to the internet. First, use the `Save-Help`cmdlet to download help files from the 
    internet and save them in a shared folder that's accessible to the system not connected to the internet. Then use the SourcePath parameter of 
    `Update-Help` to download the updated help files from the shared and install them on the computer.
    
    You can automate help updates by adding the `Update-Help` cmdlet to your PowerShell profile. By default, `Update-Help` runs only one time per day on 
    each computer. To override the once-per-day limit, use the Force parameter.
    
    The `Update-Help` cmdlet was introduced in Windows PowerShell 3.0.
    
    > [!IMPORTANT] > `Update-Help` requires administrative privileges. > > You must be a member of the Administrators group on the computer > to update 
    the help files for the core PowerShell modules. > > To download or update the help files for modules in the PowerShell > installation directory 
    (`$PSHOME\Modules`), including the PowerShell > Core modules, start PowerShell by using the Run as administrator option. > For example: `Start-Process 
    powershell.exe -Verb RunAs`. > > You can also update help files by using the Update Windows PowerShell Help > menu item in the Help menu in Windows 
    PowerShell Integrated Scripting > Environment (ISE). > > The Update Windows PowerShell Help item runs an `Update-Help` cmdlet > without parameters. > 
    To update help for modules in the `$PSHOME` directory, > start Windows PowerShell ISE by using the Run as administrator option.
    

RELATED LINKS
    Online Version: https://docs.microsoft.com/powershell/module/microsoft.powershell.core/update-help?view=powershell-5.1&WT.mc_id=ps-gethelp
    Get-Culture 
    Get-Help 
    Get-Module 
    Get-UICulture 
    Start-Job 
    Save-Help 

REMARKS
    To see the examples, type: "get-help Update-Help -examples".
    For more information, type: "get-help Update-Help -detailed".
    For technical information, type: "get-help Update-Help -full".
    For online help, type: "get-help Update-Help -online"
```
#### Function Parameters 
```
$input Enumerates all input passed to a function

$_ Contains the current object in the pipeline object
$args Contains an array of undeclared variables

$PROFILE contains the full path of the PS profile for the current user and the current host application

$null
$true
$false
#Environmental vars are owned and maintained by the OS
PS C:\windows\system32> $env:HOMEPATH
\Users\student
```
```
Get-ChildItem -path C:\ -recurse -filter *.pf -name
# Switch Parameter: Boolean in nature. When used, the parameter is turned on
# otherwise its off by default
# -recurse

Get-ChildItem C:\ -recurse -filter *.pf -name C:\
Get-ChildItem C:\ -recurse -filter *.pf C:\ -name
# the path is positional so both of these are valid

get-service -name power,Dnscache

PS C:\windows\system32> get-service -name power,Dnscache

Status   Name               DisplayName                           
------   ----               -----------                           
Running  Dnscache           DNS Client                            
Running  Power              power  

```
```
Get-Command -noun *item*
Get-Command -verb get
Get-Command fire*

PS C:\windows\system32> Get-Command get-*fire*

CommandType     Name                                               Version    Source                                                                       
-----------     ----                                               -------    ------                                                                       
Function        Get-NetFirewallAddressFilter                       2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallApplicationFilter                   2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallDynamicKeywordAddress               2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallInterfaceFilter                     2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallInterfaceTypeFilter                 2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallPortFilter                          2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallProfile                             2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallRule                                2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallSecurityFilter                      2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallServiceFilter                       2.0.0.0    NetSecurity                                                                  
Function        Get-NetFirewallSetting                             2.0.0.0    NetSecurity               
```
#### Activity 1: Find Cmdlets
```
#Q1 Ensure that you have the latest copy of help by updating your help system.

> update-help -Force

#Q2 Which cmdlets deal with the viewing/manipulating of processes?

> get-command *process*
> get-command -noun process
                                          
Cmdlet          ConvertTo-ProcessMitigationPolicy                  1.0.12     ProcessMitigations                                       
Cmdlet          Debug-Process                                      3.1.0.0    Microsoft.PowerShell.Management                          
Cmdlet          Enter-PSHostProcess                                3.0.0.0    Microsoft.PowerShell.Core                                
Cmdlet          Exit-PSHostProcess                                 3.0.0.0    Microsoft.PowerShell.Core                                
Cmdlet          Get-Process                                        3.1.0.0    Microsoft.PowerShell.Management                          
Cmdlet          Get-ProcessMitigation                              1.0.12     ProcessMitigations                                       
Cmdlet          Get-PSHostProcessInfo                              3.0.0.0    Microsoft.PowerShell.Core                                
Cmdlet          Set-ProcessMitigation                              1.0.12     ProcessMitigations                                       
Cmdlet          Start-Process                                      3.1.0.0    Microsoft.PowerShell.Management                          
Cmdlet          Stop-Process                                       3.1.0.0    Microsoft.PowerShell.Management                          
Cmdlet          Wait-Process

#Q3 Display a list of services installed on your local computer.
> get-service

#Q4 What cmdlets are used to write or output objects or text to the screen?

    Write-Debug 
    Write-Error 
    Write-Host 
    Write-Information 
    Write-Progress 
    Write-Verbose 
    Write-Warning

#Q5 What cmdlets can be used to create, modify, list, and delete variables?

Cmdlet          Clear-Variable                                     3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Get-Variable                                       3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          New-Variable                                       3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Remove-Variable                                    3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Set-Variable                 

#Q6 What cmdlet can be used, other than Get-Help, to find and list other cmdlets?

> man <cmdlets>

#Q7 Find the cmdlet that is used to prompt the user for input.
> read-host

```
#### Alias
```
# Note: Alias is only good for the current PS sessionex

#create alias
set-alias dora explorer.exe

delete alias
del alias:dora
```
#### Activity 2
```
# Q1 Display a list of running processes.
get-process


# Q2 Display a list of all running processes that start with the letter "s".
Get-Process s*

# Q3 Find the cmdlet and its purpose for the following aliases:

#a. gal
> get-alias gal
NAME
    Get-Alias
    
SYNOPSIS
    Gets the aliases for the current session.

#b. dir
> get-alias dir
NAME
    Get-ChildItem
    
SYNOPSIS
    Gets the items and child items in one or more specified locations.

#c. echo
NAME
    Write-Output
    
SYNOPSIS
    Writes the specified objects to the pipeline. If `Write-Output` is the last command in the pipeline, the objects are displayed in 
    the console.
    

#d. ?
Where-Object

#e. %
ForEach-Object

#f ft
format-table


# Q4 Display a list of Windows Firewall Rules.
show-netFirewallRule

# Q5 Create a new alias called "gh" for the cmdlet "Get-Help"

set-alias gh get-help
```

#### Variables
```
        Python    Bash    PoSh
init    var       var     $var
call    var       $var    $var
```
```
PS C:\windows\system32> $var1,$var2 = 65535,-1

PS C:\windows\system32> $var1
65535

PS C:\windows\system32> $var2
-1

PS C:\windows\system32> 
```
```
PS C:\windows\system32> $var3,$var4,$var5 = 3

PS C:\windows\system32> $var3
3
```
```
PS C:\windows\system32> Get-Variable var1

Name                           Value                                      `                                                             
----                           -----                                                                                                   
var1                           65535   

# delete a variable
del variable:var1

```
###### Typecasting
```
PS C:\windows\system32> $int = "sumthing"
PS C:\windows\system32> $int
sumthing

PS C:\windows\system32> $int.GetType().name
String

PS C:\windows\system32> $int = 4
PS C:\windows\system32> $int.GetType().name
Int32

PS C:\windows\system32> [int]$int2 = 42
PS C:\windows\system32> $int2.GetType().name
Int32

#### Commoon typecasts
[int]
[string]
[array]

PS C:\windows\system32> [int]0xFF
255
```

#### ACTIVITY 3: Variables

. Create a variable called "var1" that holds a random number between 25-50.

. Create a variable called "var2" that holds a random number between 1-10.

. Create a variable called "sum" that holds the sum of var1 and var2.

. Create a variable called "sub" that holds the difference of var1 and var2.

. Create a variable called "prod" that holds the product of var1 and var2.

. Create a variable called "quo" that holds the quotient of var1 and var2.

. Replace the variables in text with their values in the following format:
.. "var1" + "var2" = "sum"

. Replace the variables in text with their values in the following format:
.. "var1" - "var2" = "sub"

. Replace the variables in text with their values in the following format:
.. "var1" * "var2" = "prod"

. Replace the variables in text with their values in the following format:
.. "var1" / "var2" = "quo"
```
# Create a variable called "var1" that holds a random number between 25-50.
$var1 = Get-Random -Minimum 25 -Maximum 50

# Create a variable called "var2" that holds a random number between 1-10.
$var2 = Get-Random -Minimum 1 -Maximum 10 

# Create a variable called "sum" that holds the sum of var1 and var2.
$sum = $var1 + $var2

# Create a variable called "sub" that holds the difference of var1 and var2.
$sub = $var1-$var2

# Create a variable called "prod" that holds the product of var1 and var2.
$prod = $var1 * $var2

# Create a variable called "quo" that holds the quotient of var1 and var2.
$quo = $var1 / $var2

# Replace the variables in text with their values in the following format:
# "var1" + "var2" = "sum"
Write-Host $var1 + $var2 = $sum

# Replace the variables in text with their values in the following format:
# "var1" - "var2" = "sub"
Write-Host $var1 - $var2 = $sub

# Replace the variables in text with their values in the following format:
# "var1" * "var2" = "prod"
Write-Host $var1 * $var2 = $prod
```
#### Arrays
```
# Empty array
$array = @()
[array]$blank_array = ""

# Initialized Array
$number_arr = 4,5,6

# Check if array is iempty
if ( $array.count -eq 0 ) { write-host "Empty" }

# Check if it is an array
$array.GetType().basetype.name
$x = "waifu for lifu"

$array -is [array]
>True

$x -is [array]
False

$number_arr.count
3
```
###### Polymorphic Arrays
```
$poly_arr = (Get-ComputerInfo) , "help me, im trapped" , 6472
$poly_arr.count
> 3 # note the result of the command is one element in the array

$poly_arr[1]
> help me, im trapped
```
###### Sequential numbers
```
$seq_nums= 4..50
$seq_nums[-1]
50
$seq_nums[1,48,20,4]
```
###### Jagged Arrays
```
# PS Interp
{@,!,{1,2,3},#}

Human View
#,$null,$null,
!,$null,$null,
1,     1,   3,
#,#null,$null,

$nested[2] = 1,2,3
$nested[3][1] = 2
```
#### Activity 4
Reverse Arrays

* Create an *array* containing a range with a random starting and stopping point.  The _starting point_ will be a random number from -10 through 0.  
The _ending point_ will be a random number from 1 through 20.  

[NOTE]
For example, if the first random number is -3, and the second random number is 2, your *array* will be -3, -2, -1, 0, 1, 2 

* Create a *variable* that contains the contents of the _array_ in _reverse_

[NOTE]
Using the above example, your *reversed array* will be 2, 1, 0, -1, -2, -3

```
$start =  Get-Random -Minimum -10 -Maximum 0
$end =  Get-Random -Minimum 1 -Maximum 20

$array = $start..$end

$rever_array=@()

echo $array
echo ""

for ($i = 0; $i -lt $array.length; ++$i) {
$rever_array += $array[$array.Length -1 - $i]
}

echo $rever_array
```