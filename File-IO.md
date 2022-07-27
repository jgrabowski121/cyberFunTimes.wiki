
#### Write to a file
```
myList = ['cat\n','dog\n']
# Write to a file
with open('text.txt', 'W') as myFile:
    myfile.write("my first line of text\n")
    myFile.writelines(myList)
```
#### Read from a file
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

