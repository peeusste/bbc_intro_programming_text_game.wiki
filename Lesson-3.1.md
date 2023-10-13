## Managing data in a list

We have looked at how we can store and alter information using variables.  But sometimes we need something more powerful to manage data.  

In programming there are usually many different ways to represent data.  In Python there are also several ways and we are going to look at a couple of them, the first one is a ```list```.

We can create a list like this...

```python
mylist = ["apple", "banana", "cherry"]
print(mylist)
```
Lists have an order and can individual items can be accessed.  
*Note, the first item has an index of 0*

```python
mylist = ["apple", "banana", "cherry"]
print(mylist[1])
```

We can use a variable and ```while``` loop to step through (or iterate) through a list.

```python
mylist = ["apple", "banana", "cherry"]
x = 0

while x < 2:
   print('in my list I have', mylist[x])
   x = x + 1
```
