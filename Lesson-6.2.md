## Functions, tidying up and refactoring your code
### Functions
Functions are just named blocks of code that you can call whenever you want

You use the `def` keyword to define a function, then call it using the name you gave it

```python
def say_hello():
  print("Hello from this function")

say_hello()
```

Now, it's time to have look at code we have written so far for our text adventure. Notice how our nice random atmospheric effect only runs once during the first description at the start of the game.

It would be nice if you got the chance of that effect every time you move to a new room. Also I'd like to make the effect a bit more interesting like this:

```python
if randint(1, 5) == 1:
    x = randint(1, 3)
    if x == 1:
        print('a cold wind blows from somewhere...')
    elif x == 2:
        print('you notice a strange smell...')
    elif x == 3:
        print('a fly buzzes around annoyingly...')
```

### Exercise 
Add the above random effects code to game so that it runs not just at the start but also every time you move to a new room.

---

What you may have ended up with is code like now (link to example)

There is quite a lot of code being duplicated.  And if we want to add extra effects we will need to edit the code in 2 places.  This is extra work, brings a risk of us making a mistake and is a great opportunity for us to refactor the code.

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

### Calling our function

```python
look_around(current_room)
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

We can reuse this new function a third time by introducing the option for the player to type '''look''' at any point.  We don't have to write all the code again, just calling the function again.

And if we want to change the code for looking around we only have to do it one place.

### Refactor the moving around code

Even though we only use this code once, it's getting quite complicated in the middle of our loop.  By pulling that code into it's own function we can tidy up our code and make it easier to read.

<<< Summarize Refactoring benefits >>>
* When to refactor is usually quite a subjective decision.  You can spend more time refactoring than actually writing new code so it's a balance.  Often a good marker is if a 3rd person is starting to struggle to understand your code, then it's probably time to consider a refactor.

