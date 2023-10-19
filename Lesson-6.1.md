## Upper and lowercase strings & a refactor

### upper() and lower()


### time to tidy (refactor) our code

It's time to have look at code we have written so far for our text adventure. Notice how our nice random atmospheric effect only runs once during the first description at the start of the game.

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

*** Exercise 
Add the above random effects code to game so that it runs not just at the start but also every time you move to a new room.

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

### Passing a parameter into our function

