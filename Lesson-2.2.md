## Loops

Loops are a common programming structure that keep repeating statements or code until certain conditions are met.

We will be looking at a `while` loop.

With `while` loops we can execute a set of statements as long as a condition is `True`.

```python
x = 1
while x == 1: # Any following statements will be executed as long the condition (x is equal to 1) is True
   print(x) 
```
Which is the same as

```python
x = 1
while True: 
   print(x)
```
It is common to use loops with a counter value, so that the body of the loop is executed a certain number of times

This snippet of code prints out every other number between 5 and 15
```python
i = 5
while i < 15:
  print(i)
  i = i + 2
```

Loops become really powerful when they are controlled by external factors such as user input
```python
stop_value=int(input("How many numbers shall I print"))
i = 0
while i < stop_value:
  print("Number:",i)
  i +=1 # Note the shorthand way of writing i = i + 1
```
**Sidenote**: You can use the break statement to exit a loop at any time
```python
# This program will keep asking the user for input until they type "exit"
while True:
    user_input = input("Enter something (type 'exit' to quit): ")
    if user_input == 'exit':
        break
    print("You entered:", user_input)
```

## Challenge
* Create a countdown timer that counts down from a specified number entered by the user until it reaches zero
* Use appropriate messaging, like at a rocket launching!

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/2.2Lesson.py)


</details>