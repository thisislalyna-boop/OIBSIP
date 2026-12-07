# Email / SMS Spam Detection with Machine Learning

**Oasis Infobyte - Data Science Internship - Task 4**

A Natural Language Processing (NLP) project that classifies messages as **spam** or **ham** (legitimate) using TF-IDF features and two machine learning classifiers.

## Dataset

[SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (UCI Machine Learning Repository, also on Kaggle).

- 5,572 messages: 4,825 ham (86.59%) and 747 spam (13.41%)
- No missing values, 403 duplicate rows
- The dataset is **imbalanced**, so accuracy alone is not a reliable metric

## Tools

Python, pandas, scikit-learn, NLTK, matplotlib, seaborn, WordCloud, Jupyter Notebook (VS Code).

## Pipeline

1. **Load** the dataset and check its structure and class distribution
2. **Preprocess** the text: lowercase, punctuation removal, stopword removal, stemming (Porter)
3. **TF-IDF** vectorization (5,000 features)
4. **Split** into train (80%) and test (20%) with stratification
5. **Train** two classifiers: Multinomial Naive Bayes and Logistic Regression
6. **Evaluate** with accuracy, precision, recall, F1-score and confusion matrices
7. **Discuss** why recall matters for spam detection
8. **Bonus:** WordClouds of the most frequent spam and ham words

## Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Multinomial Naive Bayes | 0.9668 | 1.0000 | 0.7517 | 0.8582 |
| Logistic Regression | 0.9686 | 1.0000 | 0.7651 | 0.8669 |

**Best model: Logistic Regression.** It has a slightly higher recall and F1-score for spam, with the same precision of 1.0 (no legitimate message was flagged as spam). It missed 35 spam messages, against 37 for Naive Bayes.

## Why recall matters

Recall measures how much of the real spam is caught. A low recall lets spam, scams and phishing reach the inbox. It must be balanced with precision, because a false positive sends a legitimate message to the spam folder. The F1-score combines both.

## Screenshots

![Class distribution](class_distribution.png)

![Dataset statistics](class_distribution2.png)

![Confusion matrices](confusion_matrices.png)

![Classification reports](confusion_matrices2.png)

![Model comparison](model_comparison.png)

![WordClouds](wordclouds.png)

## How to run

```bash
pip install pandas scikit-learn nltk matplotlib seaborn wordcloud notebook
jupyter notebook Spam_Detection.ipynb
```

The notebook downloads the dataset from UCI automatically. If the download fails, place `spam.csv` (Kaggle version) next to the notebook.

## Possible improvements

N-grams, class weights, an SVM, or a deep learning model (LSTM).

## Files

- `Spam_Detection.ipynb`: the full notebook with outputs
- `README.md`: this file
- Screenshots of the results

## Author

Lyna - Data Science Intern at Oasis Infobyte
