# HeLa Cell Geometry Analysis

This project contains Python notebooks developed for my bachelor’s thesis on modeling and analyzing the geometric impact of rapamycin on HeLa cell proliferation.

The notebooks cover microscopy image processing, geometric measurements, data analysis, and Markov chain modeling.

## Microscopy images

The image-analysis code is designed to process microscope images supplied by the user. The original images used in my analysis are not included in this repository, so the image-based results cannot be reproduced from the repository alone. Users will need to provide compatible images and set the image paths in the notebooks.

## Contents

- `SWimageanalysis.ipynb` — microscopy image processing
- `SWdatasets.ipynb` — image data processing
- `SWgraphs.ipynb` — analysis and visualizations
- `SWmarkovmodel.ipynb` — Markov chain modeling

## Data and reproducibility

The `data/` folder contains per-image measurements from five treatment conditions. `SWgraphs.ipynb` uses these CSV files to produce plots and statistical comparisons, so that analysis can be run without the original microscope images.

The original microscope images are not included. `SWimageanalysis.ipynb` and `SWdatasets.ipynb` are designed to analyze microscope images supplied by the user; images are needed to rerun image processing or generate new measurement CSVs.
