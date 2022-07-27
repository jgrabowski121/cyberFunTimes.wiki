#### The textfile, travel_plans.txt, contains the summer travel plans for someone with some commentary. Find the total number of characters in the file and save to the variable num.

```
num = 0
with open('travel_plans.txt','r') as myFile:
    content = myFile.read()
num = len(content)
```
#### We have provided a file called emotion_words.txt that contains lines of words that describe emotions. Find the total number of words in the file and assign this value to the variable num_words.

```
num_words = 0
with open('emotion_words.txt','r') as myFile:
    content = myFile.read()
content = content.split()    
num_words = len(content)
```
#### Assign to the variable num_lines the number of lines in the file school_prompt.txt.
```
num_lines = 0
with open('school_prompt.txt','r') as myFile:
    content = myFile.readlines()
num_lines = len(content)
```
#### Assign the first 30 characters of school_prompt.txt as a string to the variable beginning_chars.
```
beginning_chars = 0
with open('school_prompt.txt','r') as myFile:
    beginning_chars = myFile.read()[0:30] 
```
#### Using the file school_prompt.txt, assign the third word of every line to a list called three.
```
three = []

with open('school_prompt.txt','r') as fp:
    content = myFile.readlines()
    for i in content:
        i = i.split()
        three.append(i[2])
```
#### Create a list called emotions that contains the first word of every line in emotion_words.txt.
```
emotions = []

with open('emotion_words.txt','r') as myFile:
    content = myFile.readlines()
    for i in content:
        i = i.split()
        print(i)
        emotions.append(i[0])
```
#### Assign the first 33 characters from the textfile, travel_plans.txt to the variable first_chars.
```
with open('travel_plans.txt','r') as myFile:
    content = myFile.read()
first_chars = content[0:33]
```
#### Using the file school_prompt.txt, if the character ‘p’ is in a word, then add the word to a list called p_words.
```
p_words = []
with open('school_prompt.txt','r') as fp:
    content = fp.read()
    content = content.split()
    #print(content)
    for i in content:
        if ('p' in i):
            print(i)
            p_words.append(i)
```