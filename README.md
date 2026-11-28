# Applied Machine Learning – Car Price Prediction

## Project Overview

This project focuses on predicting used car prices using machine learning regression techniques.

It was completed as part of my MSc in Data Science and Business Analytics at Asia Pacific University (APU), Malaysia, for the Applied Machine Learning module.

The project explores a used car dataset, performs data preprocessing and exploratory data analysis, and develops machine learning models to predict car prices. Three regression algorithms are compared to evaluate their predictive performance.

## Project Objectives

- Explore and understand the used car dataset.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Apply feature encoding and scaling.
- Develop and evaluate machine learning regression models.
- Compare model performance using different evaluation metrics.
- Identify the most suitable model for predicting car prices.

## Dataset

The project uses a used car price dataset containing:

- 19,237 records
- 18 features
- Target variable: `Price`

### Dataset Features

The dataset includes information about:

- Car manufacturer and model
- Production year
- Vehicle category
- Leather interior
- Fuel type
- Engine volume
- Mileage
- Number of cylinders
- Gearbox type
- Drive wheels
- Number of doors
- Steering wheel position
- Car colour
- Number of airbags
- Levy

The dataset is included in the `dataset` folder.

## Technologies and Libraries

**Programming Language**
- Python

**Data Analysis and Visualisation**
- Pandas
- NumPy
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn
- XGBoost

**Development Environment**
- Jupyter Notebook
- Google Colab

## Methodology

### 1. Data Exploration

- Examined the dataset structure.
- Identified missing values.
- Analysed numerical features.
- Explored car price distributions.
- Used histograms, box plots and scatter plot matrices.

### 2. Data Preprocessing

- Handled missing numerical values using median imputation.
- Converted mileage into numerical values.
- Removed the Turbo text from engine volume values.
- Applied one-hot encoding to categorical features.
- Removed the ID column before model training.

### 3. Feature Scaling

Applied StandardScaler to the training and testing features used by Linear Regression.

### 4. Train-Test Split

The dataset was divided into:

- 80% training data
- 20% testing data

A random state of 42 was used.

### 5. Machine Learning Models

Three regression algorithms were implemented:

**Linear Regression**

Used as a baseline regression model to understand the relationship between car features and selling prices.

**Random Forest Regressor**

Used an ensemble of decision trees to capture complex relationships between car features and prices.

Configuration:
- 100 estimators
- Random state: 42

**XGBoost Regressor**

Used gradient boosting to explore another tree-based regression approach.

## Model Evaluation

The models were evaluated using three regression metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### Model Performance Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 14,155.02 | 42,433.59 | -4.7816 |
| Random Forest | 4,244.42 | 10,066.60 | 0.6746 |
| XGBoost | 6,533.21 | 18,522.85 | -0.1017 |

### Results and Findings

Random Forest achieved the best performance among the three models.

It recorded:
- MAE: 4,244.42
- RMSE: 10,066.60
- R² Score: 0.6746

The results show that Random Forest performed better than Linear Regression and XGBoost on the test dataset.

The Linear Regression and XGBoost models produced negative R² scores, indicating that they performed worse than a simple mean-based prediction on this test set.

Random Forest also provided feature importance scores, helping identify which features contributed most to its predictions.

## Cross-Validation

Five-fold cross-validation was performed on the Linear Regression model using R² as the evaluation metric.

This was used to examine how consistently the model performed across different training subsets.

The recorded mean cross-validation R² score was -5.9629, indicating poor performance and a need for further model improvement.

## Repository Structure

```text
Applied-Machine-Learning-Car-Price-Prediction/
│
├── README.md
│
├── AML Assignment.ipynb
│
├── dataset/
│   └── car price prediction.csv
│
├── requirements.txt
│
└── images/
    └── model_comparison.png
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/MohammadTahaNadwi/Applied-Machine-Learning-Car-Price-Prediction.git
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the Notebook

Open `AML Assignment.ipynb` using Jupyter Notebook or Google Colab.

### 4. Load the Dataset

Make sure the dataset path in the notebook points to the CSV file inside the `dataset` folder.

### 5. Run the Notebook

Execute the notebook cells to perform data exploration, preprocessing, model training and evaluation.

## Conclusion

This project provided practical experience in applying machine learning techniques to a real-world regression problem.

The comparison demonstrated that Random Forest achieved the strongest predictive performance among the three models evaluated.

It also provided an opportunity to explore data preprocessing, feature engineering, model evaluation and cross-validation.

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
BSc (Hons) Computing Graduate with Distinction

GitHub: [@MohammadTahaNadwi](https://github.com/MohammadTahaNadwi)

---

*Academic Project – Applied Machine Learning Module*  
*Asia Pacific University (APU), Malaysia*
