# Iris Detection and Authentication (research)

Research into biometric authentication from ordinary webcam input, using classical computer vision and a lightweight CNN.

## Design

1. Eye detection with OpenCV Haar cascades
2. Iris and pupil localization with Daugman's integro-differential operator
3. Rubber-sheet normalization, so matching tolerates pupil dilation
4. Feature extraction with a lightweight custom CNN
5. Multi-frame enrollment fusion
6. Rotation-invariant matching

## Why this design

I started with a fuzzy-vault approach and moved on after finding it could not cope with webcam-level iris noise (roughly a 20% bit error rate). The current design uses generous authentication thresholds for the same reason.

## What is in this repo

The two notebooks, `ongoing_model.ipynb` and `perfectmodel.ipynb`, are earlier prototypes (MediaPipe eye crop, CLAHE and Hough circles). The pipeline described above is being moved into this repo.

## Status

Research in progress. Testing on real webcam captures is the next step.

## Stack

Python, OpenCV, PyTorch

## Author

Soumyadeep Purkayastha. [Portfolio](https://psoumyadeep.github.io/PORTFOLIO/)
