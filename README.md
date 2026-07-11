# 📩 SMS Spam Detection using Multinomial Naive Bayes

## 📌 Overview

This project implements an **SMS Spam Detection System** using **Multinomial Naive Bayes**, a popular machine learning algorithm for text classification. The model classifies SMS messages into **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques.

---

## 🎯 Objective

The objective of this project is to build a machine learning model capable of automatically detecting spam messages by analyzing SMS text. The project demonstrates the complete ML workflow, including data preprocessing, exploratory data analysis, feature extraction, model training, evaluation, and prediction.

---

## 📂 Dataset

- **Dataset:** SMS Spam Collection Dataset
- **Total Records:** 5,572 SMS messages
- **After Removing Duplicates:** 5,169 messages
- **Classes:**
  - Ham (Legitimate)
  - Spam

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CountVectorizer
- Multinomial Naive Bayes

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset Overview
- Data Cleaning
- Missing Value Analysis
- Duplicate Removal
- Class Distribution
- Pie Chart Visualization
- Count Plot
- Message Length Analysis
- Histogram
- Box Plot

---

## ⚙️ Machine Learning Workflow

```
Load Dataset
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Label Encoding
        ↓
Train-Test Split
        ↓
CountVectorizer
        ↓
Multinomial Naive Bayes
        ↓
Prediction
        ↓
Model Evaluation
```

---

## 🤖 Model

**Algorithm Used**

- Multinomial Naive Bayes

**Feature Extraction**

- CountVectorizer

---

## 📈 Evaluation Metrics

The model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

---

## 📷 Sample Prediction

### Input

```
Congratulations! You have won a FREE iPhone. Click here to claim your reward.
```

### Output

```
Spam
```

---

### Input

```
Hi Samith, are we meeting at 5 PM today?
```

### Output

```
Ham
```

---

## 📁 Project Structure

```
SMS-Spam-Detection-using-Multinomial-Naive-Bayes
│
├── NaiveBayes.ipynb
├── spam.csv
└── README.md
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/SMS-Spam-Detection-using-Multinomial-Naive-Bayes.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

---

## 💡 Future Improvements

- TF-IDF Vectorizer
- Hyperparameter Tuning
- Word Cloud Visualization
- Streamlit Web Application
- Flask/FastAPI Deployment
- Email Spam Detection

---

## 📚 Learning Outcomes

- Natural Language Processing (NLP)
- Text Preprocessing
- Feature Extraction
- CountVectorizer
- Naive Bayes Classification
- Model Evaluation
- Machine Learning Pipeline

---


⭐ If you found this project useful, consider giving it a **Star** on GitHub!
