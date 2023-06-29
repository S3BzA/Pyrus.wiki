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
## Version 5.0 (latest): import BarryAllen #lol
I was stuck at Version 4.0 for a while. It was good enough. It did 12000x9000 (25MB) images in just over a minute (which being an extreme use-case I accepted). But being bored I realised that I study amongst other nerds in CompSci and outsourced my problems to other bored people in what can be compared to a real-life implementation of multithreading. One particular peer realised that not only was there a better way, but the way was such a drastic improvement that it justified abandoning the chunking + threading combo entirely. The key was OpenCL, more specifically, PyOpenCL which "lets you access GPUs and other massively parallel compute devices from Python." (https://pypi.org/project/pyopencl/)

This made me sad as I was proud of version 4.0 in the same way you are proud of that art project your gran hangs up on her fridge from when you were in grade 3. However, my impatience won me over when I saw that the OpenCL implementation took 3 seconds to run for a 12000x9000 image, boasting an approximate 22x performance boost.

```python
# Version 5.0
import cv2
import numpy as np
import pyopencl as cl
from PIL import Image


def generate_gradient_palette(stops, num_intermediate_colors):
    """
    Generates a gradient palette based on defined stops.

    Args:
        stops: A list of color stops, each represented as an RGB tuple.
        num_intermediate_colors: The number of intermediate colors to generate between each stop.

    Returns:
        A numpy array representing the gradient palette.
    """
    palette = []
    for i in range(len(stops) - 1):
        color1 = np.array(stops[i], dtype=np.uint8)
        color2 = np.array(stops[i + 1], dtype=np.uint8)
        for j in range(num_intermediate_colors + 1):
            t = j / float(num_intermediate_colors)
            interpolated_color = (1 - t) * color1 + t * color2
            palette.append(interpolated_color)
    return np.array(palette, dtype=np.uint8)


def map_color_palette(image, palette):
    """
    Maps a user-defined color palette based on the nearest color in the input image.

    Args:
        image: A numpy array representing the input image (gray-scale, or red-channel only).
        palette: A numpy array representing the colors in the palette.

    Returns:
        A numpy array representing the output image (RGB).
    """

    # Create a context and a command queue.
    # platform = cl.get_platforms()[0]
    # device = platform.get_devices(device_type=cl.device_type.GPU)[0]
    context = cl.create_some_context()
    queue = cl.CommandQueue(
        context, properties=cl.command_queue_properties.PROFILING_ENABLE)

    # Define the kernel code as a string
    kernel_code = """
__kernel void map_color_palette(
    __global const uchar *input,
    __global uchar *output,
    __global const uchar *palette,
    int palette_size,
    int width,
    int height) {

    int x = get_global_id(0);
    int y = get_global_id(1);

    int index = (y * width + x)*3;
    int input_value = input[index+1];

    int palette_index = (int) (((float)input_value/255.0)*palette_size);
    
    uchar red = palette[palette_index*3];
    uchar green = palette[palette_index*3+1];
    uchar blue = palette[palette_index*3+2];

    output[index] = blue;
    output[index + 1] = green;
    output[index+2] = red;
}
"""

    # Compile the kernel code
    program = cl.Program(context, kernel_code).build()

    # Create buffers for the input image, output image, and palette.
    image_buffer = cl.Buffer(
        context, cl.mem_flags.READ_ONLY | cl.mem_flags.COPY_HOST_PTR, hostbuf=image)
    output_buffer = cl.Buffer(
        context, cl.mem_flags.WRITE_ONLY, size=image.nbytes)
    palette_buffer = cl.Buffer(
        context, cl.mem_flags.READ_ONLY | cl.mem_flags.COPY_HOST_PTR, hostbuf=palette)

    # Set the arguments for the kernel
    kernel = program.map_color_palette
    kernel.set_args(image_buffer, output_buffer, palette_buffer, np.int32(len(palette)), np.int32(image.shape[1]),
                    np.int32(image.shape[0]))

    # Define the work size and execute the kernel
    work_size = (image.shape[1], image.shape[0])
    cl.enqueue_nd_range_kernel(queue, kernel, work_size, None)

    # Read the output image from the buffer.
    output = np.empty_like(image)
    cl._enqueue_read_buffer(queue, output_buffer, output).wait()
    output_reshaped = output.reshape(image.shape)

    return output_reshaped


if __name__ == "__main__":
    # Load and Convert image from BGR to GRAY color space.
    img_arr = np.asarray(Image.open('example.jpg')).astype(np.uint8)

    # Define the color stops
    stops = [
        [131, 58, 180],  # Stop 1
        [253, 29, 29],   # Stop 2
        [252, 176, 69]   # Stop 3
    ]

    # Define the number of intermediate colors
    num_intermediate_colors = 127

    palette = generate_gradient_palette(stops, num_intermediate_colors)

    # Map the color palette to the image.
    output_rgb = map_color_palette(img_arr, palette)

    # Convert the output image to PIL Image in BGR format.
    cv2.imwrite("output5.jpg", output_rgb, [
                cv2.IMWRITE_JPEG_QUALITY, 94, cv2.IMWRITE_JPEG_CHROMA_QUALITY, 92])

```

## The End(?)
So ends my development journey for this particular script. Admittedly I still don't quite understand version 5.0 myself, but maybe one day I will once again be bored enough to read OpenCL's documentation. Until that day, I hope that you enjoyed my story.