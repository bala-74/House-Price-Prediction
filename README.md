# 🏡 House Price Prediction | Machine Learning

A Machine Learning regression project that predicts residential house prices using housing features such as living area, overall quality, location-related attributes, and property characteristics.

This project explores data preprocessing, feature engineering, regression algorithms, hyperparameter tuning, and model evaluation using Python and Scikit-learn.

## 📌 Project Overview

House prices depend on several factors, including the size of the property, quality of construction, number of rooms, and other characteristics.

The objective of this project is to develop a Machine Learning model that learns patterns from historical housing data and predicts the sale price of houses.

The project uses the **House Prices: Advanced Regression Techniques** dataset from Kaggle.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand relationships between housing features and sale prices.
- Handle missing values and categorical variables.
- Apply feature engineering to create meaningful features.
- Train and compare multiple regression models.
- Optimize model performance using GridSearchCV.
- Generate predictions for unseen test data.

## 📂 Dataset

**Source:** [Kaggle – House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

The dataset contains information about residential properties, including:

- Overall quality
- Living area
- Garage information
- Number of rooms
- Basement area
- Year built
- Neighborhood

**Target Variable:** `SalePrice`

The target variable represents the final sale price of each house.

## ⚙️ Project Workflow

### 1. Data Loading and Exploration

- Loaded training and testing datasets using Pandas.
- Examined dataset dimensions, data types, and missing values.
- Explored numerical and categorical features.

### 2. Exploratory Data Analysis

- Analyzed the distribution of house prices.
- Examined correlations between numerical features.
- Identified important features affecting sale prices.

### 3. Feature Engineering

Created additional features to improve model learning:

- `TotalSF` – Combined total square footage.
- `TotalBath` – Combined bathroom count.

### 4. Data Preprocessing

Applied preprocessing techniques to prepare the dataset:

- Median imputation for missing numerical values.
- Most-frequent imputation for categorical values.
- One-Hot Encoding for categorical features.
- Standard Scaling for numerical features.

### 5. Model Training and Comparison

Experimented with multiple regression algorithms:

| Algorithm                   | Purpose                       |
| --------------------------- | ----------------------------- |
| Linear Regression           | Baseline regression model     |
| Ridge Regression            | Regularized linear regression |
| Random Forest Regressor     | Ensemble learning             |
| Gradient Boosting Regressor | Boosting-based regression     |

### 6. Hyperparameter Tuning

Used **GridSearchCV** to search for better Random Forest hyperparameters through cross-validation.

### 7. Model Evaluation

Evaluated model performance using:

- MAE – Mean Absolute Error
- RMSE – Root Mean Squared Error
- R² Score – Coefficient of Determination
- RMSLE – Root Mean Squared Logarithmic Error (Kaggle evaluation metric)

Applied logarithmic transformation to the target variable using `log1p()` to improve prediction performance.

## 📊 Kaggle Performance

| Metric             |                                       Result |
| ------------------ | -------------------------------------------: |
| Kaggle Competition | House Prices: Advanced Regression Techniques |
| Evaluation Metric  |                                        RMSLE |
| Kaggle Score       |                                  **0.14348** |

Lower RMSLE indicates better prediction performance.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Kaggle

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── README.md
├── submission.csv
```

*Note: The model file should contain the trained model along with the preprocessing objects required for predictions. Include it only if you have saved that bundle.*

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/House-Price-Prediction.git
   ```

2. Navigate to the project directory.

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn joblib
   ```

4. Download the dataset from the Kaggle competition page.

5. Place `train.csv` and `test.csv` in the expected dataset directory.

6. Open the Jupyter Notebook or upload it to Google Colab.

7. Run the notebook cells to perform preprocessing, train models, evaluate performance, and generate predictions.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Regression-based Machine Learning.
- Exploratory Data Analysis.
- Feature Engineering.
- Handling missing data.
- Encoding categorical variables.
- Feature scaling.
- Model comparison and evaluation.
- Hyperparameter optimization.
- Kaggle competition workflows.

## 🔮 Future Improvements

- Experiment with XGBoost and other boosting algorithms.
- Explore advanced feature selection techniques.
- Improve performance through ensemble methods.
- Build an interactive application for house price prediction.

## 👨‍💻 Author

**Balaji**

Second-Year Computer Science Engineering Student

Exploring Machine Learning through hands-on projects and practical implementations.

---

⭐ If you find this project useful, consider giving the repository a star!

**Part of my Machine Learning learning journey.**
