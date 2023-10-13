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

while True:
    user_input = input('What do you want to do >')

    if user_input == 'go' or user_input == 'move':
        print('you move forwards')

    else:
        print('I don\'t know what to do')

```