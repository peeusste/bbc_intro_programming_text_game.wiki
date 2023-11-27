## Dictionaries

We've already seen how we can store a group of variables in a list...

```python
myList = ['car', 'boat', 'glider']
```

Now we are going to introduce another data structure to give us even more flexibility in the way we manage our data.  It's called a dictionary.

### Defining or creating a dictionary

The simplest way to think of a dictionary is as a set of key-value pairs...

```python
myDict = {
    'name': 'Simon',
    'placeOfBirth': 'London',
    'age': 54
}
```

Some things to note about the example above.
* When we are defining a dictionary we need to use curly braces: `{}`
* The key comes first then the value, separated by a colon
* We can have as many key-values pairs (key: value) as we like
* Keys are strings so need quotes too
* Values can be different types, e.g. strings or integers (like age in the example)
* The order of the key-value pairs doesn't matter


### Getting data out of our dictionary

In the same way we can access individual items in a list by specifying an index we can get a specific value from our dictionary by referencing its key

```python
myDict = {
    'name': 'Simon',
    'placeOfBirth': 'London',
    'age': 54
}

print( myDict[ 'name'] )
print( myDict[ 'age'] )

my_name = myDict['name']
my_pob = myDict['placeOfBirth']
my_age = myDict['age']

print('My name is', my_name, 'and I was born in', my_pob, 'and I am', my_age, 'years old')
```
### Changing the contents of our dictionary

It is easy enough to change values
```python
myDict['placeOfBirth'] = 'Lisbon'
print('My new place of birth is', myDict['placeOfBirth'])
```
And using the same idea, you can add new value-key pairs

```python
myDict['workPlace'] = 'Wood Norton'
print('I work in', myDict['workPlace'])
```

Likewise, you can remove items using `pop`
```python
myDict.pop('workPlace')
print(myDict)
print('I work in', myDict['workPlace']) # This will now give an error
```

## Practical exercise
* Create a dictionary for a book that contains key-value pairs for title, author, published_year and genre
* Create variables for each that stores each value and print out a meaningful phrase using the variables 
* Change one or more of the values and print out the new phrase

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/4.1Lesson.py)


</details>