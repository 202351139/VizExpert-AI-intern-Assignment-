# AI-Based Physical Part and CAD Image Comparison

## Project Overview

This project focuses on comparing images of physical mechanical assemblies with their corresponding CAD reference images using computer vision and image processing techniques.

The objective is to identify which components specified in the CAD model are present or absent in the real-world assembly and to propose an architecture for checking component positions and dimensions.

## Problem Statements

### Problem Statement 1: Component Presence and Absence Detection
- Load the physical assembly image and CAD reference image.
- Process the CAD component mask.
- Use the JSON mapping to identify individual components and their corresponding pixel values.
- Compare CAD components with the real assembly image.
- Identify and highlight components detected as present or absent.
- Generate visual comparison results and a component detection report.

### Problem Statement 2: Component Position and Dimension Verification
- Design a high-level architecture to compare physical component positions with CAD reference positions.
- Evaluate dimensional differences between the physical assembly and CAD model.
- Define a method for checking deviations against specified tolerances.

## Dataset

The provided dataset contains:

- Physical assembly images.
- CAD reference images.
- Component segmentation masks.
- JSON files mapping component names to pixel values.
- Additional test images for evaluation.

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Scikit-image
- Google Colab
- GitHub

## Project Workflow

1. Dataset loading and preprocessing.
2. CAD mask analysis.
3. Individual component extraction.
4. Component matching and detection.
5. Present/absent classification.
6. Result visualization and report generation.
7. Architecture design for position and dimension verification.

## Expected Deliverables

- Python source code and Google Colab notebook.
- Component detection results.
- Highlighted comparison images.
- Component detection CSV report.
- System architecture diagram.

## Note

Detection results depend on image quality, camera viewpoint, lighting, and component visibility. Position and dimensional verification may require camera calibration and a known physical scale.
