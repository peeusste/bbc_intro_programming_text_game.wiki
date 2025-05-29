## Managing data in a list

We have looked at how we can store and alter information using variables.  But sometimes we need something more powerful to manage data 

In programming there are usually many different ways to represent data.  In Python there are also several ways and we are going to look at a couple of them. The first one is a ```list```

We can create a ```list``` like this:

```python
my_fruits = ["apple", "banana", "cherry"]
print(my_fruits)
```
Lists have an order and individual items can be accessed by referencing the position of the item using square brackets: `[position]`


```python
my_fruits = ["apple", "banana", "cherry"]
print(my_fruits [1])
```
*Note, the first item has an index of 0 so in this case `my_fruits [1]` is "banana"*

If we try to access an element that doesn't exist, we'll get an `IndexError`. For example `my_fruits [3]`

Python has several built-in helper methods that you can use on lists. For example, to find out how long a list is use `len`
```python
my_fruits = ["apple", "banana", "cherry"]
print("Number of items in list:", len(my_fruits))
```
We can use a variable and ```while``` loop to step through (or iterate) through a list:

```python
my_fruits = ["apple", "banana", "cherry"]
x = 0

while x < len(my_fruits):
   print('In my list I have', my_fruits [x])
   x = x + 1
```

You can add an item to the end of a list using the `append` method, or remove using the `remove` method:
```python
my_fruits = ["apple", "banana", "cherry"]
my_fruits.append("strawberry")
print (my_fruits)

# You can easily remove items
my_fruits.remove("apple")
print (my_fruits)
```

## Challenge #1

* Create a list of your favourite films 
* Print out the name of each film with an appropriate message
* The films could be  "Citizen Kane", "The Matrix", "The Godfather" and "The Shawshank Redemption"
* Try adding a new film and removing an existing film using the append and remove methods

## Challenge #2
* Using the same list of films, prompt the user with the name of the film and ask for a rating for that film
* Print out the films and their corresponding ratings
* HINT: Create an empty list to store the ratings in 

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/3.1Lesson.py)


</details>