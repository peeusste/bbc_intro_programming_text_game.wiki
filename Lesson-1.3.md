## Getting input from the keyboard

In this example, name is assigned whatever text the user inputs. This will always be a string
```python
print('Enter your name:')
name = input()
print('Hello, ' + name)
```

You can also write this as
```python
name = input('Enter your name:')
print('Hello, ' + name)
```

To read a number from the keyboard you need to convert it to an integer (written as "int" in Python) before using it
```python
age_string = input('Enter your age:')
age = int(age_string)
print('You are', age, 'years old!')
```
A more compact way of writing this is just to convert the input at the same time as reading by wrapping `**int **`around the input

```python
age = int(input('Enter your age:'))
print('You are', age, 'years old!')
```

## Practical exercise
* Prompt the user to enter their favourite pizza and favourite topping
* Print a message incorporating the pizza and topping. For example, saying it's a good choice and it's your favourite too (be creative!)

Extra exercise
* Prompt the user to enter three numbers. Then, output the sum of the three numbers
