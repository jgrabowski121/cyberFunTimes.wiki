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

### Conditionals
`if <condition>:`  
    `print("my 1st condition")`  
`elif <condition>:`  
    `print("my 2nd condition:)`  
`else:`  
    `print("Catch all nothing matched")`  

### Typecasting
`a = 50`   
`str(a)`  
`a = str(a)`  _Must assign the casted value_  


### *Practical Exercise 0-2*

---

FizzBuzz is an interview question that is said to filter out 99.5% of programming job candidates.

---

*Deliverable*

Modify deliverable.py so that it takes a number from the user and prints it (the number) if it isn't divisible by 3 or 5. For multiples of 3 print 'fizz' instead. For multiples of 5 print 'buzz' instead. For multiples of 3 and 5 print 'fizzbuzz'.

---

.deliverable.py
----
include::deliverable.py[]

if user_input >= 3:
    if not user_input % 3:
        if user_input % 5:
            print("Fizz")
        elif user_input >= 5 and not  user_input % 5:
            print("Fizzbuzz")

    elif not user_input % 5:
        print("Buzz")
    else: 
        print(user_input)
else: 
    print(user_input)



if user_input < 3: 
    print (user_input)
elif not user_input % 3 and not user_input % 5:
    print("fizzbuzz")
elif not user_input % 3:
    print("fizz")
elif not user_input % 5:
    print("buzz")
else: 
    print(user_input)

## Loops

### while
`while <condition>`  

        
