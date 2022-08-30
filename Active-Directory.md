#### Commands 

```
get-module ActiveDirectory
get-command -module ActiveDirectory
Get-ADGroupMember
Get-ADGroupMember -Identity "Domain Admins" 
Get-ADGroup -filter | select name, groupcategory, groupscope 
Get-ADGroupMember -Identity "Domain Admins" -Recursive 
Get-ADGroupMember -Identity "Domain Admins" -Recursive | measure
```

#### Group Policy Object Queries
```
gpresult

Get-GPResultantSetOfPolicy
```
#### PowerShell AD Commands

* (VERB)-AD(NOUN)
  * Examples 
    * Get-ADUser
    * New-ADUser -Name "Bad Guy" -PasswordNotRequired 1 -Path "OU=3RD LPT,OU=CCO,OU=3RDBN,OU=WARRIORS,DC=ARMY,DC=WARRIORS"


```
S C:\Users\andy.dwyer> get-aduser -filter * -properties * | select -first 1


AccountExpirationDate                :
accountExpires                       : 0
AccountLockoutTime                   :
AccountNotDelegated                  : False
adminCount                           : 1
AllowReversiblePasswordEncryption    : False
AuthenticationPolicy                 : {}
AuthenticationPolicySilo             : {}
BadLogonCount                        : 0
badPasswordTime                      : 132947965475097962
badPwdCount                          : 0
CannotChangePassword                 : False
CanonicalName                        : army.warriors/Users/Administrator
Certificates                         : {}
City                                 :
CN                                   : Administrator
codePage                             : 0
Company                              :
CompoundIdentitySupported            : {}
Country                              :
countryCode                          : 0
Created                              : 2/24/2022 9:33:43 PM
createTimeStamp                      : 2/24/2022 9:33:43 PM
Deleted                              :
Department                           :
Description                          : Built-in account for administering the computer/domain
DisplayName                          :
DistinguishedName                    : CN=Administrator,CN=Users,DC=army,DC=warriors
Division                             :
DoesNotRequirePreAuth                : False
dSCorePropagationData                : {2/24/2022 9:57:29 PM, 2/24/2022 9:57:28 PM, 2/24/2022 9:35:16   
                                       PM, 1/1/1601 6:12:16 PM}
EmailAddress                         :
EmployeeID                           :
EmployeeNumber                       :
Enabled                              : True
Fax                                  :
GivenName                            :
HomeDirectory                        :
HomedirRequired                      : False
HomeDrive                            :
HomePage                             :
HomePhone                            :
Initials                             :
instanceType                         : 4
```
```
S C:\Users\andy.dwyer> get-aduser -filter * -properties * | where { $_.AllowReversiblePasswordEncryptio
n-eq $true} | select name     

name
----
Alice.Brandywine
```
```
PS C:\Users\andy.dwyer> get-aduser -filter * -properties * | where { $_.PasswordNotRequired -eq $true} | s
elect name

name
----
Guest
```
```
PS C:\Users\andy.dwyer> search-adaccount -accountexpired | select name
        
name
----
Eddie.Sanchez
Belen.Mullins
Carleigh.Sherman
Autumn.Odonnell
Karsyn.Bradshaw
Noah.Rowe
Madden.Mcgee
Milton.Ayers
Jabari.Barajas
Giovani.Mack
James.Dean
Kenzie.Dickerson
Bryce.Fitzgerald
Jamar.Hogan
Micheal.Paul
Van.Norris
```

`get-aduser -filter * -properties * | where { $_.name -property "*<pattern>*" } 
| select name <property>`   






