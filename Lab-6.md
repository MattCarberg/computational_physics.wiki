# Lab 6: Planetary Motion
## The Goal

The goal of this lab is to model Earths orbit around the sun using various methods to find the most accurate way to model two body systems like this. Hopefully if accurate we can edit the code to model other orbits and maybe even evolve the code to work for three or more body systems.

## Methods

To use Methods like the Euler Method and the Euler-Cromer method we need to derive an equation for acceleration to find our velocity and from there our position. To do this we treated the orbit as circular motion setting the acceleration for circular motion equal to acceleration of gravity and getting the equation being 4*pi*x / r^3. With that equation we can utilize our methods said before.

## Needed Code
To use our methods we have a few different functions to use, including an initialization function, a distance function and of course or main calculation function. To clean it up we also created a make plots function and a main function that does everything all at the same time.

the calculation function including both Euler and Euler-Cromer method looks like...
```python 
def calculate(t,x,y,vx,vy,dt,cromer = True):
  for i in range(1,len(x)):
    t[i] = t[i-1] + dt
    # calculate Rse
    # calculate new Vx
    # calculate new Vy

    vx[i] = vx[i-1] + ((-4*np.pi**2 * x[i-1]) / (dist(x[i-1],y[i-1])**3) ) * dt
    vy[i] = vy[i-1] + ((-4*np.pi**2 * y[i-1]) / (dist(x[i-1],y[i-1])**3)) * dt
    if cromer == True :
      x[i] = x[i-1] + vx[i] * dt
      y[i] = y[i-1] + vy[i] * dt
    elif cromer == False :
      x[i] = x[i-1] + vx[i-1] * dt
      y[i] = y[i-1] + vy[i-1] * dt

  return t,x,y,vx,vy
```
## Plots
Using the Euler-Cromer method we achieved orbit models that look like 
![image](https://github.com/user-attachments/assets/7fa15376-8ad2-44e5-9a4c-d5b1fffa222a)


## Different Method
Using the regular Euler Method we returned plots that looked like this
![image](https://github.com/user-attachments/assets/3964a6c4-c20f-44d2-b93b-ec3731b654bc)

from this you can see that the Euler Method is not suitable to model Orbits. This checks out because from last weeks lab we saw that the same method could not be used for modeling simple harmonic oscillators which includes radial movement and sometimes orbits can be modeled like simple harmonic oscillators.
