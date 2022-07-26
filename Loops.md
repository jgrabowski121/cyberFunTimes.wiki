## while

***

`while <condition>:`  


`count = 0`  
`while count < 10:`
    `count ++`  
    `print("Count: {}".format(count))`  

***
## for

//Print out even and odd numbers in the list  
`#!/usr/bin/python3`  

`myList = list(range(20))`  
`evenList = []`  
`oddList = []`  

`for num in myList:`  
    `if num % 2:`  
        `print("{} is odd".format(num))`  
    `else:`  
        `print("{} is even".format(num))`  

`print("Even numbers: {}".format(evenList))`  
`print("Odd numbers:  {}".format(oddList))`  

***

