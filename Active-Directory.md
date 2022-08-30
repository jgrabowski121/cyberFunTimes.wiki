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