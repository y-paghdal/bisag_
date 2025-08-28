# n+bisag_ : Flood Detection & Prediction Using Machine Learning

This repository contains Jupyter Notebooks and associated data/code for in-depth flood analysis and prediction using various machine learning models. The project is focused on data-driven flood susceptibility mapping and event prediction with an application to regional datasets such as Surat and Darbhanga.

## Contents

- `Untitled0.ipynb`: Exploratory Data Analysis (EDA) and ML model training for Surat flood dataset.
- `flood_j.ipynb`: End-to-end ML pipeline for flood prediction (including Random Forest, XGBoost, SVM, LSTM, SMOTE, and hyperparameter tuning) on Darbhanga dataset.
- `suratweighted1.csv` & `darbhanga_training.csv`: Example CSVs for Surat and Darbhanga regions (not included in repo, see usage).

---

## Project Overview

### Objective

- **Analyze flood data for Indian regions** (e.g., Surat, Darbhanga)
- **Perform EDA** to understand data distribution, missing values, and key features
- **Build and evaluate multiple machine learning models**:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting / XGBoost
  - Support Vector Machine (SVM)
  - LSTM (Deep Learning)
- **Optimize models** using Grid Search and Optuna
- **Handle imbalanced data** using SMOTE oversampling

---

## Notebooks Summary

### 1. Untitled0.ipynb (Surat Flood EDA & ML)

- **Loads** `suratweighted1.csv` into a DataFrame
- **Performs EDA**:  
  - Displays data types, descriptive statistics, and checks/drops missing values
  - Visualizes target (`floodclass`) distribution
  - Computes feature correlations with target
- **Prepares data** for ML modeling

### 2. flood_j.ipynb (Darbhanga Flood ML End-to-End)

- **Loads** `darbhanga_training.csv` and prepares features/target
- **Splits data** into training/testing sets with stratification
- **Trains and evaluates**:
  - Random Forest (accuracy, confusion matrix, classification report, ROC-AUC)
  - XGBoost (accuracy, classification report, ROC-AUC)
  - Support Vector Machine (SVM)
  - LSTM neural network (Keras)
- **Shows feature importances** for Random Forest
- **Performs Grid Search and Optuna-based hyperparameter tuning**
- **Handles class imbalance** with SMOTE oversampling
- **Includes plots** (e.g., ROC curves, feature importances)

---

## How to Use

1. **Clone the repository**:
   ```bash
   git clone https://github.com/y-paghdal/bisag_.git
   cd bisag_
   ```

2. **Install dependencies**:
   - The notebooks use `pandas`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`, `imblearn`, `tensorflow` (for LSTM), and `optuna`.
   - Install all required packages (e.g., using pip):
     ```bash
     pip install -r requirements.txt
     ```
     Or install inside notebook cells:
     ```python
     !pip install pandas scikit-learn xgboost matplotlib seaborn imbalanced-learn tensorflow optuna
     ```

3. **Place CSV data files** (e.g., `suratweighted1.csv`, `darbhanga_training.csv`) in the project folder.

4. **Open and run the notebooks** (`Untitled0.ipynb`, `flood_j.ipynb`) in Jupyter or Google Colab.

---

## Results & Insights

- **Random Forest and XGBoost** typically achieve the best balance of recall and overall accuracy for flood detection.
- **SMOTE** improves model performance on imbalanced datasets.
- **Feature importance analysis** can help identify key flood-driving variables (e.g., elevation, slope, flow accumulation, TWI/SPI).
- **ROC-AUC scores** and **classification reports** provide full metrics for model comparison.

---

## Example Notebooks

- `Untitled0.ipynb`: [Surat EDA and ML pipeline](https://github.com/y-paghdal/bisag_/blob/main/Untitled0.ipynb)
- `flood_j.ipynb`: [Darbhanga full ML workflow](https://github.com/y-paghdal/bisag_/blob/main/flood_j.ipynb)

---

## Acknowledgments

- Datasets and project are for educational and research purposes only.
- Based on open-source Python ML libraries and regional GIS data.

---

## License

This project is open-sourced under the MIT License.
