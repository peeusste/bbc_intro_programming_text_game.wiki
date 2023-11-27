## Splitting up text

We have already seen how we can store text (or a string) in a variable.

```python
text = 'Hello!'
more_text = 'This is a sentence'
```

We can split a string variable into a list using the `split` method. You just need to supply which character you want to use as the separator. In a normal sentence this would just be a space.

```python
text = 'To be or not to be that is the question'

my_list = text.split(' ') # Split the text that is separated by spaces into my_list 

print(text)
print(my_list)
print(my_list[6])
```

It is important to note that you cannot change the contents of the original string, and in each case a new string is returned.
## Replacing or removing text

Python has a whole load of built-in methods that you can use on strings such as converting to upper/lower case or replacing a character with another. More of which later!

## Practical exercise
* Take the famous quote: "The course of true love never did run smooth" (or use your own quote)
* Split the quote at every space to get individual words
* Print out the list of words
* Count and print the number of words in the quote
* Print out the first word and the last word

## Solution
<details closed>
<summary>Reveal link to the solution</summary>
<br>

Remember to use the back button to return here!
<br>

[Suggested solution here](https://github.com/peeusste/bbc_intro_programming_text_game/blob/main/Lessons/5.3Lesson.py)


</details>