## Bringing it all together
### Summary

In this sections we looked at creating lists, adding an item to a list using `append` and how we can iterate through a list using a `while` loop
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
### Back to the game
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

---
*Don't forget to SAVE this file at the end as code3.py*