# 🌸 Iris Flower Classification

**Oasis Infobyte – Data Science Internship (OIBSIP)**

## 📌 1. Project Overview

This project focuses on building Machine Learning models to classify Iris flowers into three different species based on their sepal and petal measurements.

The objective is to explore the Iris dataset, perform data visualization, train classification algorithms, and evaluate their performance.

The three Iris species are:
- Setosa
- Versicolor
- Virginica

## 📊 2. Dataset

The project uses the Iris dataset provided by Scikit-learn.

The dataset contains:
- 150 observations
- 4 numerical features
- 3 target classes

### Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

## 🛠️ 3. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## 🔄 4. Project Workflow

1. Dataset loading using Scikit-learn.
2. Exploratory Data Analysis (EDA).
3. Data inspection and descriptive statistics.
4. Data visualization using pairplots and boxplots.
5. Feature correlation analysis using a heatmap.
6. Data preparation and feature selection.
7. Train-test split (80% training and 20% testing).
8. Model training using KNN and Random Forest.
9. Model evaluation using accuracy, precision, recall, F1-score, and confusion matrices.
10. Feature scaling using StandardScaler.
11. Model performance comparison.

## 📸 5. Exploratory Data Analysis and Visualizations

### Pairplot – Iris Dataset

The pairplot illustrates the relationships between the four numerical features and helps visualize the separation between the three Iris species.

![Pairplot](pairplot.png)

### Boxplots

Boxplots help analyze the distribution and variability of the different flower measurements.

![Boxplots](boxplots.png)

### Feature Correlation Matrix

The correlation heatmap highlights relationships between the numerical features. Petal length and petal width show a strong positive correlation of 0.96.

![Correlation Heatmap](correlation_heatmap.png)

## 🤖 6. Machine Learning Models

Three model configurations were evaluated:

### 1. K-Nearest Neighbors (KNN)

A classification algorithm that predicts a flower's species based on its nearest observations.

### 2. KNN with StandardScaler

KNN trained after standardizing the input features using StandardScaler.

### 3. Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to make predictions.

## 📈 7. Model Performance and Results

| Model | Accuracy |
|---|---:|
| KNN (Original) | 100% |
| KNN (Scaled) | 93.33% |
| Random Forest | 90% |

### Confusion Matrix – KNN Scaled

The model correctly classified 28 out of 30 test samples.

![KNN Scaled Confusion Matrix](confusion_matrix_knn_scaled.png)

### Confusion Matrix – Random Forest

The model correctly classified 27 out of 30 test samples.

![Random Forest Confusion Matrix](confusion_matrix_random_forest.png)

### Model Comparison

The following chart compares the performance of the three model configurations.

![Model Comparison](model_comparison.png)

### Best Performing Model

KNN with the original features achieved the highest accuracy of 100% on the test set.

*Note: These results are based on one train-test split with `random_state=42`. Performance may vary with a different split.*

## 🔍 8. Key Findings

- Petal length and petal width are particularly useful for distinguishing Iris species.
- Setosa is clearly separated from the other two species.
- Versicolor and Virginica show some overlapping measurements.
- KNN with the original features achieved the best accuracy in this experiment.
- Feature scaling did not improve KNN performance on this particular test split.

## 📁 9. Project Structure

```text
DataScience-Task1-IrisClassification/
│
├── README.md
├── Iris_Classification.ipynb
├── boxplots.png
├── pairplot.png
├── correlation_heatmap.png
├── confusion_matrix_knn_scaled.png
├── confusion_matrix_random_forest.png
└── model_comparison.png
```

## 🎯 10. Conclusion

This project demonstrates the complete workflow of a Machine Learning classification task, from data exploration and visualization to model training and evaluation.

The experiment shows that KNN with the original features achieved the best performance, with an accuracy of 100% on the test set.

Through this project, practical experience was gained in data preprocessing, exploratory data analysis, data visualization, classification algorithms, and model evaluation.

---

**Internship:** Oasis Infobyte – Data Science Internship (OIBSIP)  
**Task:** Task 1 – Iris Flower Classification