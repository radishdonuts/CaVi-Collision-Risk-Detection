# CaVi: Low-Light Collision Risk Detection

A computer vision proof of concept investigating whether
Zero-3DCE low-light image enhancement improves the reliability
of collision-risk detection under challenging lighting conditions.

[Interactive Demonstration](https://huggingface.co/spaces/klowzopen/cavi-zero3dce-prototype)

## Project Overview

The project compares collision-risk predictions generated
from original and enhanced video footage, focusing on reducing
false STOP predictions while preserving correct detections.

## Technologies

- Python
- Computer Vision
- Zero-3DCE
- Depth Anything V2
- Instance Segmentation
- Jupyter Notebook
- Hugging Face Spaces

## Methodology

1. Collect and annotate video datasets.
2. Establish baseline predictions using original footage.
3. Apply Zero-3DCE low-light enhancement.
4. Generate collision-risk predictions on enhanced footage.
5. Compare frame-level predictions against ground truth.
6. Evaluate changes in false and correct STOP detections.

## Evaluation

The evaluation covers four video groups:

- COL_PH
- SUN
- EVE
- MID

STOP predictions are evaluated against annotated ground
truth. CLEAR and WARNING predictions are treated as
non-STOP outputs.

Performance measurements use complete frame-level results
rather than selected demonstration clips.

## Repository Structure

| Directory | Description |
|-----------|-------------|
| [01_Source_Dataset](01_Source_Dataset/) | Source footage and ground truth |
| [02_Processed_Results](02_Processed_Results/) | Evaluation results and annotated videos |
| [03_Model_Checkpoints](03_Model_Checkpoints/) | Model weights and checkpoints |
| [04_Notebooks](04_Notebooks/) | Processing and evaluation notebooks |

## Getting Started

Open the [evaluation notebook](04_Notebooks/CaVi_4bin_pipeline.ipynb)
to examine the complete processing pipeline.

Ensure that the required datasets and model checkpoints
are available before executing the notebooks.

## Limitations

This project is a research proof of concept and has not
been validated for real-world driving decisions.
