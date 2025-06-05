## Dictionary of dictionaries

*Don't Panic!*

This might seem quite complicated at first but once you understand this you'll see how we can now represent a lot of data about the world around us.

We have already seen how we can create a dictionary...

```python
myDict = {
    'name': 'Simon',
    'placeOfBirth': 'London',
    'age': 54
}
```

If we wanted to create a data structure to capture the details of several people we could combine a dictionary of each of them together into a combined dictionary like this:

```python
people = {
    'simon': {
        'name': 'Simon Smith',
        'placeOfBirth': 'London',
        'age': 54
    },
    'rani': {
        'name': 'Rani Yadav',
        'placeOfBirth': 'Newcastle',
        'age': 32
    }
}

print( people['simon'] ) # print out the whole of the sub-dictionary 'simon'
print( people['simon'] ['age'] ) # print out just one value of the sub-dictionary 'simon'
```
* 'Simon Smith' and 'Rani Yadav' are names (values) in the nested dictionaries 
* 'simon' and 'rani' are the keys in the outer dictionaries 
* You need a comma after each of the nested dictionaries
* Nested dictionaries use a colon instead of an equal sign
* Whitespace really helps here to help you understand your data


This is quite a complex step forward so spend some time understanding this and refer back to the previous lesson on simple dictionaries if you need to.

## Challenge
* Create your own dictionary of dictionaries
* Create a similar structure to the one above but personalise it. (Try to do it from scratch and build/test/run as you go)
* It could be your friends and family, or characters in your favourite Netflix series
* Print some of the details to the screen

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/5.1Lesson.py)


</details>