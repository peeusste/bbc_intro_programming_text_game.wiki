## Upper and lowercase strings

### upper() and lower()


<<< go for it here Jim >>>

### Method chaining

Another powerful feature of Python (and of many programming languages generally) is the ability to chain multiple functions or methods together.

So if we wanted to replace or remove multiple characters from a string and then split it up into a list we can do this in one go, rather than doing it line by line.

```python
text = 'To be, or not to be: that is the question'

my_list = text.replace(',','').replace(':','').split(' ') 
print(my_list)
```
Here we are chaining three methods. Each method in the chain operates on the result of the previous method. 
* `replace(',', '')`: This replaces commas with nothing (effectively removing them)
* `replace(':', '')`: This replaces colons with nothing
* `split(' ')`: This splits the string into a list based on spaces

This makes the code more readable by reducing the need for temporary variables and breaking down complex operations into a series of simpler steps.