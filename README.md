# Calorie Burnt Prediction

This project uses Machine Learning (XGBoost) to predict the calories burnt during exercise based on various factors.

## Overview

The notebook covers the following steps:
1.  **Data Collection & Processing**: Loading and inspecting data from `calories.csv` and `exercise.csv`.
2.  **Data Analysis**: Statistical measures and data visualization using Seaborn.
3.  **Model Training**: Training an XGBoost Regressor model.
4.  **Evaluation**: Evaluating the model's performance.

## Dependencies

*   Python 3.x
*   numpy
*   pandas
*   matplotlib
*   seaborn
*   scikit-learn
*   xgboost

## Usage

1.  Ensure you have the required dependencies installed:
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn xgboost
    ```
2.  Download the dataset files `calories.csv` and `exercise.csv` and place them in the project directory.
3.  Open `Calorie_Burnt_Prediction.ipynb` in Jupyter Notebook or JupyterLab.
4.  Run the cells to execute the analysis and prediction.

**Note**: The notebook currently expects data files in `/content/` (Google Colab default). You may need to update the file paths in the notebook to match your local directory structure (e.g., remove `/content/`).
