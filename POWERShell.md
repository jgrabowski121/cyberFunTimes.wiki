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
###ACTIVITY: Find Cmdlets
```
Ensure that you have the latest copy of help by updating your help system.

> update-help -Force

Which cmdlets deal with the viewing/manipulating of processes?

> get-command *process*
                                          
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

Display a list of services installed on your local computer.
> get-service

What cmdlets are used to write or output objects or text to the screen?

    Write-Debug 
    Write-Error 
    Write-Host 
    Write-Information 
    Write-Progress 
    Write-Verbose 
    Write-Warning

What cmdlets can be used to create, modify, list, and delete variables?

Cmdlet          Clear-Variable                                     3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Get-Variable                                       3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          New-Variable                                       3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Remove-Variable                                    3.1.0.0    Microsoft.PowerShell.Utility                             
Cmdlet          Set-Variable                 

What cmdlet can be used, other than Get-Help, to find and list other cmdlets?

> man <cmdlets>

Find the cmdlet that is used to prompt the user for input.
> read-host

```
