## Making decisions with conditionals

### Boolean
A boolean is the simplest data type; it’s either `True` or `False` (note the capitalisation)

Booleans can be used when we need to run one part of our code only `if` a certain condition is met

```python
car_is_broken = True
if car_is_broken == True: 
    print("I am taking the bus!")
```

***

**Nerdy sidenote**

The use of whitespace here is very Python specific. Other languages have different conventions and rules. 

You can use spaces or tabs but spaces are preferred after the initial ```if``` statement (just be consistent). You may get an error if you miss spaces/tabs out (depending on the editor you are using).

Also, note that case is important. Keywords like ```if``` have to be lowercase. ```True``` and ```False``` are *values* (built-in constants, in fact).  These have to have an initial capital. See what errors you get if you break these rules.

***

Just as in English we don't need to say "if the car is broken is true", we can just write:
```python
car_is_broken = True
if car_is_broken: 
    print("I am taking the bus!")
```

Say we wanted to test if a number was greater than 3, we can also test for this using the `if` statement

```python
x = 5
if x > 3:
   print("x is a number greater than 3")
``` 
If we wanted to check if the previous conditions was not true but meets some other condition we can use `elif`

```python
# Test with x=1 and x=5; then x=3
x = int(input("Enter a number:")) 
if x > 3:
   print("x is a number greater than 3")
elif x < 3: 
    print("x must be less than 3!")
``` 

Finally, the `else` keyword catches everything else:

```python
# Try x=3 now
x = int(input("Enter a number:")) 
if x > 3:
   print("x is a number greater than 3")
elif x < 3: 
    print("x is a number less than 3")
else:
    print("x must be equal to 3!")

``` 


Here is a list of common conditional operators which can be combined with the `if` statement

* Equals: `a == b`
* Not Equals: `a != b`
* Less than: `a < b`
* Less than or equal to: `a <= b`
* Greater than: `a > b`
* Greater than or equal to: `a >= b`

# Challenge
* Set a predefined password (as a string)
* Prompt the user to enter a password 
* If they enter the wrong password display an error message. If it's correct then display a success message
## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/2.1Lesson.py)


</details>
