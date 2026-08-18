## EXP-01 Image-Handling-and-Pixel-Transformations-Using-OpenCV
## AIM:
Write a Python program using OpenCV that performs the following tasks:

1.Read and Display an Image.

2.Adjust the brightness of an image.

3.Modify the image contrast.

4.Generate a third image using bitwise operations.

## Software Required:
Anaconda - Python 3.7
Jupyter Notebook (for interactive development and execution)

## Algorithm:
## Step 1:
Load an image from your local directory and display it.

## Step 2:
Create a matrix of ones (with data type float64) to adjust brightness.

## Step 3:
Create brighter and darker images by adding and subtracting the matrix from the original image.
Display the original, brighter, and darker images.

## Step 4:
Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).
Display the original, lower contrast, and higher contrast images.

## Step 5:
Split the image (boy.jpg) into B, G, R components and display the channels

## Program Developed By:
Name:  [Nandhini S]

Register Number: [212224230174]

## Program:
```
Step1: Load an image from your local directory and display it.

import cv2
import matplotlib.pyplot as plt

# Read the image using OpenCV
img = cv2.imread('mee.jpeg', cv2.IMREAD_COLOR)
# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Display the image using Matplotlib
plt.imshow(img_rgb, cmap='viridis')  # You can change 'viridis' to another cmap or use None for RGB images
plt.title("Original Image")
plt.axis('off')  # Removes axis ticks and labels
plt.show()

Step2: Draw a line from the top-left to the bottom-right of the image

# Load the image
image = cv2.imread('mee.jpeg')
# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
# Draw a line from top-left to bottom-right
line_img = cv2.line(img_rgb, (0, 0), (768, 600), (255, 0, 0), 2) # cv2.line(image, start_point, end_point, color, thickness)

plt.imshow(line_img, cmap='viridis')  
plt.title("Image with Line")
plt.axis('off')  
plt.show()

# Load the image
image = cv2.imread('mee.jpeg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
circle_img = cv2.circle(img_rgb,(400,300),150,(255,0,0),10) # cv2.circle(image, center, radius, color, thickness)
plt.imshow(circle_img, cmap='viridis')  
plt.title("Image with Circle")
plt.axis('off')  
plt.show()
# Load the image
image = cv2.imread('mee.jpeg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img.shape
# Draw a rectangle around the Whole image
rectangle_img = cv2.rectangle(img_rgb, (0, 0), (768, 600), (0, 0, 255), 10)  # cv2.rectangle(image, start_point, end_point, color, thickness)
plt.imshow(rectangle_img, cmap='viridis')  
plt.title("Image with Rectangle")
plt.axis('off')  
plt.show()
# Load the image
image = cv2.imread('mee.jpeg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
# Add text to the image
text_img = cv2.putText(img_rgb, "OpenCV Drawing", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 255), 10)  ## cv2.putText(image, text, position, font, font_scale, color, thickness)
plt.imshow(text_img, cmap='viridis')  
plt.title("Image with Text")
plt.axis('off')  
plt.show()

Step3:

# Load the image
image = cv2.imread('mee.jpeg')
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

plt.imshow(image_rgb)
plt.title("Original RGB Image")
plt.axis("off")

# Convert RGB to HSV
image_hsv = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2HSV)
# HSV Image
plt.imshow(image_hsv)
plt.title("HSV Image")
plt.axis("off")
# Convert RGB to GRAY
image_gray = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2GRAY)
# Grayscale Image
plt.imshow(image_gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis("off")
# Convert RGB to YCrCb
image_ycrcb = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2YCrCb)
# YCrCb Image
plt.imshow(image_ycrcb)
plt.title("YCrCb Image")
plt.axis("off")
# Convert HSV back to RGB
image_hsv_to_rgb = cv2.cvtColor(image_hsv, cv2.COLOR_HSV2RGB)
plt.imshow(image_hsv_to_rgb)
plt.title("HSV to RGB Image")
plt.axis("off")

Step4:
o Access and print the value of the pixel at coordinates (100, 100). 

o Modify the color of the pixel at (200, 200) to white.

# Modify a block of pixels (300x300) to white, starting from (200, 200)
image[200:500, 200:500] = [255, 255, 255]  # Rows: 200-499, Columns: 200-499
# Convert BGR to RGB for displaying with Matplotlib
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Display the modified image
plt.imshow(image_rgb)
plt.title("Image with 300x300 White Block")
plt.axis("off")
plt.show()

Step5:
o Resize the original image to half its size and display it.

# Load the image
image = cv2.imread('mee.jpeg') 
image.shape
# Resize the image to half its size
resized_image = cv2.resize(image, (768 // 2, 600 // 2))  # (new_width, new_height)
# Convert BGR to RGB for displaying with Matplotlib
resized_image_rgb = cv2.cvtColor(resized_image, cv2.COLOR_BGR2RGB)
resized_image_rgb.shape

# Display the resized image
plt.imshow(resized_image_rgb)
plt.title("Resized Image (Half Size)")
plt.axis("off")
plt.show()

Step6:
o Crop a region of interest (ROI) from the image (e.g., a 100x100 pixel area starting at (50, 50)) and display it.

# Load the image
image = cv2.imread('mee.jpeg')
image.shape
# Crop a 300x300 region starting from (50, 50)
roi = image[50:350, 50:350]  # Rows: 50-349, Columns: 50-349
# Convert BGR to RGB for displaying with Matplotlib
roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)
# Display the cropped region (ROI)
plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest (ROI)")
plt.axis("off")
plt.show()

Step7:
o Flip the original image horizontally and display it. 

o Flip the original image vertically and display it.

# Load the image
image = cv2.imread('mee.jpeg')
# Flip the image horizontally (left-right)
flipped_horizontally = cv2.flip(image, 1)
# Convert BGR to RGB for displaying with Matplotlib
flipped_horizontally_rgb = cv2.cvtColor(flipped_horizontally, cv2.COLOR_BGR2RGB)
# Horizontal flip
plt.imshow(flipped_horizontally_rgb)
plt.title("Flipped Horizontally")
plt.axis("off")
# Flip the image vertically (up-down)
flipped_vertically = cv2.flip(image, 0)
# Convert BGR to RGB for displaying with Matplotlib
flipped_vertically_rgb = cv2.cvtColor(flipped_vertically, cv2.COLOR_BGR2RGB)
# Vertical flip
plt.imshow(flipped_vertically_rgb)
plt.title("Flipped Vertically")
plt.axis("off")
```
## Output:
<img width="421" height="525" alt="Screenshot 2026-08-18 211852" src="https://github.com/user-attachments/assets/a57e85df-da13-4280-8e8b-27350709452c" />
<img width="446" height="516" alt="Screenshot 2026-08-18 211910" src="https://github.com/user-attachments/assets/6a8a14e2-2d7c-401c-b2ca-80dd0868d11c" />
<img width="465" height="530" alt="Screenshot 2026-08-18 211925" src="https://github.com/user-attachments/assets/bd4dc60a-bceb-4ed7-8916-fa86211a52d9" />
<img width="435" height="526" alt="Screenshot 2026-08-18 211942" src="https://github.com/user-attachments/assets/a5c8afa7-97c3-4560-8bd8-ed6d155d23ae" />
<img width="456" height="531" alt="Screenshot 2026-08-18 212001" src="https://github.com/user-attachments/assets/3d673adf-cb66-4d44-bfeb-d788a1a1c4b1" />
<img width="471" height="527" alt="Screenshot 2026-08-18 212017" src="https://github.com/user-attachments/assets/09266cae-1b52-4a4e-8142-64401b0dd7f9" />
<img width="467" height="521" alt="Screenshot 2026-08-18 212033" src="https://github.com/user-attachments/assets/79e81de9-8cdb-4145-b722-a054df561d3b" />
<img width="411" height="511" alt="Screenshot 2026-08-18 212051" src="https://github.com/user-attachments/assets/710c9d9c-9474-43a1-a730-3e7fbc8a7fca" />
<img width="451" height="524" alt="Screenshot 2026-08-18 212110" src="https://github.com/user-attachments/assets/25e3fdbd-c5c5-4de1-b15e-56b052ab5cf8" />
<img width="424" height="529" alt="Screenshot 2026-08-18 212127" src="https://github.com/user-attachments/assets/861fe87d-f3c3-461e-a908-0bb18d6d134b" />
<img width="445" height="526" alt="Screenshot 2026-08-18 212147" src="https://github.com/user-attachments/assets/4f991f09-b25f-42e0-97b1-fc2ba0fda5f1" />
<img width="655" height="526" alt="Screenshot 2026-08-18 212206" src="https://github.com/user-attachments/assets/8325d939-06a9-46e3-9e05-1a9f90676efe" />
<img width="511" height="510" alt="Screenshot 2026-08-18 212228" src="https://github.com/user-attachments/assets/1fcd6ab6-44d0-4743-bed4-c26402ceed3b" />
<img width="544" height="497" alt="Screenshot 2026-08-18 212250" src="https://github.com/user-attachments/assets/fb26f979-3e9b-4511-beb0-f0a4b1fd042f" />
<img width="464" height="532" alt="Screenshot 2026-08-18 212313" src="https://github.com/user-attachments/assets/bf591dce-fec1-4bad-9669-376b84b14bbd" />


## Result:

Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.




