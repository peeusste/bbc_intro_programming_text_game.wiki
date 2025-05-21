## Bringing it all together
### Summary
We looked at booleans, making decisions and loops
* `if`: Checks a condition and runs code if the condition is `True`
* `elif`: If the previous conditions aren't met, checks another condition
* `else`: Runs a default block of code if no previous conditions are `True`
* Only one block (from `if`, `elif`, or `else`) executes based on the first true condition

We used `while` loops as a way of cycling through pieces of code
* `while`: Repeatedly executes code based on a condition usually referencing a variable
* Condition: If `True`, the loop continues; if `False`, the loop stops
* Inside the loop: To ensure the loop stops, the variable used in the `while` condition should at some point be modified so the condition evaluates to `False` 
* Remember to watch out for unintentional infinite loops

### Back to our game
Let's bring loops and conditionals together in our text game.


Building on the code you saved from lesson 1, can you write some code that continually asks for input and prints 3 different outputs depending on the input?

It should also have a default output for inputs it doesn't recognise.

*Pay attention to the whitespace, and see what happens if you don't?*

<details closed>
<summary>Reveal code</summary>

```python
# Sequential order of instructions, input & output, loops and conditionals

while True:
    user_response = input('What do you want to do >')

    if user_response == 'help':
        print('Let me try to help you')
    elif user_response == 'sing':
        print('La la de da')
    elif user_response == 'order pizza':
        print("Spicy American is on its way")
    else:
        print("You typed - ", user_response, " - I don't know what to do about that")
```
</details>

---
*You will need to SAVE this file at the end as code2.py*