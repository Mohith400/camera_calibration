# Camera Calibration using OpenCV

## Overview

This project implements a camera calibration module using Python and OpenCV.
The program detects chessboard corners from multiple calibration images and computes the **camera calibration matrix**.

From this matrix the following parameters are obtained:

**Intrinsic parameters (5):**

* fx (focal length in x direction)
* fy (focal length in y direction)
* cx, cy (principal point)
* skew

**Extrinsic parameters (6 for each image):**

* Rotation matrix (R)
* Translation vector (t)

The program also visualizes detected chessboard corners and calculates the **reprojection error** to check calibration accuracy.

---

## Project Structure

```
camera_calibration/

calibration.ipynb
README.md
report.pdf

images/
   img1.jpg
   img2.jpg
   img3.jpg
```

Detected corner images are automatically saved in:

```
detected_corners/
```

---

## Requirements

Install the required libraries:

```
pip install opencv-python numpy notebook
```

Tested with:

* Python 3.x
* OpenCV 4.x

---

## Running the Code (Jupyter Notebook)

1. Open terminal and navigate to the project folder.

2. Start Jupyter Notebook:

```
jupyter notebook
```

3. Open the notebook:

```
calibration.ipynb
```

4. Run the cells using:

```
Shift + Enter
```

---

## Notes

* The chessboard used has **9 × 6 internal corners**.
* Use at least **8–10 calibration images** from different angles.
* Make sure the whole chessboard is visible in the images.

---

## Output

The program will display:

* detected chessboard corners
* camera calibration matrix
* intrinsic parameters
* extrinsic parameters for each image
* mean reprojection error
