## Storing values in variables

Variables are ways of storing data or information

```python
x = 5
y = "fred"
print(x)
print(y)
```

Variables can be of different **types** e.g. x = 5 is an integer and y = "fred" is a string

You can change the value of variables (and the type)

```python
x = 4
print(x)
x = 'fred'
print(x)
```

This won't work because you can't add (arithmetically) an integer to a string
```python
x = 4
print(x)
y = 'fred'
print(x+y)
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

It's normally good practice to use descriptive variable names to aid readability of your code

```python
age = 54
personsName="Simon"
print(personsName, 'is', age, 'years old')
```
## Practical exercise
* Create two variables for two people's names and two for their ages. Assign them some values
* Print out their names, ages and combined age