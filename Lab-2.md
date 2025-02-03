# Reading Data in and Plotting
## Reading Data
We started the second lab by learning how to use wget in python. Code like wget from linux can be called in google collab by putting an exclamation point before it and it will look like this below. We can also use numpys useful np.loadtxt which goes hand in hand with wget
```python
!wgetd
# this will spit out a string of how the information is saved
# then you can use np.loadtxt() to read that data in
np.loadtxt('saved string')
```
## Plotting
We used the data from our wget from a UMichigan page to create a HR diagram. A HR diagram is the most fundamental plots in astronomy that plots stars temperature vs their magnitudes, from this plot we gather our classification of stars.
in the plot below you will see some classifications are on the pot using plt.text(). The code done to plot is below
```python
plt.figure(figsize=(7,6))


# set alpha=.2 so you can see the points better
plt.plot(temp,mag,'b*' , alpha =.2 )

# limit the x range to (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the y range to (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.ylabel('temperature')
plt.xlabel('magnitude')

# the sequence in the lower left is white dwarfs


plt.text(8000,16, 'White Dwarfs', fontsize = 12)


plt.text(5000,-2, 'Giants',fontsize = 12)
```

![image](https://github.com/user-attachments/assets/ef818dc5-ca08-490a-8085-2ff506fa4cc6)


and to add color values for the temperatures of every star on the plot you can add..
```python
plt.scatter(x,y, color = x, colormap = '()'
```
colormaps can be found on the Matplotlib website and the output should look like
![image](https://github.com/user-attachments/assets/51c351c7-eed7-4e7f-84c5-03315e6c8906)

### Polar Plotting

We also learned how to make a polar plot, with the most important part to remember being subplot_kw{'projection': 'polar'}
```python
# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True) # for the grid
```
![image](https://github.com/user-attachments/assets/60bcec08-fcb4-4973-9428-c560e60d8daf)

# Displaying Photos

Using Wget again we can find a path after the download we can call into a Matplotlib function that looks like
```python
 myimage = image.imread("Siena_Obs_3.jpg")
# where the siena_obs_3.jpg was gathered from the !wget statment
plt.imshow(myimage)
```
# Fitting a line to data

 to fit a line, numpy's polyfit is great. to show this we used data from Millikans original photoelectric experiment to make a plot where the line of best fit is important to find the work function of the material used, and you can find that with the intercept
```python

df = np.loadtxt('millikan.txt') # using the helpful np.loadtx()
h = 6.626e-34 
e = 1.6e-19
#V = (h/e) * freq - phi  this is the photoelectric equation
# big ups grace for teaching me the colon to index Cause I could not figure that out
Volts = df[:,1]
freqs = df[:,0]
he = h/e
plt.scatter(Volts, freqs *he)
plt.xlabel('Volts')
plt.ylabel('Frequency * h/e')
c = np.polyfit(Volts, freqs * he,1) # this is the polyfit that finds the line of best fit
# these next two are also super important
xline = np.linspace(np.min(Volts),np.max(Volts),100) 
yline = np.polyval(c,xline)
plt.plot(xline,yline, color = 'red')
```
![image](https://github.com/user-attachments/assets/0204194a-9bbd-460d-aa99-966b439a984b)

## Histograms

The most important thing with the histogram is the plt.axvline() that places a vertical line on the histogram. I used this to denote the mean and the standard deviation
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# use plt.axvline()
plt.axvline(np.mean(gauss_values) , color = 'red')

mean = np.mean(gauss_values)
plt.axvline(mean - std, color = 'orange')
plt.axvline(mean + std, color = 'orange')


# the STD sits around -1 and 1 the more values there are
```

## Multipanel Plots

in any case where its important to have various plots in one place especially to compare them the subplot function from matplotlib is super useful. I made a graph of sine, cosine, and tangent and then one with all of them on the same plot
```python
theta = np.linspace(0,2*np.pi,100)
cos = np.cos(theta)
sin = np.sin(theta)
tan = np.tan(theta)
plt.subplot(2,2,1)
plt.plot(theta,cos)
plt.subplot(2,2,2)
plt.plot(theta,sin)
plt.subplot(2,2,3)
plt.plot(theta,tan)
plt.subplot(2,2,4)
plt.plot(theta,sin)
plt.plot(theta,cos)
plt.plot(theta,tan)
plt.ylim(-5,5)
```
![image](https://github.com/user-attachments/assets/844fafc2-12c3-467c-8da1-487baab0108d)

## 3D Plots

3D plots are super important for visualization as sometimes 2d plots don't do enough as the real world has 3 spacial dimensions.
By using projection = '3D' you can turn any plot into 3d
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

plt.title('Slinky!!')
# It looks like a slinky
```
![image](https://github.com/user-attachments/assets/022fafc2-6ddd-40fe-9237-dbfc4924ed18)


