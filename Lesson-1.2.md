**[1.1 Printing](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.1) | 1.2 Variables | [1.3 Getting input](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.3) | [1.4 Bringing it all together](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.4)**

***
## Storing values in variables

Variables are ways of storing data or information

```python
x = 5
y = 'fred'
print(x)
print(y)
```

Variables can be of different **types** e.g. x = 5 is an integer and y = 'fred' is a string

Integers are just whole numbers that can be negative, zero or positive eg -6, 0 or 153

You can use 'single quotes' or "double quotes" to denote strings, for example ```y = "fred"```

You can change the value of variables (and the type)

```python
x = 4
print(x)
x = 'fred'
print(x)
```

The following won't work because you can't add (arithmetically) an integer to a string
```python
x = 4
print(x)
y = 'fred'
print(x+y) # This will give an error if you try and run it
```


Variable names are case sensitive

```python
a = 4
A = 'Mira'
print(a)
print(A)
```

You can increase (increment) variables by an amount

```python
x = 1
print(x)
x = x + 1
print(x)
```

You can print text and variables together

```python
x = 64
print('Mira is', x, 'years old')
```

It's normally good practice to use descriptive variable names to aid readability of your code. Python favours snake_case (words separated with underscores) over camelCase (words joined together, and the first letter of each subsequent word is capitalized)

```python
age = 64
persons_name = 'Mira'
print(persons_name, 'is', age, 'years old')
```
***
**Nerdy sidenote**

Python also has floats, which are numbers with decimal places, such as 9.99 or 3.5.

One thing to remember is that `input()` always returns a string. If you want to use a number with decimals in a calculation, you need to convert it using `float()`.

For example, if we ask the user for the price of a pizza:
```python
pizza_price = float(input('What is the price of the pizza? £'))
print('The pizza costs £', pizza_price)
```
If the user enters 12.99, Python converts the text "12.99" into the number (a float) 12.99, which can then be used in calculations.

Floats also support arithmetic operations such as addition (+), subtraction (-), multiplication (*) and division (/).

***
## Challenge
* Create two variables for two people's names and two for their ages. Assign them some values
* Print out their names, ages and combined age

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/1.2Lesson.py)


</details>