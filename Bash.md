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
#### file <filename>
attempts to read a file
#### ls -la
shows files with timestamp
#### manipulate the timestamp
#### cp
#### mv
```
touch <-m>    
-m (only modification time)
touch <filename1> -r <filename2> 
touch -t CCYYMMDDHHMM.SS
```
 
##### ls
* blue: Dir 
* green: executable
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
* $/HOME/bash.rc contains users system startup variables/ aliases

