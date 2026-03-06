# Road Damage Frame Enhancement Pipeline

## Overview
This project implements a frame enhancement pipeline for road damage detection from video recordings. The pipeline improves frame quality by reducing noise, enhancing contrast, and preserving structural details to support accurate crack detection.

---

## Features
- Extracts frames from video at a specific interval (every 30th frame)
- Converts frames to grayscale for processing
- Applies:
  - Gaussian and Median filtering for noise reduction
  - Contrast stretching
  - Histogram equalization
- Generates visual outputs:
  - Original vs enhanced images
  - Histograms of intensity values
  - Standard deviation comparison for quality metrics

---

## Installation
1. Install Python 3.9+  
2. Install dependencies:

```bash
pip install opencv-python numpy matplotlib
