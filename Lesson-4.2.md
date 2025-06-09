## Modules and Random

### Modules

This lesson starts with the great news that YOU don't have to write all the code!

In fact, code to do common tasks in programming has probably already been written for you. This prewritten code is available to us in the form of *modules*

An example of a module is `datetime` which has lots of code to help us deal with, well er, dates and times

We just need to know how to import the module and then access the functions inside it

### Random

Another useful module is the `random` module that lets us generate random numbers

```python
import random # bring the prewritten random code into our code

print(random.randint(1, 10))
```

The `random` module has a method* in it called `randint` that produces a random whole number between two values you specify: `random.randint(lower_limit, upper_limit)`

```python

# Some more examples
print(random.randint(1, 3))  # Possible outputs: 1, 2, or 3
print(random.randint(5, 5))  # Always returns 5
print(random.randint(-2, 2)) # Possible outputs: -2, -1, 0, 1, 2
``` 

*A method is a type of function. We don't need to worry about the difference here, suffice to say a method is like a function that is tied to a specific piece of code (in this case the `random` module)

## Challenge #1
* Create a number guessing game! 
* The user has a pre-defined number of tries to guess a number between 1 and 10
* Give the user relevant messaging whilst attempting to guess the number
* HINT: You may need to use the `break` command to exit the loop
* HINT: Break the problem down into parts and test each part eg get the random part working first, then the guess, then the looping

## Solution
<details closed>
<summary>Reveal link to the solution</summary>

<br>
Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/4.2Lesson.py)
</details>

## Challenge #2 (no solution given)
Without writing any actual code, have a think about how you might code this and what the issues are:
* Make the guessing game more difficult by having the range between 1 and 50
* Give the user clues as to whether they are "cold, warm or hot"
* You will have to define what "cold, warm or hot" means yourself 

