## Functions, tidying up and refactoring your code
### Functions
Functions are just named blocks of code that you can call whenever you want

You use the `def` keyword to define a function, then call it using the name you gave it

```python
def say_hello():
  print("Hello from this function")

say_hello()
```

### Creating a function

What if we take out the code for looking around, and create our own function that we can call anywhere we want in the code.  It's a bit like bringing in the random code, but instead, this time it's our own code.

Our function could look a little like this...

```python
def look_around(r):
    print('you are in', rooms[r]['description'])

    if randint(1, 5) == 1:
        x = randint(1, 3)
        if x == 1:
            print('a cold wind blows from somewhere...')
        elif x == 2:
            print('you notice a strange smell...')
        elif x == 3:
            print('a fly buzzes around annoyingly...')
    print()
```

### Passing a parameter into our function

You can pass data, known as parameters, into functions. We've seen this already with Pythons built-in functions like `input`, `replace` and `split`

To pass data into a function you just put it in the parentheses after the function name, either explicitly or as a named variable. 
```python
def say_hello(person):
  print("Hello,", person)

say_hello("Sanjay")

user_name = input("What's your name?")
say_hello(user_name)
```

### Refactoring code

Quite often as you write code and explore the problem you are trying, you may realise that you can if you turn distinct blocks of code into something that's reusable like a function.

For example, if you were asked to write a piece of code to calculate the area of a rectangle you might come up with something like this:
```python
width = 5
height = 10
area = width * height
print("The area of the rectangle is:", area)
```
Whilst this is great, it would be much nicer if we could re-use parts of the code. To do this we refactor it and turn the calculated bit into a function

```python
def calculate_area(width, height):
    return width * height

width1 = 5
height1 = 10
print("The area of the first rectangle is:", calculate_area(width1, height1))

width2 = 7
height2 = 8
print("The area of the second rectangle is:", calculate_area(width2, height2))
```

Obviously, with a simple piece of code this may seem quite straight-forward but as your programs grow in size and complexity refactoring to make your code simpler and more readable becomes important

When to refactor is usually quite a subjective decision.  You can spend more time refactoring than actually writing new code so it's a balance. Often a good marker is if a third person is starting to struggle to understand your code, then it's probably time to consider a refactor.

