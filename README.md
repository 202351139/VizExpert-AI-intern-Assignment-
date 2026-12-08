# VizExpert AI Assignment — Problem Statement 1

## Overview
A computer-vision baseline for comparing a physical mechanical assembly photograph with a CAD reference and its component label mask.

## Dataset files
The supplied ZIP contains:
- `BG_00.png` — physical assembly photograph
- `FG_00.png` — CAD reference rendering
- `Mask_00_00.bmp` — component label mask
- `0000.json` — component names and stencil pixel values
- `BG_00_TestImage.png`, `BG_00_TestImage2.png`, `BG_00_TestImage3.png` — additional test photographs

The notebook also supports the `testcase 2` folder only after adapting its filenames and mask JSON key.

## Method
1. Load the physical image, CAD image, mask, and JSON.
2. Read component labels from the mask's red channel.
3. Extract each labeled CAD component.
4. Use SIFT feature descriptors, Lowe's ratio test, and RANSAC to search for geometrically consistent matches in the physical image.
5. Export a CSV report and annotated image.

## Run
1. Open `VizExpert_AI_Assignment.ipynb` in Google Colab.
2. Upload the assignment ZIP when prompted.
3. Run the notebook cells from top to bottom.
4. Download the files from `/content/results/`.

## Outputs
- `component_detection_report.csv`
- `comparison_output.png`
- `component_mask_visualization.png`
- Additional test-image CSV reports

## Important limitations
This is a baseline and not a production-grade inspection system. A failed feature match does not prove that a component is absent. Small, smooth, repeated, occluded, or differently viewed parts may not provide enough SIFT features. Review uncertain results visually. Exact position and dimension verification needs reliable image registration and physical calibration.

## Requirements
See `requirements.txt`.
