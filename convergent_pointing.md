# Example of images produced with _pschitt!_ with different pointing directions

The corresponding notebook  may be found in the notebook directory

```python
import pschitt.geometry as geo
import numpy as np
import matplotlib.pyplot as plt
import pschitt.sky_objects as sky
import pschitt.camera_image as ci
import pschitt.hillas as hillas
import pschitt.vizualisation as viz
from importlib import reload
import math
```


```python
import pschitt.dataset as ds
```


```python
import pschitt
```


```python
%matplotlib inline
```

### Produce a simple shower


```python
shower = sky.shower()

shower.impact_point = np.array([100,100,0])

#shower direction
shower.alt = math.radians(70)
shower.az = math.radians(90)

#shower parameters
shower_top = 12000
shower_length = 8000
shower_width = 100

shower.number_of_particles = int(1e4)
```


```python
shower.gaussian_ellipsoide(shower_top, shower_length, shower_width)
```


```python
# Simplified case with no noise and a minimal trigger set at 0
trigger_intensity = 0.
noise = 0
```

### Set a telescope array pointing in the shower direction (on-axis)


```python
alltel = geo.load_telescopes(ds.get('CTA_paranal.txt'))
```

    100 telescopes loaded



```python
plt.figure(figsize=(9,6))
viz.plot_shower3d(shower, alltel, density_color=True)
```


    <matplotlib.figure.Figure at 0x1a1089cac8>



![png](convergent_pointing_files/convergent_pointing_10_1.png)


## Site Map


```python
_,ax = plt.subplots(figsize=(12,12))
ax = viz.plot_array(alltel)
ax.scatter(shower.impact_point[0], shower.impact_point[1], color='black', label='Impact point', marker="+")
ax.legend()
```




    <matplotlib.legend.Legend at 0x1a1bd64080>




![png](convergent_pointing_files/convergent_pointing_12_1.png)


# On-axis pointing


```python
for tel in alltel:
    tel.normal = geo.altaz_to_normal(shower.alt, shower.az)
```


```python
ci.array_shower_imaging(shower, alltel, noise)
```


```python
triggered_telescopes = [tel for tel in alltel if tel.signal_hist.sum()>trigger_intensity]
print("{} telescopes triggered".format(len(triggered_telescopes)))
```

    39 telescopes triggered



```python
fig, axes = plt.subplots(len(triggered_telescopes)//4, 4, figsize=(30,40))
plt.tight_layout()
for ax,tel in zip(axes.flatten(),triggered_telescopes):
    ax = viz.display_camera_image(tel, ax=ax, s=81, marker='s')

```


![png](convergent_pointing_files/convergent_pointing_17_0.png)


# Off-axis pointing


```python
# pointing direction off-axis
talt = math.radians(72)
taz = math.radians(89)

```


```python
for tel in alltel:
    tel.normal = geo.altaz_to_normal(talt, taz)
```


```python
ci.array_shower_imaging(shower, alltel, noise)
```


```python
triggered_telescopes = [tel for tel in alltel if tel.signal_hist.sum()>trigger_intensity]
print("{} telescopes triggered".format(len(triggered_telescopes)))
```

    40 telescopes triggered



```python
fig, axes = plt.subplots(len(triggered_telescopes)//4, 4, figsize=(30,40))
plt.tight_layout()
for ax,tel in zip(axes.flatten(),triggered_telescopes):
    ax = viz.display_camera_image(tel, ax=ax, s=81, marker='s')

```


![png](convergent_pointing_files/convergent_pointing_23_0.png)


# Convergent pointing


```python
for tel in alltel:
    tel.pointing_object([ 385.07505115, 3191.2284824 , 8208.49342986]) # shower center
```


```python
ci.array_shower_imaging(shower, alltel, noise)
```


```python
triggered_telescopes = [tel for tel in alltel if tel.signal_hist.sum()>trigger_intensity]
print("{} telescopes triggered".format(len(triggered_telescopes)))
```

    100 telescopes triggered



```python
fig, axes = plt.subplots(len(triggered_telescopes)//4, 4, figsize=(30,100))
plt.tight_layout()
for ax,tel in zip(axes.flatten(),triggered_telescopes):
    ax = viz.display_camera_image(tel, ax=ax, s=81, marker='s')

```


![png](convergent_pointing_files/convergent_pointing_28_0.png)
