## while

***
```
while <condition>:

count = 0  
while count < 10:  
    count ++
    print("Count: {}".format(count))
```
***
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

### enumerate
``` 
myList = [1,2,3,4,5]
for count,item in enumerate(myList):
        myList[count] = item * 2

print(myList)

>> [2,4,6,8,10] 

        




***