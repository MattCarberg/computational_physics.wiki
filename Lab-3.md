# Lab 3 , Euler Radioactive Decay

## Euler Method

The Euler Method includes using an initial value and then the rate of change or derivative to solve how anything is supposed to act in a certain amount of time, when looking at generic nuclei decay, the rate of change is the original number divided by then half life multiplied by the time step amount.

## Analytic Method

By solving the differential equation for the number of nuclei there is a certain equation I will put down below later and that is how that equation was gathered. 

## Intialization

The first function we thought to use was an initialization function, This function creates are arrays and takes account time steps for the creation of those being..

```python
def initialize(N0,tau,tmax,dt): 
  steps = int(tmax / dt)
  t = np.linspace(0,100,steps) * 0 
  n_nuclei = np.linspace(0,100,steps) * 0
  n_nuclei[0] = N0 # to make the first value the initial value
  return t , n_nuclei
```

## Calculation

Now we want to calculate what is actually going into these arrays we created in the initialization function.
```python
def calc(t,n_nuclei,tau,dt):
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - (n_nuclei[i-1] / tau) * dt
    t[i] = t[i-1] + dt
  return t , n_nuclei
```

## Plotting

Now it's time for plotting!!! I had plotted the Euler method with time steps at .05 and the analytical method with the equation being the initial value multiplied by e raised to the - time over half life

```python
tarray = calc(t,n_nuclei,tau,dt)[0]
nucleiarray = calc(t,n_nuclei,tau,dt)[1]
plt.scatter(tarray,nucleiarray,s = 5,color = 'black', marker = 's')

# plot the analytic solution using a solid black line
x = np.linspace(0,5,int(tmax / dt))
y = N0 * np.e**(-tarray / tau)
plt.plot(x,y, color = 'red')
plt.title('analytic vs computational solution')
```
![image](https://github.com/user-attachments/assets/6fc8bdf8-5610-4e61-8b94-66958922286b)

##plotting with different time steps

We wanted to change the time steps but with the same initial values and compare how the graph would look all plotted against each other. the code required was...
```python
plt.figure(figsize = (12,6))

plt.plot(tarray,nucleiarray,color = 'black', label = '.05  time skip')
plt.plot(tarray,nucleiarray,color = 'black', marker = 'o',markersize = 3) #label = '.05  time skip')

plt.plot(t5,n_nuclei5, color = 'red', label = '.5  time step')
plt.plot(t5,n_nuclei5,marker = 'o', color = 'red',markersize = 3)#, label = '.5  time step')


plt.plot(t2,n_nuclei2,color = 'orange', label = '.2  time step')
plt.plot(t2,n_nuclei2,marker = 'o',color = 'orange',markersize = 3)#label = '.2  time step')

# code to plot the analytic solution

x = np.linspace(0,5,100)
y = N0 * np.exp(-x / tau)
plt.plot(x,y, color = 'cyan', label = 'analytic solution')
plt.plot(x,y,marker = 'o', color = 'cyan',markersize = 2)#, label = 'analytic solution')
plt.legend()
plt.xlabel('Time')
plt.ylabel('Number of Nuclei')
plt.title('Half life of Nuclei')
```
![image](https://github.com/user-attachments/assets/a7759df8-a1a7-4719-92a9-5e3b9819eee0)


# In Class Bicycle Euler Method

In lecture we decided to compare a bicyclist's velocity before and after acknowledging air resistance. To do this we were negligible to air resistance in the first part and then added air resistance with the equation the force of drag = B2*v^2 where B2 is made of values with air density and other relevant qualities.

##without resistance

I created a series a code to find the acceleration , initialize, and calculations... here they are
```python
def acc(P,m,v):
  a = P / (m * v)
  return a



def init(v0,tmax,dt):
  steps = int(tmax / dt)
  v = np.zeros(steps)
  t = np.zeros(steps)
  v[0] = v0
  return v,t


def calc(t,v,dt,P,m):
  for i in range(1,len(v)): # starting at one is important because otherwise the v array does not start at the initial values
    v[i] = v[i-1] +  acc(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return v,t
```

these are all the functions used in the next part which is the plotting part which is below

```python
P = 400
m = 70
v0 = 4
dt =.1
tmax = 200

# call initialize and save output as t,v
v,t = init(v0,tmax,dt)
# call calculate, and save output as tnoair,vnoair
vnoair , tnoair = calc(t,v,dt,P,m)

# plot velocity vs time with a line
# be sure to label the x and y axes
# include a legend and figure title
plt.plot(tnoair,vnoair)
plt.ylabel('velocity')
plt.xlabel('time')
print(vnoair)
print(tnoair)
```
![image](https://github.com/user-attachments/assets/988b94f3-c733-43bb-9f60-400b3592233f)

## Now With Air Resistance

now taking account of the air resistance...
```python
def accel_resist(P,m,v,B2):
  a = P/(m*v) - ((B2*v**2)/ m)
  return a
```
we can find what the velocity of the bicyclist with air resistance using the same steps we used prior just using a different acceleration
```python
# open a figure, and make your figure size (10,8)
plt.figure(figsize = (10,8))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tair,vair, color = 'blue',ls = '--' ,label = 'With air resistance')
# plot velocity with air resistance vs time with a dashed line
plt.plot(tnoair,vnoair, color = 'black', label = 'without air resistance')
# be sure to label the x and y axes
plt.ylabel('velocity (m/s)')
plt.xlabel('time (s)')
# include a legend and figure title
plt.legend()
plt.title('bicyclist with and without air resistance')
```
![image](https://github.com/user-attachments/assets/551a3a09-c822-461d-b499-3c6ee7587c32)



