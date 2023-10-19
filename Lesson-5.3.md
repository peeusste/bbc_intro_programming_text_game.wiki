## Splitting up text

We have already seen how we can store text (or a string) in a variable.

```python
text = 'Hello!'
more_text = 'This is a sentence'
```

We can split a string variable into a list using the `split` method. You just need to supply which character you want to use as the separator. In a normal sentence this would just be a space.

```python
text = 'To be or not to be that is the question'

my_list = text.split(' ') # Split the text that is separated by spaces into my_list 

print(text)
print(my_list)
print(my_list[6])
```

It is important to note that you cannot change the contents of the original string, and in each case a new string is returned.
## Replacing or removing text

Python has a whole load of built-in methods that you can use on strings such as converting to upper/lower case or replacing a character with another.

We won't use this until later in the course but worth mentioning here that another powerful feature of Python is that you can chain multiple functions or methods together.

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
## Practical exercise
* Take the famous quote: "The course of true love never did run smooth" (or use your own quote)
* Split the quote at every space to get individual words
* Print out the list of words
* Count and print the number of words in the quote
* Print out the first word and the last word