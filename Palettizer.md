# Inspiration

This was the first script that I created for this side-project. It went through 5 major changes before I was happy with it's performance as Python is slow in much the same way that C is not (Shout-out to Douglas Adams). It was only a while after I finished that I even decided to maintain all my ideas on GitHub as a project. I will explain each major stage of the script because each version is a cornerstone of me realising that the past Sebastian must have been deprived of sleep (or possibly under the influence of MF DOOM).

Palettizer would be given a range of colours and would recolour an image by updating each pixel to represent the closest colour from the palette provided. This was simple on editor (I don't write code on paper :D), but alas there were issues...

# Versions
## Version 1.0: Conception
The initial iteration of design my procrastinating little brain came up with whilst I should have been studying for Computational Theory in 2nd year was extremely rudimentry. It basically did what the previous paragraph described using OpenCV's Python package to take in an image, numpy to store and manipulate the image and matplotlib to handle colour mapping. This was so slow that when I first ran it I though my computer had frozen when in fact my methodology was just that of a caveman :(

Significant change was in order...

```python
# Version 1.0
import cv2 as cv
import numpy as np
from matplotlib import colors

image = cv.imread('example.jpeg', cv.IMREAD_COLOR)

hex_values = [
    '#998AD3',
    '#E494D3',
    '#CDF1AF',
    '#87DCC0',
    '#88BBE4'
]

colours = [colors.hex2color(hex_value) for hex_value in hex_values]
colours = np.array(colours) * 255
colours = colours.astype(int).tolist()

output_image = np.zeros_like(image)

for i in range(image.shape[0]):
    for j in range(image.shape[1]):

        closest_colour = colours[np.argmin(np.linalg.norm(colours - image[i, j], axis=1))]

        output_image[i, j] = closest_colour

cv.imwrite("output.jpg", output_image)

```

## Version 2.0: Revenge of the List
At this point I realised after Googling for a bit that list comprehension is what all the cool kids use these days. By removing some loops and coming up with more intelligent ways of manipulating the image, performance time was cleft in twain (was actually only about 30% faster but twain sounds funnier).

There was still a long way to go as this version had a minor flaw. It would use approximately **26GB** of RAM with HD images (my machine is blessed with 32GB) which was not ideal and thus required some effort beyond that of a distracted student.

```python
# Version 2.0
import cv2 as cv
import numpy as np
from matplotlib import colors

image = cv.imread('example.jpeg', cv.IMREAD_COLOR)

image = cv.cvtColor(image, cv.COLOR_BGR2RGB)

hex_values = [
    '#00FFFF',
    '#F0FFFF',
    #...
    '#89CFF0',
    '#0000FF',
    '#7393B3'
]

colours = np.array([colors.hex2color(hex_value) for hex_value in hex_values])
colours = (colours * 255).astype(int)

distances = np.linalg.norm(colours[:, np.newaxis, np.newaxis] - image, axis=-1)
sim_colour = colours[np.argmin(distances, axis=0)]
output_image = sim_colour.astype(np.uint8)

output_image = cv.cvtColor(output_image, cv.COLOR_RGB2BGR)
cv.imwrite("output2.jpg", output_image)
```

## Version 3.0: How would Markus Persson optimise memory usage?