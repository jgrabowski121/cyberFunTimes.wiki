#### Creating aliases for SSH

1. open terminal using ctrl-alt-t
2. `vim .ssh/config`  
```
Host linops
    HostName 10.50.38.211
    User student
    Port 22
```


#### Enumeration

* Where am I?   
  `hostname -a`
* Who am I?    
  `whoami` / `id`  
* What am I allowed to do?   
  `sudo -l`
* Whats going on?   
  `w`/`who`/`ps -elf`
* What is that? -- TODO
* Why is that happening? -- TODO
* How is that happening? -- TODO 
* Whats in there? 
* IPs   
```
  ifconfig #depricated
  ip addr 
```
* Open ports
```
  netstat -ntlp #depricated
  ss -ntlp
  
  #Need sudo to see the processes
```
* Routes   
  `ip route`

* Check what machines your machine has talked to
```
arp
ip neigh
ip
```
* Firewalls
```
sudo !!
nft list tables
```

### Day 1 Notes:

#### File Structure

`man hier`

/bin  (/usr/bin,/usr/local/bin)
 >contains regular system binaries  

/sbin (/usr/sbin)
 >system binaries <- require `sudo` to use

/home
 >default for a users home directory

/usr 
 >universal system resources
 >Files used by the entire system

/etc
 > Everything that is configurable

/var
 > Files that are likely to change in length   
   i.e, Logs

/boot 
> Directory that is read at boot (Boot-loaders such as Grub)

/dev 
> Streams   
Special Device Files   
Anything the system utilizes

/lib
> Library (like dlls)

/mnt
> reserved for permanently attached external storage

/media
> Removable media

/opt
> Optional (reserved) for files you installed as a user

/run
> Holds info related to a session of the computer running 

/tmp
> Temporary files

/proc
> Processes

#### Users

`/etc/passwrd`

##### Groups
`etc/group`
```
student@lin-ops:~$ cat /etc/group | grep student
sudo:x:27:ubuntu,student #student here uses that group as a secondary GID
student:x:1001:
```
`ls -lisa`   
* Shows permissions and owners   

> u g o
user
group
other

750 student:student
u = 7
g = 5
o = 0

##### SUID 
`find / -perm /4000 2>/dev/null -exec ls -la {} \;`
Will be executed as the user who owns it (such as root)
```
ls -lisa /usr/bin/passwd
12062 60 -rwsr-xr-x 1 root root 59640 Mar 22  2019 /usr/bin/passwd

# The s shows it will be run as root
```
##### SGID
`find / -perm /2000 2>/dev/null -exec ls -la {} \;`
Same as SUID except for groups


##### Sticky Bit
`find / -perm /1000 2>/dev/null -exec ls -la {} \;`
In a given shared directory, any file with sticky bit turned on can only be   
deleted by the person who created the file

#### Getting Help
```
man <command>
man -k <keyword>

<command> --help

apropos <keywords> # search for command by keyword
BUGS

```
##### Search for a commands location
``` 
which
whereis
``` 
Check which shell you are in
```
echo $0
source ./bashrc
```
Check which shells are on the box
`cat /etc/shells`   

##### Count lines in files in a directory
`find . -maxdepth 1 -type f -exec wc -l {} \;`   

##### Find the diff of two files
grep -Fwof file1 file2