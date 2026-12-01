# Mars Rover Image Quality Assessment

An independent research project investigating how image-processing features and machine learning can distinguish controlled Gaussian blur levels in Mars rover images.

## Research Overview

This project examines whether global image-quality features and regional image-detail measurements can help identify different levels of blur in Mars Perseverance rover images.

A particular focus is distinguishing genuinely blurred images from naturally low-detail scenes.

## Methodology

The dataset consists of 20 original Mars rover images and three synthetically blurred versions of each image, producing 80 samples across four classes:

- Original
- Mild blur (5×5 Gaussian kernel)
- Moderate blur (15×15 Gaussian kernel)
- Strong blur (31×31 Gaussian kernel)

The extracted image features include:

- Laplacian variance
- Canny edge density
- Mean local contrast
- Regional Laplacian variance

Four Random Forest classification models were evaluated using group-based validation.

## Repository Contents

- `Mars_Rover_Image_Classification_GitHub.ipynb` — Google Colab/Jupyter notebook containing the image-processing and machine-learning workflow.
- `README.md` — Project overview and documentation.
- `.gitignore` — Files excluded from version control.

## Tools and Technologies

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Key Findings

The best-performing model achieved **91.25% accuracy** in five-fold GroupKFold validation.

Repeated GroupShuffleSplit evaluations produced a mean accuracy of **86.88%**, highlighting the variability associated with the limited number of independent source images.

Regional image features provided additional spatial information, although their improvement in classification performance was not consistent across validation strategies.

## Limitations

- The dataset contains only 20 independent original images.
- Blur was introduced synthetically using Gaussian filters.
- Results should not be interpreted as evidence of equivalent performance on real-world rover image degradation.

## Data Source

Original imagery was obtained from NASA's Mars 2020 Perseverance raw image archive:

https://mars.nasa.gov/mars2020/multimedia/raw-images/

## Author

Avetis Sahakian  
BS in Engineering Sciences  
American University of Armenia

---

*Independent research project.*
