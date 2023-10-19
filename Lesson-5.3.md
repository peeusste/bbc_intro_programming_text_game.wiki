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

Python has a whole load of built-in methods that you can use on strings such as converting to upper/lower case or replacing a character with another.

It is important to note that you cannot change the contents of the original string, and in each of these examples a new string is returned.