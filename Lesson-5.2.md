## Managing lists

<<<JIM: not sure what to do with this>>>

### What is the length of my list and why does it matter?

The Python list method `len()` returns the number of elements in a list
```python
mylist = [123, 'baby', 'kangaroos']
print(len(mylist))
```

### IndexError: list index out of range - aaagghhhh!

What is happening here?  Can you explain this error?

```python
myList = ['apple', 'pear', 'banana']
print( len( myList ) )
print(myList[2])
print(myList[3])
```
Don't forget that even though the list has 3 elements, the first element (apple) has an index of 0.
