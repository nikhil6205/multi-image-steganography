# Improved File Security System Using Multiple Image Steganography

A desktop application that hides a secret text file inside multiple images using **PVD (Pixel Value Differencing)** steganography. The text is split into slices, and each slice is embedded in a different image, so no single image contains the whole message.

## Features

- Hide a text file across several images at once
- Splits the message evenly, one slice per image
- Extracts and reassembles the hidden text from the encoded images
- Simple Tkinter GUI

## How It Works

1. Select a folder of cover images.
2. Select the text file to hide.
3. The text is divided into one slice per image.
4. Each slice is embedded into its image using PVD, and the encoded image is saved as a PNG in `Encoded_Images/<folder name>/`.
5. To recover the message, select the encoded folder. The slices are extracted from each image and joined in order.

## Project Structure

```
Main.py            # GUI application (entry point)
pvd_lib.py         # PVD embedding and extraction library
test_main.py       # Standalone decoding demo
requirements.txt   # Python dependencies
run.bat            # Windows shortcut to launch the app
images1/, images2/ # Sample cover images
Encoded_Images/    # Sample encoded output images
sample_input.txt   # Sample text to hide
SCREENS.docx       # Screenshots of the application
```

## Requirements

- Python 3.x (Tkinter is included with the standard Windows installer)
- numpy
- Pillow
- opencv-python

## Installation

```bash
git clone https://github.com/nikhil6205/multi-image-steganography.git
cd multi-image-steganography
pip install -r requirements.txt
```

## Usage

Run the application:

```bash
python Main.py
```

On Windows you can also double-click `run.bat`.

**To hide text:**
1. Click **Upload Encoding Images** and choose a folder of images (e.g. `images1`).
2. Click **Upload Text File to Hide & PVD Encode** and choose a text file.
3. Encoded images are written to `Encoded_Images/<folder name>/`.

**To extract text:**
1. Click **PVD Decoding**.
2. Choose the folder inside `Encoded_Images` (e.g. `Encoded_Images/images1`).
3. The recovered text appears in the output box.

## Important Notes

- Encoding **resizes the original images to 600x600 and overwrites them**. Work on copies of your images.
- Decoding needs both the original image folder (e.g. `images1`) and its matching folder in `Encoded_Images`.
- Use only text files that are small enough to fit in the images.

## Author

Nikhil Kumar
