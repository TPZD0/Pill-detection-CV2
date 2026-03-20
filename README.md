# Pill-detection-CV2

A simple OpenCV-based pill detection and counting project built in Python.

This project uses basic computer vision steps such as grayscale conversion, thresholding, morphology, contour detection, and edge detection to identify pills in an image and count them. The current implementation is written as a Jupyter notebook and was originally made in Google Colab.

## What this project does

- Loads a pill image
- Resizes the image to a fixed size
- Converts the image to grayscale
- Applies binary thresholding
- Cleans the mask using morphological opening and closing
- Runs Canny edge detection for visualization
- Finds external contours from the processed mask
- Filters contours by minimum area
- Draws the detected pill contours
- Displays a 2x2 visualization of each processing stage
- Prints the final pill count

## Tech stack

- Python
- OpenCV (`cv2`)
- matplotlib
- Jupyter Notebook

## Project structure

```text
Pill-detection-CV2/
`-- pill_detection.ipynb
```

## How it works

1. The notebook loads an image from a file path.
2. The image is resized to `600 x 600`.
3. The image is converted to grayscale.
4. A binary threshold is applied using a fixed threshold value.
5. Morphological opening removes small noise.
6. Morphological closing fills small gaps in pill regions.
7. Canny edge detection is generated for inspection.
8. Contours are found from the cleaned binary mask.
9. Small contours are removed using a minimum area filter.
10. The remaining contours are treated as pills and counted.

## Current parameters

- `threshold_value = 200`
- `min_area = 500`
- `canny_low = 50`
- `canny_high = 150`

These values can be adjusted depending on the image background, lighting, and pill size.

## Requirements

- Python 3.9 or newer
- Jupyter Notebook or Google Colab
- Required libraries:
  - `opencv-python`
  - `matplotlib`

## Installation

Install the required packages with:

```bash
pip install opencv-python matplotlib notebook
```

## How to use

1. Open `pill_detection.ipynb` in Jupyter Notebook or Google Colab.
2. Update the image path in the notebook.
3. Run all cells.
4. Review the 2x2 output:
   - grayscale image
   - cleaned mask
   - Canny edges
   - final result with detected contours
5. Read the printed pill count at the end.

## Input image path

The notebook currently uses:

```python
url = "/content/20.png"
```

If you run the notebook locally, replace that with the correct path to your image file.

## Output

The notebook displays four views:

- Grayscale
- Cleaned Mask
- Canny
- Final contour result with total pill count

It also prints:

```text
Final Pill count = <number>
```

## Notes

- This is a rule-based computer vision approach, not a deep learning model.
- Detection depends heavily on image contrast and threshold quality.
- Contours are detected from the binary mask, not from the Canny image.
- The Canny result is mainly used for visualization.

## Limitations

- The method works best when pills are clearly separated from the background.
- Overlapping pills may be counted incorrectly.
- Fixed thresholding may fail under uneven lighting.
- The notebook currently processes one image at a time.
- The image path is hardcoded for Colab-style usage.

## Future improvements

- Add support for multiple input images
- Replace fixed thresholding with adaptive thresholding
- Add automatic parameter tuning
- Save output images automatically
- Export pill counts to CSV or JSON
- Build a standalone Python script version
- Add object classification for different pill types

## Author

Built as a basic OpenCV pill detection and counting project using image processing techniques.
