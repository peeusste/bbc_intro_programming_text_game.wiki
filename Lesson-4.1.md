## Dictionaries

We've already seen how we can store a group of variables in a list...

```python
myList = ['car', 'boat', 'glider']
```

Now we are going to introduce another data structure to give us even more flexibility in the way we manage our data.  It's called a dictionary.

### Defining or creating a dictionary

The simplest way to think of a dictionary is as a set of key value pairs...

```python
myDict = {
    'name': 'Simon',
    'placeOfBirth': 'London',
    'age': 54
}
```

Some things to note about the example above.
* When we are defining a dictionary we need to use curly braces: {}
* The key comes first then the value, separated by a colon
* We can have as many key values pairs (key: value) as we like
* Keys are strings so need quotes too
* Values can be different types, e.g. strings or integers (age)
* The order of the key value pairs doesn't matter


### Getting data out of our dictionary.

In the same way we can access individual items in a list by specifying an index we can get a specific value from our dictionary by calling it's key.

```python
myDict = {
    'name': 'Simon',
    'placeOfBirth': 'London',
    'age': 54
}

print( myDict[ 'name'] )
print( myDict[ 'age'] )

print('My name is', myDict['name'], 'and I was born in', myDict['placeOfBirth'], 'and I am', myDict['age'], 'years old')
```
