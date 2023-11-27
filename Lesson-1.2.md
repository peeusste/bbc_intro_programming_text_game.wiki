**[1.1 Printing](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.1) | 1.2 Variables | [1.3 Getting input](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.3) | [1.4 Bringing it all together](https://github.com/peeusste/bbc_intro_programming_text_game/wiki/Lesson-1.4)**

***
## Storing values in variables

Variables are ways of storing data or information

```python
x = 5
y = "fred"
print(x)
print(y)
```

Variables can be of different **types** e.g. x = 5 is an integer and y = "fred" is a string

Integers are just whole numbers that can be negative, zero or positive eg -6, 0 or 153

You can even ask Python what the type of a variable is by (not unsurprisingly) using the `type` keyword

```python
any_string = "This is a string"
print(type(any_string))
```
You can use 'single quotes' or "double quotes" to denote strings. 

You can change the value of variables (and the type).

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
A = "lilly"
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
x = 54
print('Simon is', x, 'years old')
```

It's normally good practice to use descriptive variable names to aid readability of your code. Python favours snake_case (words separated with underscores) over camelCase (words joined together, and the first letter of each subsequent word is capitalized)

```python
age = 54
persons_name = "Simon"
print(persons_name, 'is', age, 'years old')
```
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