## Bringing it all together

### Summary

Phew, we've come a long way. We looked at doing cool stuff with strings. We converted strings using the `upper()` and `lower()` methods and how we can  chain functions together using the `.` notation
```python

text = 'To RemOVe THe cOmMa, and cOlon: use the replace metHod - conVErt To lowEr cAse with .lower()' 

amend_text = text.replace(',','').replace(':','').lower()
print(amend_text) # to remove the comma and colon use the replace method - convert to lower case with .lower()
```

We define a function using the `def` keyword and return a value using the `return` keyword. Functions can also take parameters which are passed in between the parentheses

In the example below, we pass in the value 3 to the get_square function and the squared value gets returned.
```python
# function definition with num as the single parameter
def get_square(num):
    return num * num

# function call
square = get_square(3)

print('Square:',square)

```
We also saw how we could use functions to tidy up code so it was more modular and re-usable. This refactoring process becomes vital as our programs grow in size and complexity

### Tidying up our game

Let's put this knowledge to use in our game. We are going to do some refactoring on our code and add a couple of small improvements.
* Convert all input to lowercase to stop any issues with case.
* Create a function to handle the description code.  Call it ```look_around()```.
* Make our random environment feature a bit more exciting by picking one of a few random pieces of text to display.
* Create a function to move us from room to room.  Call it ```move_room()```. This will need to take 2 parameters, the first is current room we are in and the second the direction we wish to move in.
* Improve our error handling by providing a meaningful message if we pick a direction that doesn't exist. (Hint: check the rooms keys using the 'in' keyword).

<details closed>
<summary>Reveal code</summary>

```python
# first refactor with functions, 'lowercase' and 'in'

from random import randint

me = {
    "name": "Simon",
    "born": "UK",
    "age": 34
}

rooms = {

    'bedroom': {
        'description': 'a bedroom with exits north',
        'north': 'kitchen'},

    'kitchen': {
        'description': 'a dirty kitchen with exits north and south',
        'south': 'bedroom',
        'north': 'sitting room'},

    'sitting room': {
        'description': 'a large sitting room with duck wallpaper with a door to the south',
        'south': 'kitchen'}

}
current_room = 'bedroom'

def look_around(r):
    print('you are in', rooms[r]['description'])

    if randint(1, 5) == 1:
        x = randint(1, 3)
        if x == 1:
            print('a cold wind blows from somewhere...')
        elif x == 2:
            print('you notice a strange smell...')
        elif x == 3:
            print('a fly buzzes around annoyingly...')
    print()

def move_room(r, direction):
    new_room = r

    if direction in rooms[r]:
        new_room = rooms[r][direction]
        print('moving you', direction)
    else:
        print("you can't go in that direction")

    look_around(new_room)

    return new_room


print('your name is', me['name'], 'you were born in', me['born'], 'and your age is', me['age'])
look_around(current_room)


while True:
    user_input = input('What do you want to do >').lower().split(' ')

    if user_input[0] == 'go' or user_input[0] == 'move':
        current_room = move_room(current_room, user_input[1])

    elif user_input[0] == 'north' or user_input[0] == 'east' or user_input[0] == 'south' or user_input[0] == 'west':
        current_room = move_room(current_room, user_input[0])

    elif user_input[0] == 'look':
        look_around(current_room)

    else:
        print("sorry, I don't know how to help you")
```
</details>

---
Save your work as code6.py
