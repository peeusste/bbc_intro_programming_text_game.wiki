## Finding and checking for data in your list or dictionary

We know we can display a list item by it's index...

```python
my_list = ['bike', 'car', 'boat']
print(my_list[2])
```

and if we know the key, we can display the associated value in a dictionary...

```python
my_dict = {
   'apple': 'green',
   'banana': 'yellow',
   'strawberry': 'red'
}

print( my_dict['banana'] )
```

But what if we want to check if item exists in a list?   We can use the ```in``` keyword, like this...

```python
my_list = ['bike', 'car', 'boat']

if 'car' in my_list:
   print('I\'ve found it')
else:
   print('I couldn\'t find it')
```

We can also use ```in``` to check if a key exists in a dictionary...

```python
my_dict = {
   'apple': 'green',
   'banana': 'yellow',
   'strawberry': 'red'
}
fruit = 'banana'

if fruit in my_dict:
   print( 'Found', fruit, 'in the dictionary' )
else:
   print( 'Could not find', fruit, 'in the dictionary')
```