# Burned Area Detection — PlanetScope U-Net

## Overview

This project provides a complete workflow for **burned area detection on PlanetScope imagery using a U-Net semantic segmentation model**. The framework is designed to work with study sites located in different parts of the world and supports training, fine-tuning, and prediction within a Google Colab environment.

The primary input data are **PlanetScope images** and manually prepared polygon labels. Optional Sentinel-2 and Landsat imagery can also be incorporated as additional predictors.

The entire pipeline is implemented using **Jupyter notebooks in Google Colab**, with data and outputs stored on Google Drive.

---

## Features

- Burned area segmentation using a U-Net architecture.
- Support for multiple study sites worldwide.
- Patch generation from PlanetScope imagery.
- Optional integration of Sentinel-2 and Landsat data.
- Dataset merging across different sites.
- Model training and fine-tuning.
- Prediction on new areas without reference labels.
- Google Colab and Google Drive integration.

---

## Input Data

### Required

Input data should be divided for using in 2 different pipelines: one is for training the model, another one - for prediction step (using a model)

For each study site that we want to train the model on, the user must provide:

- **PlanetScope predictors** (`*_predictors.tif`)
- **Ground truth polygons** (`*_polygons.gpkg`)

These ones should be put in a folder {Project_folder}/data/{site_name}.

Ground truth masks (`*_polygons.gpkg`) contain three classes:

| Value | Meaning                  |
|-------|--------------------------|
| 0     | Non-burned area          |
| 1     | Burned area              |
| 255   | Unmapped / ignored pixels |

### Optional

Additional predictors can be downloaded and included:

- Sentinel-2 imagery
- Landsat imagery

---

## Workflow

The typical workflow consists of the following steps:

1. Prepare PlanetScope imagery and polygon labels and loading them to the folder {Project_folder}/data/{site_name}.
2. Optionally download Sentinel-2 and Landsat data.
3. Generate training patches for each site.
4. Merge patches from multiple sites into a single dataset.
5. Train the U-Net model.
6. Fine-tune an existing model if needed (when new sites become available for training).
7. Perform predictions on new areas of interest (AOIs) providing Planetscope (optionally Sentinel and/or Landsat) images without ground trough.

---

## Prediction Workflow

To perform inference on a new area, the user only needs to provide:

- AOI polygons (only if Sentinel 2 or Landsat images will be used for enhancing the prediction)
- Input raster images (Planetscope optionally Sentinel and/or Landsat)

No ground truth polygons are required for prediction.

---

## Project Structure

### `data/`
Contains all site-specific datasets and merged patch datasets for training a model.

### `experiments/`
Stores experiment outputs: plots and test evaluations.

### `models/final/`
Contains final trained models.

### `models/checkpoints/`
Contains intermediate checkpoints saved during training.

### `Predictions/`
Stores generated prediction outputs.

### `notebooks/`
Contains all Google Colab notebooks:

- `User_Satellite_Downloads.ipynb`
- `Patch_creation.ipynb`
- `Merging_patches.ipynb`
- `Training.ipynb`
- `Fine-tuning.ipynb`
- `Prediction.ipynb`

### `src/`
Contains reusable Python functions.

### `Prediction_input/`
Contains user-provided inputs:

- AOI for downloading Sentinel-2 and Landsat images
- Planetscope images for prediction
- Downloaded Sentinel-2 and Landsat images

### `tensorboard/`
Stores TensorBoard logs.

---

## Computing Environment

The project is designed to run in:

- **Google Colab**
- **Google Drive**

GPU acceleration is strongly recommended for training and fine-tuning.

---

## Intended Use

This framework is intended for research and experimentation in burned area mapping using high-resolution satellite imagery.

---
| [Getting Started](https://github.com/EVMiasnikov/U-Net_for_burned_areas/wiki/1.-Getting-Started) →