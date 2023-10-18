## Modules and Random

### Modules

This lesson starts with the great news that YOU don't have to write all the code!

In fact code to do common tasks in programming have probably already been written for you. This prewritten code is available to us in the form of *modules*.  

An example of a module is `datetime` which has lots of code to help us deal with, well er, time and dates!

We just need to know how to import the module and then access the functions inside it.

### Random

Another useful module is the `random` module that lets us generate random numbers.

```python
import random # bring the prewritten random code into our code

print(random.randint(1, 10))
```

The `random` module has a method* in it called `randint` that produces a random whole number between two values you specify.

```python
random.randint(start, stop)
``` 