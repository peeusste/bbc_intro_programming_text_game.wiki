## Upper and lowercase strings

### upper() and lower()
Two very useful string methods are 

`lower()` Converts a string into lower case
`upper()` Converts a string into upper case



### Method chaining

Another powerful feature of Python (and of many programming languages generally) is the ability to chain multiple functions or methods together.

If, for example, we wanted to refresh my room, it might look something like `myRoom.clean().paintWalls("lilac").hang_curtains().addFurniture("sofa")`.

In Python, the `.`(dot) is like moving to the next step in refreshing our room. We start with our room, and then we keep adding tasks one after the other using the `.` notation to make our room go through to the next step.

Consider another example where we want to remove punctuation marks from a string and then split it up into a list. We can do this in one line, rather than doing it line by line using method chaining.

```python
text = 'To be, or not to be: that is the question' 

my_list = text.replace(',','').replace(':','').split(' ') 
print(my_list)
```
Here we are chaining three methods. Each method in the chain operates on the result of the previous method. 
* `replace(',', '')`: This replaces all commas with nothing (effectively removing them)
* `replace(':', '')`: This replaces colons with nothing
* `split(' ')`: This splits the string into a list based on spaces

Method chaining can make the code more readable by reducing the need for temporary variables and by breaking down complex operations into a series of simpler steps.[upper()](https://www.w3schools.com/python/ref_string_upper.asp)	Converts a string into upper case