# Euler Method with simple harmonic motion

In our computational physics class we have been using the Euler method for a while to study systems. The Euler method involves using differential equations to see how any system changes rather than using analytic solutions. For position or velocity to find the new value we use the value at the last time step and add how the system changes being velocity and acceleration respectively. 

## Analytic Solution

We imported data of what a perfect SHO should look like and made use of the analytic solution being x = Acos(theta*t - phi) where A is the amplitude, t is the time and phi is the phase shift. Using this code we achieved the graph below
```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def SHO(A,omega,phi,t):
  #t = np.linspace(0,5,100)
  y = A * np.cos(omega * time - phi)
  return y
  
# enter your code to plot your data and analytic solution
# be sure to use your function
plt.figure(figsize = (10,6))

y = SHO(A,omega, - np.pi / 4,time)
plt.plot(time,y, label = 'fit')
plt.plot(time,pos, color = 'red',label = 'data')
plt.ylabel('position')
plt.xlabel('time')
plt.legend()
```
![image](https://github.com/user-attachments/assets/3d2ca68a-2ae0-449a-b5ca-7faecf81c568)

## Euler Method

First to use the Euler method you need to solve for acceleration. Luckily we know that the force of a spring is -kx. Using Newtons second law we find the ma = -kx and can easily solve that a = -kx/m. With that we can use the Euler method to find our array of positions. First we must create our initialize and acceleration functions but those are rather straightforward. Our calculate function now looks like...
```python
def calculate(tray,xray,vray,k,m,dt):
  """
  description:
gives our arrays being time, position and velocity
  parameters:
tray,xray,vray,k,m,dt
  return: tarray,xarray,varray
  """
  
  for i in range(1,len(vray)):
    vray[i] = vray[i-1] + acceleration(k,m,xray[i-1]) * dt
    xray[i] = xray[i-1] + vray[i-1] * dt
    tray[i] = tray[i-1] + dt
  return tray,xray,vray
```
and when plotted alongside our data and analytical fit...
![image](https://github.com/user-attachments/assets/ece2b01f-8927-42df-8482-e2b8f6c3c123)
We can see that our Euler method is accurate in the very beginning but soon tails off and goes crazy.

### Energy in Euler
In any SHO energy should be conserved and when using the equation E = 1/2 mv**2 + 1/2kx**2 with our Euler method arrays our energy look like
![image](https://github.com/user-attachments/assets/5be981ae-a32b-406e-a370-ffb0857996f8)
where you can easily see that energy is not conserved

## Euler-Cromer

Another method alike the Euler method is the Euler-Cromer method where instead of using the previous velocity to find position, the velocity at that time is used.
```python
#instead of: 
x[I] = x[I-1] + velocity[I-1] * dt
#we use 
x[I] = x[I-1] + velocity[I] * dt
``` 
When the results are graphed they are much more accurate for an oscillator. When graphed on top of our other solutions it looks like
![image](https://github.com/user-attachments/assets/12b7a675-e062-4454-81f7-85c0a2f568f6)

### Euler-Cromer Energy

With our position using this method being much more accurate it is worth to see if energy is conserved. Using the same equation as earlier instead with out values gotten from the Euler-Cromer method we can find that energy is conserved
![image](https://github.com/user-attachments/assets/a3238c53-b2e8-4824-bfc2-dda2204cd2e9)



