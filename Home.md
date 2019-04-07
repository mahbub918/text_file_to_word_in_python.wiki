# Welcome to the text_file_to_word_in_python wiki!

You have a text file & you have to convert it into a list where every word is an item of the list
***
how i did that,
* opened a text file
`with open('text.txt','r',encoding='utf-8') as file:
    text = file.readlines()`
* read line by line `for line in text:`
* from every line strip newline '\n' `line = line.strip('\n')`
* strip line by space to separate word `line = line.split(' ')`
* Store this into a list `list.append(line)`

### that's it, we've done!
let's print what we've done :)
`for line in list:
    for word in line:
        print(word)
    print("    ")`
