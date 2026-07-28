## Getting input from the keyboard

In this example, the variable `name` is assigned whatever text the user inputs. This will always be a string
```python
print('Enter your name:')
name = input()
print('Hello', name)
```

You can also write this as
```python
name = input('Enter your name:')
print('Hello', name)
```

To read a number from the keyboard you need to convert it to an integer (written as `int` in Python) before using it
```python
age_string = input('Enter your age:')
age = int(age_string)
print('You are', age, 'years old!')
```
A more compact way of writing this is just to convert the input at the same time as reading by wrapping `int` around the input

```python
age = int(input('Enter your age:'))
print('Today, you are', age, 'years old!')
print('In a year\'s time, you will be', age + 1 , 'years old!')
```
***
**Nerdy sidenote**

Python also has floats, which are numbers with decimal places, such as 9.99 or 3.5

One thing to remember is that `input()` always returns a string. If you want to use a number with decimals in a calculation, you need to convert it using `float()`

For example, if we ask the user for the price of a pizza:
```python
pizza_price = float(input('What is the price of the pizza? £'))
print('The pizza costs £', pizza_price)
```
If the user enters 12.99, Python converts the text "12.99" into the number (a float) 12.99, which can then be used in calculations

Floats also support arithmetic operations such as addition (+), subtraction (-), multiplication (*) and division (/)

***

## Challenge
* Prompt the user to enter their favourite pizza and favourite topping
* Print a message incorporating the pizza and topping. For example, saying it's a good choice and it's your favourite too (be creative!)

## Extra challenge (homework)
A pizza restaurant lets you build your own pizza

* Ask the user for the base price of a pizza
* Ask how many extra toppings they want
* Each topping costs £1.50
* Calculate and print the final price

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/1.3Lesson.py)


</details>