## More decisions, compound conditionals

We already know how to make decisions in our code using a conditional statement.

```python
x = 5
y = 10
if x > y then:
    print('x is bigger than y')
```

You can have multiple comparisons in one statement.

```python

user_input = input('What do you want to do >')

if user_input == 'go' or user_input == 'move':
    print('you move forwards')

else:
    print('I don\'t know what to do')

```
## Practical exercise
* Following on from the previous exercise about films...
* Display what the favourite film was (ie the one with the highest rating) and its rating
* Can you see any issues and how would you resolve this?
* HINT: what if two films have the same rating?
