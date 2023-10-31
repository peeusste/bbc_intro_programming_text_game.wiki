## Bringing it all together
### Summary

In this sections we looked at creating lists; adding an item to a list using `append`; and how we can iterate through a list using a `while` loop
```python
my_fruits = ["apple", "banana", "cherry"]
my_fruits.append("strawberry")
x = 0

while x < len(my_fruits):
   print('In my list I have', my_fruits [x])
   x = x + 1
```
We also saw how you can make multiple comparisons in one `if` statement 

```python
user_input = input('What do you want to do >')

if user_input == 'go' or user_input == 'move':
    print('you move forwards')
```
### Developing our game

Bringing together everything we have learnt let's take our code from lesson2 and write some lines to achieve the following:
* Create a list of rooms
* Create a variable that will be used as an index to show the room we are in.
* In a loop look for the commands "move" or "go" and if so, increase the room index by 1
* Include some code to handle commands we don't understand.
* After we move, show which room we are in.
* What happens when we move beyond the list of rooms, can you code a solution?

<details closed>
<summary>Reveal code</summary>

```python
# introduce lists, indexes, increments, checking, more complex conditionals,

rooms = ['a bedroom', 'a kitchen', 'a sitting room']

room_index = 0

print('you are in', rooms[room_index])

while True:
    user_input = input('What do you want to do >')

    if user_input == 'go' or user_input == 'move':
        print('moving you to another room')
        room_index = room_index + 1
        if room_index == len(rooms):
            room_index = 0

        print('you are in', rooms[room_index])

        # This cycles you through room after room and brings you back to the start

    else:
        print('sorry, I don\'t know how to help you')
```
</details>

---
*Don't forget to SAVE this file at the end as code3.py*