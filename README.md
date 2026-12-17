# Real-Time Iris Detection

Google Colab notebooks that capture eye images from a webcam and segment the iris and pupil with classical computer vision.

## What it does

1. **Capture:** takes a webcam photo (or an uploaded image) in Colab. MediaPipe FaceMesh landmarks locate both eyes, and each eye is cropped and saved as a template (`eye_left_1.png`, `eye_right_2.png`).
2. **Segmentation:** CLAHE contrast enhancement, Gaussian and median filtering, Canny edge detection and Hough circle detection find the iris and the pupil. Morphological operations remove eyelashes, and the pupil is cut out to leave the iris ring.
3. **Reporting:** prints per-eye statistics (centre, radius and area of the iris and pupil) and plots each step.

## Notebooks

| Notebook | Contents |
|---|---|
| `perfectmodel.ipynb` | Capture and step-by-step segmentation with detailed statistics |
| `ongoing_model.ipynb` | Adds saving of the segmented iris and an iris-enhancement stage (still being debugged) |

## How to run

1. Open a notebook in Google Colab.
2. Run the cells from top to bottom and allow camera access when asked.

## Stack

Python, OpenCV, MediaPipe, scikit-image, NumPy, Matplotlib

## Limitations

Webcam crops are small (the iris is only about 15 pixels in radius), so segmentation is approximate. Close-up images give better results.

## Next steps

Normalize the segmented iris, extract features and match them between captures.

## Author

Soumyadeep Purkayastha. [Portfolio](https://psoumyadeep.github.io/PORTFOLIO/)
