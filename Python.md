# Python
## Day 1
### Intro to Python
* Python3
* `ssh student@10.50.38.211 -Y`



### Strings

`#!/usr/bin/python3`  

`myString = "192.168.10.22"`  
`myList = myString.split(".")`  
`['192', '168', '10', '22']`  

`'.'.join(myList)`  
`'192.168.10.22'`  

***
## vim config

`syntax enable`  
`set tabstop=4`  
`set shiftwidth=4`  
`set expandtab`  
`set number`  
`filetype indent on`  
`set autoinde`  

:set nonu (no numbers)  
:14d (deletes lines 1-4)  
:u (undo)    
:yy (copy)


Program to welcome a user after prompting for there email address
`#!/usr/bin/python3`

`user_input = input("What is your email address?  ")`

`chopped = user_input.split(".")`

`print("Good Morning {}, Welcome to usmc.mil".format(chopped[0]))`






