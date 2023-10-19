## Splitting up text

We have already seen how we can store text (or a string) in a variable.

```python
text = 'Hello!'
more_text = 'This is a sentence'
```

We can split a string variable into a list using the `split` method. You just need to supply which character you want to use as the separator. In a normal sentence this would just be a space.

```python
text = 'To be or not to be that is the question'

my_list = text.split(' ') # Split the text that is separated by spaces into a mylist 

print(text)
print(my_list)
print(my_list[6])
```