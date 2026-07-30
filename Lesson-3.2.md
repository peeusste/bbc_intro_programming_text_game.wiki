## More decisions, compound conditionals

We already know how to make decisions in our code using a conditional statement:

```python
x = 15
y = 10
if x > y:
    print('x is bigger than y')
```

You can have multiple comparisons in one statement using a combination of the `or`, `and` or `not` keywords

This example uses `or`

```python

user_input = input('What do you want to do >')

if user_input == 'go' or user_input == 'move':
    print('you move forwards')

else:
    print('I don\'t know what to do')
```
## Challenge
* Write some code that asks the user for the temperature
* Decide whether the temperature is extreme. You can choose your own definition of what counts as extreme 
* If the temperature is extreme, print "Extreme temperature", otherwise print "Normal temperature" (or use your own wording or offer advice!)
* If you have used more than one `if` or `elif` statement, try and use a compound conditional

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/3.2Lesson.py)


</details>