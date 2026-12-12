# Visual Hallucination Generation and Analysis

## Project Overview

This project investigates controlled visual hallucinations
using generative AI and text-guided image segmentation.

## Dataset

MS-COCO 2017 Validation Dataset

- Total dataset images: 5,000
- Object categories: 80
- Eligible images: 3,927
- Selected source images: 10
- Additional original reference images: 10
- Final generated images: 10

Dataset website: https://cocodataset.org/

## AI Models

### Image Generation

Stable Diffusion Inpainting
Model ID: stable-diffusion-v1-5/stable-diffusion-inpainting

### Object Segmentation

CLIPSeg
Model ID: CIDAS/clipseg-rd64-refined

## Methodology

1. Dataset loading and validation.
2. Image filtering and selection.
3. Binary modification mask preparation.
4. Hallucination generation using Stable Diffusion.
5. Iterative refinement and output selection.
6. Object segmentation using CLIPSeg.
7. Quantitative and qualitative analysis.
8. Visualization and interpretation of results.

## Experimental Results

- Total generation attempts: 19
- Selected generated images: 10
- Segmentation measurements: 78
- Comparative object measurements: 39
- Segmentation threshold: 0.5

The qualitative evaluation identified successful,
partially successful, and unsuccessful prompt adherence.

CLIPSeg demonstrated useful object localization capabilities,
alongside limitations in category discrimination,
attribute recognition, and spatial reasoning.

## Research Limitations

- Limited experimental sample size.
- Potential manual selection bias.
- Subjective qualitative evaluation.
- Potential segmentation errors.
- Dependence on textual queries and segmentation thresholds.
- Deliberately induced rather than spontaneous hallucinations.

## Reproducibility

The experiment documents model identifiers, prompts,
random seeds, generation parameters, segmentation masks,
software versions, and hardware information.

The notebook was executed using Google Colab
with an NVIDIA Tesla T4 GPU.

## Execution Instructions

1. Open the notebook in Google Colab.
2. Enable a GPU runtime.
3. Install the required libraries.
4. Execute the notebook cells sequentially.

## Academic Purpose

This project was developed as part of an academic
assignment investigating visual hallucinations
in generative artificial intelligence.
