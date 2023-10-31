## Bringing it all together
### Summary

In this lesson we looked at creating a dictionary as a set of key-value pairs 

* The keys are strings which map to a value (eg a string or a number)

* You can access the key's value by specifying its corresponding key in square brackets

* Likewise you can change the value associated with a key, add or remove a key-value pair
```python

myDict = {
    'key1': 'Value1',
    'key2': 42,
    }

print(myDict['key2']) # Will print 42

myDict['key1'] = 'I love vegan hotdogs'
print(myDict['key1']) # Will print I love vegan hotdogs

myDict['address'] = '13 Acacia Avenue, AB22'
print('I live at', myDict['address'])

myDict.pop('key1')
print(myDict['key1']) # Will give an error as it's been removed
```

We also saw how you could `import` a named module and then access the associated methods inside it
```python
import random # bring the prewritten random module into our code

print(random.randint(1, 10)) # print a random whole number between 1 and 10
```

### Back to the game

Add the following features to our game:
* Create a small dictionary with some facts about you the player and display them at the start of the game
* Import the a module to generate random integers into our code
* Using the random integers module show some extra descriptive text about 30% of the time

<details closed>
<summary>Reveal code</summary>

```python
# dictionaries, modules and random

from random import randint

me = {
    "name": "Simon",
    "born": "UK",
    "age": 34
}

rooms = ['a bedroom', 'a kitchen', 'a sitting room']

room_index = 0

print('your name is', me['name'], 'you were born in', me['born'], 'and your age is', me['age'],'\n')

print('you are in', rooms[room_index])
if randint(1, 3) == 1:
    print('a cold wind blows from somewhere...')

while True:
    user_input = input('What do you want to do >')

    if user_input == 'go' or user_input == 'move':
        print('moving you to another room')
        room_index = room_index + 1
        if room_index == len(rooms):
            room_index = 0

        print('you are in', rooms[room_index])

    else:
        print('sorry, I don\'t know how to help you')
```
</details>

---
_Please save this as code4.py_