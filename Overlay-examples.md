## Overview

To unclutter the [main documentation page](Declarative configuration), all examples have been extracted here.

### Typography grid
```
grid-lines step=4dp from=top
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-01.png)

### Standard grid
```
grid-lines step=8dp from=top
grid-lines step=8dp from=left
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-02.png)

### 16dp-wide «zebra» stripes
```
grid-lines step=32dp from=left thickness=16dp color=#212121
grid-lines step=32dp from=left thickness=16dp color=#F5F5F5 offset=16dp 
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-03.png)

### 4 lines on each side
```
grid-lines step=8dp from=left limit=4
grid-lines step=8dp from=right limit=4
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-04.png)

### Standard keylines (mobile)
```
keyline distance=16dp from=left
keyline distance=72dp from=left
keyline distance=16dp from=right
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-05.png)

### Thick keyline a-la avatar margin
```
keyline distance=56dp from=left color=#4000FFFF thickness=16dp outside
```
(identical to `keyline distance=72dp from=left color=#4000FFFF thickness=16dp` without `outside` flag)
![Example](http://actinarium.github.io/Rhythm/assets/thumb-06.png)

### Assorted ratio keylines:
```
ratio-keyline ratio=16:9
ratio-keyline ratio=1618:1000 label=1.618:1 color=#3F51B5 text-color=white
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-07.png)

### 56-to-72 dip region (Avatar margin)
```
inset left=56dp width=16dp
 fill
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-08.png)

### 8 dip card margins (left and right)
```
inset width=8dp
 fill
inset right=0 width=8dp
 fill
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-09.png)

### 16 dip wide gutter in the center
```
inset left=50% no-clip
 inset left=-8dp width=16dp
  fill
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-10.png)

### Simple example illustrating columns
```
columns count=3
 inset left=0 width=8dp
  fill color=magenta
 inset right=0 width=8dp
  fill color=cyan
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-11.png)

### Responsive grid (8dp margins and gutters)
```
inset left=4dp right=4dp
 columns count=4
  inset left=0 width=4dp
   fill
  inset right=0 width=4dp
   fill
inset left=0 width=4dp
 fill
inset right=0 width=4dp
 fill
```
![Example](http://actinarium.github.io/Rhythm/assets/thumb-12.png)