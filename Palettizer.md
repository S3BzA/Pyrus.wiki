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

image = cv.imread('cos122.jpeg', cv.IMREAD_COLOR)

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

