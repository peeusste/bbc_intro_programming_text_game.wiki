## Managing data in a list

We have looked at how we can store and alter information using variables.  But sometimes we need something more powerful to manage data.  

In programming there are usually many different ways to represent data.  In Python there are also several ways and we are going to look at a couple of them, the first one is a ```list```.

We can create a list like this...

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

We can use a variable and ```while``` loop to step through (or iterate) through a list.

```python
my_fruits = ["apple", "banana", "cherry"]
x = 0

while x < 3:
   print('In my list I have', my_fruits [x])
   x = x + 1
```
