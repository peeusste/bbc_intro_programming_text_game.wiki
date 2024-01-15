# Printing & Keyboard input

```python
print('Hello, World!')
```

```python
print("You can use double or single quotes - be consistent")
```

```python
print("You can print an apostrophe like ' this")
print('You can also print an apostrophe like \' this')
```
```python
cake = input('Enter your favourite cake:')
print('My favourite cake is', cake)
```
# Variables

```python
name = 'shani'
print(x)
name = 'fred'
print(x)
```
```python
age = 34
print('Simon is', age, 'years old') #really?
age = age +20
print('Simon is', age, 'years old') # more like it
```

# Decisions/Conditionals

```python
if number < 1: 
   print('a negative number')
elif number > 1:
   print('a positive number')
else:
   print('zero')
```

With an IF statement, you test the statements in order.  IF the first condition is met then do the code below it.  If not then try the next ELIF and repeat for any more ELIF statements.  If neither the IF condition or any ELIF condtions are met then do the ELSE code. 


![pfnp-if_then](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/cd31a90f-3d46-4a59-8508-928ae963a5af)
# Loops
Test the condition in the WHILE condition.  If it is not met then do the loop code and repeat.  Keep repeating the code until the WHILE condition is met.  Or you run out of power...

![pfnp-loop](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/a531895e-fe32-49e5-8265-6475c91b93f5)

# Lists
```python
vehicles = ["car", "bus", "train"]
vehicles.append("bike")
vehicle_count = 0

while vehicle_count < len(vehicles):
   print('Ways to travel', vehicle [vehicle_count])
   vehicle_count= vehicle_count + 1
```
```python
We also saw how we can make multiple comparisons in one if statement

user_input = input('What do you want to do >')

if user_input == 'go' or user_input == 'move':
    print('you move forwards')
```

