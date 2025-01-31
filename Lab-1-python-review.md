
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


## conditionals
conditionals are very important to solve a large variety of problems. They are typically used inside loops and functions and are very common to see

```python
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
if x == y :
  print('equal')
else:
  print('not equal')

for i in range(len(x)):
  if x[i] == y[i] :
    print('equal')
  else:
    print('not equal')
```
the above code was my view of how to solve the problem, seeing if x and y are equal. By using an initial conditional to see if they are equal and then conditionals in a loop to print out values where they are equal and not equal

## Functions
Functions make it possible to write code that we can be reused and called back very easily

```python
def feet2miles(feet):
  return feet / 5280
```
You can call this function back any time by typing feet2miles() and in the parenthesis type what you want to convert

## Plotting and Problem Solving

We had this problem..
'Suppose you are standing on a cliff 50 meters high. You throw a ball almost straight up with a velocity of 15 m/s. It misses the edge of the cliff on the way down so it will continue all the way to the ground below.

Neglecting air resistance, solve for the height, velocity, and acceleration of the ball as a function of time. '

by using various kinematic equations We can solve for these values and here is my code for all of that..

```python
# what we have
g = 9.81  
v0 = 15   
y0 = 50   

# time to hit the ground (solving y(t) = 0)
t_fall = (-v0 + np.sqrt(v0**2 + 2 * g * y0)) / g

# time array from 0 to time of flight
t = np.linspace(0, t_fall)

# position, velocity, and acceleration as functions of time
y_t = y0 + v0 * t - 0.5 * g * t**2
v_t = v0 - g * t
a_t = -g * np.ones_like(t)

fig, axs = plt.subplots(3, 1, figsize=(8, 10))

# position 
axs[0].plot(t, y_t)
axs[0].set_title("Position vs. Time")
axs[0].set_xlabel("Time (s)")
axs[0].set_ylabel("Position (m)")

 #velocity 
axs[1].plot(t, v_t, 'orange')
axs[1].set_title("Velocity vs. Time")
axs[1].set_xlabel("Time (s)")
axs[1].set_ylabel("Velocity (m/s)")

# acceleration
axs[2].plot(t, a_t, 'green')
axs[2].set_title("Acceleration vs. Time")
axs[2].set_xlabel("Time (s)")
axs[2].set_ylabel("Acceleration (m/s²)")

plt.tight_layout() # this makes it look good and not overlap.. Very important
```
This should spit out three graphs with position velocity and acceleration respectively