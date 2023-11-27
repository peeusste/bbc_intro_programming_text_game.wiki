## More decisions, compound conditionals

We already know how to make decisions in our code using a conditional statement.

```python
x = 5
y = 10
if x > y then:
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
## Practical exercise
* Ask the user about the weather and their preference for indoor activities
* Based on those two suggest an activity
* You can make this as simple or a complicated as you like but be sure to include multiple comparisons
* HINT: You could start by asking `"Is the weather good today? (yes/no)"` then `"Do you prefer outdoor activities? (yes/no)"`

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/3.2Lesson.py)


</details>