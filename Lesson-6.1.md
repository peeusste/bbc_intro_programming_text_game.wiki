## Doing more cool stuff with strings

### The upper() and lower() string methods

Methods are operations that are specific to objects. We used the `split` method on strings earlier

Two other very useful string methods are `lower()` which converts a string into lower case; and `upper()` which converts a string into upper case

This can be handy when you want to check user input matches something specific
```python
user_input = input('Do you want to go home? (yes/no)>')
go_home = user_input.lower()
if go_home == 'yes':
     print("Ok, grab your coat and I'll take you home")
else: 
     print("Great let's order some tea and cake")
```

### Method chaining

Another powerful feature of Python (and of many programming languages generally) is the ability to chain multiple functions or methods together

If, for example, we wanted to refresh my room, it might look something like `myRoom.clean().paintWalls("lilac").hang_curtains().addFurniture("sofa")`

In Python, the `.` (dot) is like moving to the next step in refreshing our room. We start with our room, and then we keep adding tasks one after the other using the `.` notation to make our room go through to the next step

Consider another example where we want to remove punctuation marks from a string and then split it up into a list. We can do this in one line, rather than doing it line by line using method chaining

```python
text = 'To be, or not to be: that is the question' 

my_list = text.replace(',','').replace(':','').split(' ') 
print(my_list)
```
Here we are chaining three methods. Each method in the chain operates on the result of the previous method 
* `replace(',', '')`: This replaces all commas with nothing (effectively removing them)
* `replace(':', '')`: This replaces colons with nothing
* `split(' ')`: This splits the string into a list based on spaces

Method chaining can make the code more readable by reducing the need for temporary variables and by breaking down complex operations into a series of simpler steps

## Practical exercises
1. Rewrite the going home example above using method chaining so we don't need the `user_input` variable. Use `.upper()` instead of `.lower()`
2. Code breaker!
* You've intercepted a secret message that's been passed from one of the delegates on the course to another
* It is gobbledegook but you've also discovered the cypher!
* Subsitutions have been made with:
>*   a space being replaced by #
>*   L with ! 
>*   i with £
>*   e with $
>*   a with %
>*   o with ^
>*   t with &
 
* Copy the `secret_message` code from below and decrypt the secret message using ONE LINE of Python
* Print out the full decryted message 
* Do the reverse and encrypt the message to check it works. HINT: both messages should be equal
* Finally, accept some user input, encrypt that message and print it out

```
secret_message = 'H$ll^,#&h£s#£s#%#gr$%&#py&h^n#c^urs$#%nd#I#%m#l$%rn£ng#%#l^&'
```

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/6.1Lesson.py)


</details>