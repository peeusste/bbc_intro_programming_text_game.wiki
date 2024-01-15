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
cake = input('Enter your favourite cake:')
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
simons_age = 34
print('Simon is', simons_age, 'years old') # really?
simons_age = simons_age + 20
print('Simon is', simons_age, 'years old') # more like it
```

## Decisions/Conditionals

```python
number = int(input('Enter a number:'))
if number < 1: 
   print('A negative number')
elif number > 1:
   print('A positive number')
else:
   print('Zero')
```

With an `if` statement, you test the statements in order.  IF the first condition is met then do the code below it.  If not then try the next `elif` and repeat for any more `elif` statements.  If neither the `if` condition or any `elif`condtions are met then do the `else` code. Here's a little diagram to make that clearer:


![pfnp-if_then](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/cd31a90f-3d46-4a59-8508-928ae963a5af)

## Loops
Test the condition in the `while` condition.  If it is not met then do the loop code and repeat.  Keep repeating the code until the `while` condition is met. This diagram might explain it better:

![pfnp-loop](https://github.com/peeusste/bbc_intro_programming_text_game/assets/1532766/a531895e-fe32-49e5-8265-6475c91b93f5)

## Lists
```python
vehicles = ["car", "bus", "train"]
vehicles.append("bike")
vehicle_count = 0

while vehicle_count < len(vehicles):
   print('You can travel by', vehicles [vehicle_count])
   vehicle_count= vehicle_count + 1
```