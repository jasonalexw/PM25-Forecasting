# PM2.5 Multi-Horizon Forecasting

Final Project Supervised Machine Learning
Kelompok 5 - Institut Teknologi Sepuluh Nopember

## Project Overview

This project compares the accuracy and interpretability
of glass-box and black-box machine learning models
for forecasting PM2.5 concentrations at 1-hour,
6-hour, and 24-hour horizons.

## Dataset

Beijing Multi-Site Air Quality Dataset from the
UCI Machine Learning Repository.

- 12 air quality monitoring stations
- 420,768 observations
- Period: March 2013 - February 2017
- License: CC BY 4.0

Source: https://doi.org/10.24432/C5RK5G

Citation:
Chen, S. (2017). Beijing Multi-Site Air Quality
[Dataset]. UCI Machine Learning Repository.

## Repository Structure

- main.ipynb: Complete analysis and modeling
- requirements.txt: Python dependencies
- data_raw/: Original dataset (12 CSV files)

## How to Run

1. Clone or download this repository.
2. Make sure Python 3.13 is installed.
3. Open a terminal in the project folder.
4. Install the required dependencies:

   pip install -r requirements.txt

5. Launch Jupyter Notebook:

   jupyter notebook

6. Open main.ipynb.
7. Run all cells sequentially from top to bottom.

## Execution Order

1. Configuration and dataset loading
2. Data understanding and cleaning
3. Exploratory data analysis
4. Preprocessing and feature engineering
5. Model construction and selection
6. Model evaluation and interpretability analysis
7. Prediction intervals and robustness analysis
8. Visualization and model optimization
9. Additional experiments

## Outputs

Evaluation tables are automatically saved in tables/.
Visualizations are automatically saved in figures/.

A full execution may take approximately 2 hours
or longer, depending on the available hardware.