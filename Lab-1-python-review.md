
# Lab 1 Overview
In lab 1 of Computational Physics we completed a notebook reintroducing various basic python skills to remind the students before we dive into harder areas in python.

## formatting printing

Formatting printing is a great way to print variables and not be left with so many decimal places it's hard to read. used by putting an f before a double quote and using the squiggly brackets to print the variable formatted printing or an f statement should look like this.
```python
print(f"my ratio = {myratio}")
# or with only two digits after the float point
print(f"my ratio = {myratio:.2f}")

```
## List
This section deals with indexing and adding list
### first we have indexing a list of numbers
```python
#first we start with a list
fib = [1,2,3,5,8,13,21,34,55,84]
# then we can index the first number as 
print(fib[0])
#or find the length with
print(len(fib))
```
### next we have a list of strings
```python
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']
#we can index the strings like the numbers
print(words[0]) # this should return 'Once upon a '
#same as the length
print(len(words))
#you can also use the index to find out how many characters in the string there are
print(len(words[0])) # should return 9 for 'Once upon a '
```

### Adding list 
adding list is relatively easy with python
```python
a = [1,2,3]
b = ['one','two','three']
a + b should equal [1,2,3,'one','two','three']
```

##Loops
this section goes over the various uses of for and while loops. 
### While Loops

you can use while loops for something as simple as counting numbers until a certain point
```python
i = 0
while i <= 10 :
  if i %  2 == 0:
    print(i)
    i += 1
  else :
    i+=1
```
and something as specific as adding multiples of three until the sum reaches 100 

```python
answer = 0

while answer <= 100:
  for i in range(0,100):
    if i % 3 == 0 and answer == 97:
      answer = answer + i


answer

```
### For Loops
For loops are very helpful for indexing a larger list and performing any action on every value throughout this list. Here is an example of a list that also uses conditionals to print even numbers from 0 to 10

```python
xx = np.arange(20)
for i in range(len(xx)):
  if xx[i] <= 10 :
    if xx[i] %2 ==0 :
      print(xx[i])
    else:
      xx[i] += 1
```
In the loop I made it so that there was only values 10 and under can be put in and the % 2 ==0 means if the remainder when divided by 2 is zero, meaning an even number 