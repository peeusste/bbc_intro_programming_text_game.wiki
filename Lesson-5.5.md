## Bringing it all together

### Summary
In this lession we looked at dictionary of dictionaries

We first defined a dictionary using curly braces `{}` and containing key-value pairs separated by colons

In a dictionary of dictionaries, the value associated with a key is just another dictionary

<details closed>
<summary>Show code</summary>

```python
simon = {
        'name': 'Simon',
        'likes': 'hobbits'
    }
rani = {
        'name': 'Rani',        
        'likes': 'hockey'
    }

people = {
    'simon': simon,
    'rani': rani
}
```

</details>

To access elements in a dictionary of dictionaries, you'll use the keys, starting from the outermost dictionary and moving inwards using square brackets to get the desired value

```python
print( people['simon'] ) # print out the whole of the sub-dictionary 'simon'
print( people['rani']['name'],'is very fond of', people['rani']['likes'] ) # print out what Rani likes
```

### Taking our game to the next level.

OK, hold onto your hats, we are going to supercharge our game.  Here's what you need to do -
* Convert our list of rooms into a dictionary (keys - 'description' and a direction e.g. 'North' which has a value of a new room to go to.
* It might be easy to plan out your rooms, keep it simple to start with, maybe just 3.
* Take commands like "Go North", split it so you have a command and then a destination.  You can use the destination as a key to get the next room.
* Rewrite the move code to move through the map.  We now are no longer just cycling through a list of rooms but actively exploring a space you define.


<details closed>
<summary>Show code</summary>

```python
# convert room data from list to dictionary, split command and use of len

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

print('your name is', me['name'], 'you were born in', me['born'], 'and your age is', me['age'])

if randint(1, 3) == 1:
    print('a cold wind blows from somewhere...')

print('you are in', rooms[current_room]['description'])
print()

while True:
    user_input = input('What do you want to do >').lower().split(' ')
    # user_input[0] = 'move' or 'go'; user_input[1] = 'north', 'east' etc.

    if (user_input[0] == 'go' or user_input[0] == 'move') and len(user_input) == 2:
        # we need to make sure there is a second argument before we check it
        if user_input[1] in rooms[current_room]:
            current_room = rooms[current_room][user_input[1]]
            print('moving you', user_input[1])
        else:
            print('you can\t go in that direction')

    else:
        print('sorry, I don\'t know how to help you')

    print('you are in', rooms[current_room]['description'])
    print()
```
</details>

---
Save your work as code5.py