# Dataset Description

## Overview

The dataset used in this research consists of 20 original Mars Perseverance rover images obtained from NASA's Mars 2020 raw image archive.

Three additional versions were generated from each original image using controlled Gaussian blur, resulting in 80 total samples.

## Dataset Composition

| Category | Gaussian Kernel | Number of Images |
|---|---:|---:|
| Original | None | 20 |
| Mild Blur | 5×5 | 20 |
| Moderate Blur | 15×15 | 20 |
| Strong Blur | 31×31 | 20 |
| **Total** | | **80** |

## Image Features

The following features were extracted:

- Laplacian variance
- Canny edge density
- Mean local contrast
- Regional Laplacian variance

## Dataset Preparation

The original images were retained as the baseline. Blurred samples were generated using Gaussian filtering with three different kernel sizes.

The resulting dataset was organized into four categories corresponding to the blur levels.

## Data Source

NASA Mars 2020 Perseverance Raw Images:

https://mars.nasa.gov/mars2020/multimedia/raw-images/

## Important Note

The blurred images are synthetically generated samples, not images collected from the rover under naturally degraded conditions.

The dataset contains 20 independent original images, and the 80 samples should not be interpreted as 80 independent source images.
