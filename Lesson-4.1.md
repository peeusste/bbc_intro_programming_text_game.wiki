## Dictionaries

We've already seen how we can store a group of variables in a list...

```python
my_list = ['car', 'boat', 'glider']
```

Now we are going to introduce another data structure to give us even more flexibility in the way we manage our data.  It's called a dictionary.

### Defining or creating a dictionary

The simplest way to think of a dictionary is as a set of key-value pairs...

```python
person = {
    'name': 'Simon',
    'place_of_birth': 'London',
    'age': 54
}
```

Some things to note about the example above:
* When we are defining a dictionary we need to use curly braces: `{}`
* The key comes first then the value, separated by a colon
* We can have as many key-values pairs (key: value) as we like
* Keys are strings so need quotes too
* Values can be different types, e.g. strings or integers (like the value of age in the example)
* The order within the dictionary of the key-value pairs doesn't matter


### Getting data out of our dictionary

In the same way we can access individual items in a list by specifying an index we can get a specific value from our dictionary by referencing its key

```python
person = {
    'name': 'Simon',
    'place_of_birth': 'London',
    'age': 54
}

print( person['name'] )
print( person['age'] )

my_name = person['name']
my_pob = person['place_of_birth']
my_age = person['age']

print('My name is', my_name, 'and I was born in', my_pob, 'and I am', my_age, 'years old')
```
### Changing the contents of our dictionary

It is easy enough to change values
```python
person['place_of_birth'] = 'Lisbon'
print('My new place of birth is', person['place_of_birth'])
```
And using the same idea, you can add new value-key pairs

```python
person['work_place'] = 'Wood Norton'
print('I work in', person['work_place'])
```

Likewise, you can remove items using `pop`
```python
person.pop('work_place')
print(person)
print('I work in', person['work_place']) # This will now give an error
```

## Challenge
* Create a dictionary for a book that contains key-value pairs for title, author, published_year and genre
* If you want, you can create variables that stores each value 
* Print out a meaningful phrase (using the variables if used)
* Change one or more of the values and print out the new phrase

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/4.1Lesson.py)


</details>