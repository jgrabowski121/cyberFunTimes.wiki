# Python
## Day 1
### Intro to Python
* Python3
* `ssh student@10.50.38.211 -Y`


***


### Strings

```
#!/usr/bin/python3

myString = "192.168.10.22" 
myList = myString.split(".")
['192', '168', '10', '22']

'.'.join(myList)  
'192.168.10.22'
```
***
## vim config

```
syntax enable
set tabstop=4
set shiftwidth=4
set expandtab
set number
filetype indent on
set autoindex  

:set nonu (no numbers)  
:14d (deletes lines 1-4)  
:u (undo)    
:yy (copy)
```

```
# Program to welcome a user after prompting for there email address
#!/usr/bin/python3

user_input = input("What is your email address?  ")
chopped = user_input.split(".")
print("Good Morning {}, Welcome to usmc.mil".format(chopped[0]))
```
### Conditionals
```
if <condition>: 
    print("my 1st condition")
elif <condition>:
    print("my 2nd condition:)
else:
    print("Catch all nothing matched")
```
### Typecasting
`a = 50`   
`str(a)`  
`a = str(a)`  _Must assign the casted value_  

---
## Containers

### Lists
***
```
primes = [1,2,3,5,7,11,13,19,23,31,37]

primes[0:2]
>> [1,2] 

numbers = [1,2,3,4,5,6,7,8,9] 
numbers[0:10:2]
>> [1,3,5,7,9]

numbers[:2:-1]
>> [9,8,7,6,5,4]
```

***
```
#Given a string, replace every letter with its position in the alphabet.
# If anything in the text isn't a letter, ignore it and don't return it.

def alphabet_position(text):
    text_list = []
    _text = text.upper()
    #Iterate through the string 
    for i in _text:
        if ord(i) < 64 or ord(i) > 90 :
            continue
        else:
            text_list.append(str(ord(i)-64))
    
    return ' '.join(map(str, text_list))
```
```
# Write a function that will find all the anagrams of a word from a list

def anagrams(word, words):
    _word = []
    _cWord = []
    _ret = []
    for i in word:
        _word.append(i)
    _word.sort()    
    print("word")
    print(_word)
    
    for i in words:
        _cWord = sorted(list(i))
        print("cWord")
        print (_cWord)
        print("word")

        print (_word)
        if _cWord == _word:
            _ret.append(i)
    print(_ret)
    return _ret

```



## File IO

### Write to a file
```
myList = ['cat\n','dog\n']
# Write to a file
with open('text.txt', 'W') as myFile:
    myfile.write("my first line of text\n")
    myFile.writelines(myList)
```
### Read from a file
```
# Read the entire file
with open('text.txt', 'r') as myFile:
    content = myFile.read()
    print(content) 

# Read the entire file line by line
#(returns a list of the lines)
with open('text.txt', 'r') as myFile:
    content = myFile.readlines()
    print(content) 
```
### Read/ Write
```
with open('myfile.txt', 'r') as fp0:
    contents = fp0.read()

with open('newfile.txt', 'w') as fp1:
    fp1.write(contents)
```                             


## Loops
## while

```
while <condition>:

count = 0  
while count < 10:  
    count ++
    print("Count: {}".format(count))
```
## for
```
//Print out even and odd numbers in the list  
#!/usr/bin/python3

myList = list(range(20))
evenList = []  
oddList = []  

for num in myList:  
    if num % 2:  
        print("{} is odd".format(num))
    else:  
        print("{} is even".format(num))

print("Even numbers: {}".format(evenList)) 
print("Odd numbers:  {}".format(oddList)) 
```
```
#!/usr/bin/env python3

def invert(l):
    x = 0
    for num in l:
        l[x] = str(255 - int(num))
        x += 1
def inverted(l):  
    y = [] 
    x = 0 
    for num in l:  
        y.append(str(255 - int(num)))
        x += 1
    return y
   
if __name__ == '__main__':  
    pass
```

## enumerate
``` 
myList = [1,2,3,4,5]
for count,item in enumerate(myList):
        myList[count] = item * 2

print(myList)

>> [2,4,6,8,10] 
```
***
### Binary
```
# Get the ASCII value
msg = 'a'
ord(msg)
>> 97

# Convert to Binary
bin = format(ord(msg), '0>8b')
>> '01100001'

ordinal = int(bin, 2) #convert back into ordinal 
>> 97

chr(ordinal)
>> 'a'
```
```
#Find the missing letter
def find_missing_letter(chars):
    temp = ''
    print(chars)
    for i, c in enumerate(chars):
        print(ord(chars[i]))
       
        if ord(chars[i]) + 1 == ord(chars[i + 1]):
            continue
        else: 
            return chr(ord(chars[i]) + 1) 
```



### Import
```
import math
 print(cos(pi))
```
```
from math import cos,pi
print(cos(pi))
```

### Variable length args
```
def add(*args):
    print(args)
    return (sum(args))
   
print(add(5,7))
>> 12
print(add(1,2,3,4)
>> 10
```
### Keyword Args
```
def myCar(**kwargs):
...........
```
### Lambda
```
# Original function
def inc(n):
    return 100+ n
print(inc(25))

# Lambda version
link = lambda n: n + 100

print(link(25))
```
```
def incrementor(n):
     return lambda x: x + n
funTime = incrementor(42)

print(funTime(10))
>> 52
```
```
### Sets
```
s = {1,5,7,8,7,5,5,5,5,5}
>> s
>> {1,8,5,7}
s.union(s1)
s.difference(s1)
s.intersections(s1)

set(List) 
>> will remove duplicates
```

### Dictionary
myDict = {'I':1, 'V':5, 'X':10}
myDict[i]

#Print the dictionary's values
for i in myDict: 
    print(myDict[i])



myStr = "the quick brown fox jumps over the lazy dof"

for i in myStr:
    if i in myDict:
        myDict[i] += 1
    else: 
        myDict[i] = 1

>> counts the occurence of each char
```

### Dictionary
```
myDict = {}
myDict['Pvt'] = 'E-1'
>>myDict
{'Pvt': 'E-1'}
for i in myDict:
    print(myDict[i]) #returns the values
    print(i) #returns the key
    
myDict = {}
myRoster = ['PFC", 'LCpl', 'LCpl']
for i in myRoster:
    if i in myDict:
        myDict[i] += 1
    else:
        myDict[i] = 1
```
