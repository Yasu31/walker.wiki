# Plotting

## plot all the data
![](img/plot.png)

I got to do it, but slows down performance a LOT. Must implement more clever animation code, and perhaps run it on a different thread.

## links
* https://matplotlib.org/users/pyplot_tutorial.html
* https://stackoverflow.com/questions/38461113/update-figure-inside-loop
* https://stackoverflow.com/questions/11874767/real-time-plotting-in-while-loop-with-matplotlib
* http://matplotlib.sourceforge.net/api/animation_api.html
* https://matplotlib.org/users/pyplot_tutorial.html
* https://pythonspot.com/matplotlib-update-plot/
* https://matplotlib.org/api/_as_gen/matplotlib.pyplot.subplots.html
* https://qiita.com/yubais/items/c95ba9ff1b23dd33fde2
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10*np.pi, 100)
y = np.sin(x)

plt.ion()
fig = plt.figure()
ax = fig.add_subplot(111)
line1, = ax.plot(x, y, 'b-')

for phase in np.linspace(0, 10*np.pi, 100):
    line1.set_ydata(np.sin(0.5 * x + phase))
    fig.canvas.draw()
```
okay this was a lot more convoluted than I thought.... But this *would* be a nice tool to have, real-time plotting.
