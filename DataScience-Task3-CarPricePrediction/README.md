# 🚗 Car Price Prediction

**Oasis Infobyte – Data Science Internship (OIBSIP)**  
**Task 3: Car Price Prediction**

## 📌 Project Overview

The goal of this project is to develop and evaluate Machine Learning regression models capable of predicting the selling price of used cars based on different vehicle characteristics.

The project uses the CarDekho dataset and explores how features such as manufacturing year, present price, kilometers driven, fuel type, seller type, and transmission affect a car's selling price.

## 🎯 Objectives

- Understand and explore the used-car dataset.
- Clean and prepare the data for Machine Learning.
- Perform Exploratory Data Analysis (EDA).
- Build and train regression models.
- Evaluate and compare model performance.
- Predict the selling price of a new car.

## 📂 Dataset

**Dataset:** CarDekho – Car Data

The dataset initially contains:
- 301 rows
- 9 columns
- 2 duplicate rows
- No missing values

After removing duplicate rows, the cleaned dataset contains **299 records**.

### Features

| Feature | Description |
|---|---|
| Car_Name | Name of the car |
| Year | Manufacturing year |
| Selling_Price | Selling price (target variable) |
| Present_Price | Current showroom price |
| Kms_Driven | Kilometers driven |
| Fuel_Type | Fuel type |
| Seller_Type | Individual or dealer |
| Transmission | Manual or automatic |
| Owner | Number of previous owners |

**Target variable:** `Selling_Price`

## 🛠️ Technologies & Libraries

- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Loading
Imported the dataset using Pandas and inspected its structure.

### 2. Data Understanding
- Checked dataset dimensions and data types.
- Identified missing values.
- Detected duplicate records.
- Generated descriptive statistics.

### 3. Data Cleaning
- Removed 2 duplicate rows.
- Checked and prepared the target variable.
- Confirmed that no missing values were present.

### 4. Exploratory Data Analysis (EDA)

Several visualizations were created to understand the dataset:

- Selling Price Distribution
- Selling Price vs Present Price
- Selling Price vs Car Manufacturing Year
- Numerical Features Correlation Heatmap

The analysis showed a strong positive correlation (0.88) between `Present_Price` and `Selling_Price`.

### 5. Feature Preparation

- Selected `Selling_Price` as the target variable.
- Excluded `Car_Name` from the input features.
- Identified numerical and categorical variables.
- Applied One-Hot Encoding to categorical features.

### 6. Train-Test Split

The dataset was divided into:
- Training set: 80% (239 samples)
- Testing set: 20% (60 samples)

### 7. Model Training

Three regression algorithms were implemented:

1. Linear Regression
2. Gradient Boosting Regressor
3. Random Forest Regressor

### 8. Model Evaluation

The models were evaluated using:
- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

## 📊 Model Performance

The following results were obtained on the test set:

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Linear Regression | 1.473 | 6.371 | **2.524** | **0.753** |
| Gradient Boosting | **1.160** | 6.744 | 2.597 | 0.738 |
| Random Forest | 1.470 | 12.190 | 3.491 | 0.527 |

### 🏆 Best Performing Model

**Linear Regression** achieved the lowest RMSE (2.524) and the highest R² score (0.753).

This means that the model explains approximately 75.3% of the variance in selling prices on the test set.

Gradient Boosting achieved the lowest MAE (1.160), meaning it had the smallest average absolute prediction error.

Based on RMSE, Linear Regression was selected as the best-performing model.

## 📈 Visualizations

The project includes the following visualizations:

### Selling Price Distribution
![Selling Price Distribution](price_distribution.png)

### Selling Price vs Present Price
![Selling Price vs Present Price](selling_vs_present_price.png)

### Selling Price vs Car Year
![Selling Price vs Car Year](selling_vs_year.png)

### Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

### Model Comparison
![Model Comparison](model_comparison.png)

### Actual vs Predicted Selling Prices
![Actual vs Predicted](actual_vs_predicted.png)

## 🔍 Example Prediction

The trained Linear Regression model was used to estimate the selling price of a sample car with the following characteristics:

- Year: 2017
- Present Price: 5.50
- Kilometers Driven: 30,000
- Fuel Type: Petrol
- Seller Type: Dealer
- Transmission: Manual
- Previous Owners: 0

**Estimated Selling Price: 4.86**

*The prediction is based on the example input and the dataset's original price units.*

## 💡 Key Findings

- Present Price is strongly positively correlated with Selling Price.
- Newer cars generally tend to have higher selling prices.
- Selling prices are distributed unevenly, with many cars concentrated in the lower price range.
- Linear Regression achieved the best RMSE and R² scores among the three tested models.
- Gradient Boosting achieved the lowest MAE.

## ⚠️ Limitations

- The dataset contains a relatively small number of observations.
- The Linear Regression model can produce unrealistic negative price predictions for some inputs.
- Model performance may vary with different train-test splits or datasets.
- The results depend on the features available in the original dataset.

## 📁 Project Structure

```text
DataScience-Task3-CarPricePrediction/
│
├── car_price_prediction.ipynb
├── car data.csv
├── README.md
├── price_distribution.png
├── selling_vs_present_price.png
├── selling_vs_year.png
├── correlation_heatmap.png
├── model_comparison.png
└── actual_vs_predicted.png
```

## ▶️ How to Run

1. Clone or download this repository.
2. Open the `DataScience-Task3-CarPricePrediction` folder.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Make sure `car data.csv` is in the same folder as the notebook.
5. Open `car_price_prediction.ipynb` using Jupyter Notebook or VS Code.
6. Run all cells from top to bottom.

## 📚 Dataset Source

CarDekho Vehicle Dataset – Kaggle:  
https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho

## 👩‍💻 Internship Information

**Organization:** Oasis Infobyte  
**Program:** Data Science Internship (OIBSIP)  
**Task:** Task 3 – Car Price Prediction

---

*This project was completed as part of the Oasis Infobyte Data Science Internship.*