## Printing & keyboard input

```python
print('Hello, World!')
```

```python
print("You can use double or single quotes - but be consistent")
```

```python
print("You can print an apostrophe like ' this within double quotes")
print('You can also print an apostrophe like \' this inside single quotes')
```
```python
cake = input('Enter your favourite cake:') # get a string input from the keyboard
print('My favourite cake is', cake)
```
## Variables

```python
name = 'Shani'
print(name)
name = 'Fred'
print(name)
```
```python
shanis_age = 12
print('Shani is', shanis_age, 'years old') # really?
shanis_age = shanis_age + 20
print('Shani is', shanis_age, 'years old') # more like it
```

## Decisions/Conditionals

```python
number = int(input('Enter a number:')) # get a string input from the keyboard and convert it to an integer
if number < 0: 
   print('A negative number')
elif number > 0:
   print('A positive number')
else:
   print('Zero')
```

In an `if` statement, the conditions are tested in order. If the first condition is met then the code below it is executed. If the condition is not met then the next `elif` is tested and then this is repeated for any more `elif` statements. If neither the `if` condition nor any `elif` conditions are met then the `else` code is executed. Here's a little diagram to make that clearer:


![pfnp-if_then](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/cd31a90f-3d46-4a59-8508-928ae963a5af)

## Loops
The condition in the `while` condition is tested. If it **is met** then the code within the loop is executed. The code will then continue to be executed until the `while` condition is **not met**. This diagram might explain it better:

![pfnp-loop](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/a531895e-fe32-49e5-8265-6475c91b93f5)

## Lists

You can use lists to store multiple items in a single variable

In the following example, we declare a list of vehicles and then use `append` to add another one. We then loop through the list printing out the ways to travel

```python
vehicles = ["car", "bus", "train"]

vehicle_count = 0   # Note that the first item always has an index of zero

while vehicle_count < len(vehicles):
   print('You can travel by', vehicles [vehicle_count])
   vehicle_count= vehicle_count + 1

vehicles.append("bike")
print(vehicles)
```