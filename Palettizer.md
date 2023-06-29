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
I previously mentioned I am an avid enjoyer of Minecraft, of which Mr. Persson is the creator. I realise that when playing, Minecraft does not render the entirety of it's virtual landscape at once (as your computer would most likely combust spontaneously in spectacular fashion) and instead would load 16x16x16 blocks at a time, referred to as chunks. For lack of a better term, I used this 'chunking' methodology for Palettizer which greatly reduced its memory usage but at the cost of some speed.

I set the chunk size to a static value of 100px x 100px to start off with. If it were not for future optimisations that made chunking obsolete, I would most likely have made it so that a chunk was a percentage of the image's width and height as using a size of 100 on a 150px x 150px image will have been suboptimal.

```python
# Version 3.0
import cv2 as cv
import numpy as np
from matplotlib import colors

chunk_size = 100  # Adjust this value as per your requirements

image = cv.imread('example.jpg', cv.IMREAD_COLOR)
image = cv.cvtColor(image, cv.COLOR_BGR2RGB)

hex_values = [
    '#00FFFF',
    '#F0FFFF',
    '#89CFF0',
    #...
    '#4682B4',
    '#008080',
    '#40E0D0',
    '#0437F2',
    '#40B5AD',
    '#0818A8'
]
colours = np.array([colors.hex2color(hex_value) for hex_value in hex_values])
colours = (colours * 255).astype(int)

output_image = np.zeros_like(image)

for i in range(0, image.shape[0], chunk_size):
    for j in range(0, image.shape[1], chunk_size):
        chunk = image[i:i+chunk_size, j:j+chunk_size]
        distances = np.linalg.norm(colours[:, np.newaxis, np.newaxis] - chunk, axis=-1)
        sim_colour = colours[np.argmin(distances, axis=0)]
        output_image[i:i+chunk_size, j:j+chunk_size] = sim_colour.astype(np.uint8)

output_image = cv.cvtColor(output_image, cv.COLOR_RGB2BGR)
cv.imwrite("output3.jpg", output_image)
``` 

## Version 4.0: Of Thimbles and Threads
Okay now I know, I know... It's not _real_ multithreading, but luckily I don't care. At the end of the day it made it very fast, so in the great words of Martin Lawrence, "What the problem is?"

As described, I made use of the threading python package. I was only working on a chunk at a time, but each chunk could be worked on in isolation of the other parts of the image, and so multithreading made sense as I could maintain the memory optimisation from version 3.0 and also benefit from the parallelable nature of its implementation.

Each chunk and its manipulation was allocated to a thread which was later consolidated back into the final product.

```python
# Version 4.0
import cv2 as cv
import numpy as np
from matplotlib import colors
import threading

chunk_size = 100

image = cv.imread('example.jpg', cv.IMREAD_COLOR)
image = cv.cvtColor(image, cv.COLOR_BGR2RGB)

hex_values = [
    '#00FFFF',
    '#F0FFFF',
    '#89CFF0',
    '#0000FF',
    #...
    '#008080',
    '#40E0D0',
    '#0437F2',
    '#40B5AD',
    '#0818A8'
]
colours = np.array([colors.hex2color(hex_value) for hex_value in hex_values])
colours = (colours * 255).astype(int)

output_image = np.zeros_like(image)
lock = threading.Lock()

def process_chunk(i, j):
    chunk = image[i:i+chunk_size, j:j+chunk_size]
    distances = np.linalg.norm(colours[:, np.newaxis, np.newaxis] - chunk, axis=-1)
    sim_colour = colours[np.argmin(distances, axis=0)]
    with lock:
        output_image[i:i+chunk_size, j:j+chunk_size] = sim_colour.astype(np.uint8)

threads = []
for i in range(0, image.shape[0], chunk_size):
    for j in range(0, image.shape[1], chunk_size):
        thread = threading.Thread(target=process_chunk, args=(i, j))
        thread.start()
        threads.append(thread)

# Wait for all threads to finish
for thread in threads:
    thread.join()

output_image = cv.cvtColor(output_image, cv.COLOR_RGB2BGR)
cv.imwrite("output4.jpg", output_image)

```