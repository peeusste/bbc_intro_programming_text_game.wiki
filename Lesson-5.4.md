## Finding and checking for data in your list or dictionary

We know we can display a list item by its index...

```python
my_list = ['bike', 'car', 'boat']
print(my_list[2])
```

and if we know the key, we can display the associated value in a dictionary...

```python
fruit_dict = {
   'apple': 'green',
   'banana': 'yellow',
   'strawberry': 'red'
}

print( fruit_dict['banana'] )
```

But what if we want to check if item exists in a list?   We can use the ```in``` keyword, like this...

```python
my_list = ['bike', 'car', 'boat']

if 'car' in my_list:
   print("I've found it")
else:
   print("I couldn't find it")
```

We can also use ```in``` to check if a key exists in a dictionary...

```python
fruit_dict = {
   'apple': 'green',
   'banana': 'yellow',
   'strawberry': 'red'
}
fruit = 'banana'

if fruit in fruit_dict:
   print( 'Found', fruit, "in the dictionary. Its colour is", fruit_dict[fruit])
else:
   print( 'Could not find', fruit, 'in the dictionary')
```

## Challenge
From a given dictionary containing a name and associated job role, write a Python program that performs the following:

* Prompt the user to enter a name. Check if this name exists in the dictionary. If the name exists, retrieve and display the person's role from the dictionary

* If the name does not exist in the dictionary, display a message indicating that the name was not found

You could use this data as a starting point but feel free to make up your own

```python
# Initial names and roles data

roles = {
    "Alicia": "Software Engineer", 
    "Sven": "Designer", 
    "Charlie": "Manager", 
    "Rani": "Business Analyst"
    }
```

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/5.4Lesson.py)


</details>
