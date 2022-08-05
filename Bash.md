### Help Tools

##### explainbash.com  

##### man pages

```
#> man bash
#  prints out the bash manual
#  g top
#  G bottom
#  / search for a patterns
#    n next instance of match
```

`# curl cheat.sh/grep`

### shortcuts
* up arrow
* ctrl-p up in history
* ctrl-n down in history
* ctrl-l clears the terminal
* alt-b back by a word
* alt-f forward a word
* ctrl-u delete everything left of the cursor
* history > ! <#> //will rerun the command with index <#>

### common commands

***
#### touch
create a file
```
touch <-m>    
-m (only modification time)
touch <filename1> -r <filename2> 
touch -t CCYYMMDDHHMM.SS
```
#### file <filename>
attempts to read a file
#### ls -la
shows files with timestamp
#### manipulate the timestamp
#### cp
#### mv
#### rm *.txt
will remove any .txt files
 
##### ls
* blue: Dir 
* green: executable
##### ls -s <file> <file2>
creates a symbolic link from file2 to file1
##### ln file hardlink
creates a hardlink to file: if orig file is removed the hardlink will remain  
must be on the same hard drive
```
touch <-m>    
-m (only modification time)
touch <filename1> -r <filename2> 
touch -t CCYYMMDDHHMM.SS
```
#### filepaths
* ~/ represents your home directory
* . current dir
* .. back one dir
* pwd print current location in the file path
* whoami current user
* hostname

#### Variables
* declaration $
* ls -lisa shows hidden files
* $/HOME/bash.rc contains users system startup variables/ alias
#### Locating on our system
* locate <key>
* whereis man > returns a filepath
* find -name bad.txt > will be specific (can use *)
* find -iname > case insensitive
* find / -iname > will start at root
* find -type f -name bad* > will search for a file
* find -mtime 2 > modified within two days
* find -empty > shows empty files in current dir
* find -executable
* find / -maxdepth 2 (current + 1 subdir)

#### print
~/BASH$ find ./ -iname "*.txt" -printf "%i %file\n"  
    %i inode  
    %f filename

#### exec
`find ./ -type -d ls -l {};`  

`touch ./find/{1..10}.txt`  
> creates 1.txt - 9.txt  

`find ./find/ ~ -name *.txt`  
 find everything specifying what you dont want  

> returns everything that is not a .txt  

#### grep
searches for a pattern and returns it

#### egrep
> -i ignore case

cat /etc/passwd | egrep -o "/home/.*"
> prints the match and anything that follows

cat /etc/passwd | egrep ":[0-9]{5}"
> includes 5 digits
-C<#> print lines above and below
-A after
-Before

#### cut
tail /etc/psswd | cut -d: 01

#### & 
sends to the background

#### ; 
> Equivalent of hitting enter and putting the code on the next line  

#### / 
> continue text on the same line

#### || 
> or

#### && 
> and
#### >
> replace
#### >> 
> append


### File Streams
```
1> std in  
2> std out  
3> std err  
```
### awk
`awk '{print NR,$0}' coffee.txt`  
prints contents with line numbers  
`awk 'NR==3, NR==8 {print NR,$0}` coffee.txt  # prints lines 3-8`

`tail /etc/passwd | awk -F: '{print $NF}' > NF prints the last field, -F: delimits by :`  

`ls -l  $HOME/CUT/ | cut -d' ' -f6-9 | awk -F' ' 'BEGIN {OFS=":"}{print $1,$2,$3}'`  
> break it apart and join back together  

`sort -o ~/bevSorted ~/beverages`  
> output to bevSorted   

### sed
```
sed 's/tes/coffee` tea.txt # first instance of tea on each line
sed 's/tes/coffee/g` tea.txt # every instance of tea on each line  
sed '5 s/tes/coffee` tea.txt # first instance of tea on line 5
sed '5 s/tes/coffee/g` tea.txt # every instance of tea on line 5 
```
### sort
```
sort ~/beverages | uniq -c 
      1 1sprite
      1 7wine
      1 Aaa
      1 Bbb
      1 Jameson 
      1 Maker's Mark
      1 a
      1 aA 
      1 aAA
      2 aaAA
      1 apple juice
      1 bB
      3 bb
      1 booze
      1 latte
      1 milk
      1 orange juice
      1 soda
      1 tea
      1 water

```
```
sort ~/beverages | uniq -c | sort -nr
      3 bb
      2 aaAA
      1 water
      1 tea
      1 soda
      1 orange juice
      1 milk
      1 latte
      1 booze
      1 bB
      1 apple juice
      1 aAA
      1 aA 
      1 a
      1 Maker's Mark
      1 Jameson 
      1 Bbb
      1 Aaa
      1 7wine
      1 1sprite
```
```
sort ~/beverages | uniq -i -c | sort -nr
      4 bB
      2 aaAA
      1 water
      1 tea
      1 soda
      1 orange juice
      1 milk
      1 latte
      1 booze
      1 apple juice
      1 aAA
      1 aA 
      1 a
      1 Maker's Mark
      1 Jameson 
      1 Bbb
      1 Aaa
      1 7wine
      1 1sprite

```
```
computer=$(hostname)
echo $hostname
```
### Control Structures
```
#!/bin/bash
function test_shadow () {
if [ -e /etc/shadow ];
then
    echo "shadow exists"
else
    echo "shadow isnt found"
fi
}
test_shadow

> shadow exists
```

### Variables
```
var_a = " Hello World"
echo $var_a
>Hello World
```
Number of arguements passed: $#
Script name is: $0
2nd arguement passed: $2
Arguements passed to the script are: $*
Exit status of the last command that executed sucessfully:

```
#!/bin/bash 
# This is a basic function

function f1 {
    echo Hello I\'m, funciton 1
    echo Bye!
}

function f2 { echo Hello I\'m function 2; echo Bye! Bye!; }
f3 () {
    echo Hello I\'m funtion 3
    echo Bye!!!
}
f4 () { echo Hello I\'m function 4; echo Bye!! Bye!!; }

f1
f2
f3
f4

>Hello I'm, function 1
>Bye!
>Hello I'm function 2
>Bye! Bye!
>Hello I'm function 3
>Bye!!!
>Hello I'm function 4
>Bye!! Bye!!

```
#### useful things and stuff
```
#PID of the shell
echo $$
# Name of the script
echo $0

if [[ $# -lt 3 ]]; then 
echo "usage: bash $0 arg1 arg2 arg3";
else
echo $1, $2, $3;
fi
```
#### Loops
##### While

```
while [ condition ]  
do  
    commands
done
```
##### For
```
for var in <list>
do
    commands
done
```
##### until
```
until <test
do 
    commands
done
```
##### Examples
```
counter = 1
while [[ $counter -le 10 ]]
do 
    echo $counter
    counter=`expr $counter + 1`
done

>1
 2
 3
 4
 ...
 10
```
```
names='Mike Lola Kim Dug Sherrly Vince Deez'
for name in $names
do
    echo $name
done
echo All Done
```
```
for value in {1..20}
do 
    echo $value
done

> 1
  2
  ...
  20
```
#### Select
```
select var in <lists>
do
    commands
done
```
```
names='Nicki Jamie Rollie Rotty Nkenesliw Sam Folkawrr'
select name in $names
do
    if [[ $name == 'Quit' ]]
    then 
        break
    fi
    echo Hello $name
done
echo Bye quitter

> 1) Nicki      3) Rollie	    5) Nkenesliw  7) Folkawrr
  2) Jamie      4) Rotty	    6) Sam
  #? 
2
> Hello Jamie
```

```