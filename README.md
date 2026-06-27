# 🚀 Clickbait Detection using NLP & Machine Learning

> An end-to-end Natural Language Processing (NLP) project that automatically classifies online news headlines as **Clickbait** or **Non-Clickbait** using advanced text preprocessing, feature engineering, and comparative machine learning models.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn">
  <img src="https://img.shields.io/badge/NLP-TF--IDF-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge">
</p>

---

## 📖 Overview

Clickbait headlines are designed to maximize user engagement by exploiting curiosity and emotional triggers. While effective at attracting clicks, they often misrepresent content and reduce the credibility of online media.

This project develops a complete **Natural Language Processing (NLP)** pipeline capable of automatically identifying clickbait headlines. Multiple machine learning algorithms were trained, compared, and evaluated to determine the most effective model for text classification.

---

## 🎯 Objectives

- Build an end-to-end NLP classification pipeline
- Clean and preprocess raw textual data
- Convert text into numerical representations using TF-IDF
- Compare multiple supervised machine learning models
- Evaluate model performance using standard classification metrics
- Identify the best-performing model for clickbait detection

---

# 🧠 Problem Statement

Given a news headline, predict whether it is:

- ✅ Clickbait
- ❌ Non-Clickbait

Example:

| Headline | Prediction |
|----------|------------|
| You Won't Believe What Happened Next! | Clickbait |
| NASA Successfully Launches New Weather Satellite | Non-Clickbait |

---

# 📂 Dataset

**Source:** Kaggle Clickbait Dataset

### Features

- News Headlines
- Binary Target Label

### Target Classes

| Label | Meaning |
|-------|----------|
| 0 | Non-Clickbait |
| 1 | Clickbait |

---

# 🛠 Tech Stack

| Category | Tools |
|-----------|------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| NLP | NLTK |
| Feature Engineering | CountVectorizer, TF-IDF |
| Machine Learning | Scikit-Learn |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook |

---

# 📊 Exploratory Data Analysis

The project begins with exploratory analysis to understand the characteristics of clickbait headlines.

### Analysis Performed

- Missing value detection
- Class distribution
- Headline length analysis
- Word frequency analysis
- WordCloud visualization
- Data balance verification

### Key Insights

- Dataset contains balanced classes
- Clickbait headlines rely heavily on emotional and curiosity-driven vocabulary
- Non-clickbait headlines are more descriptive and information-oriented
- Proper text preprocessing significantly improves classification performance

---

# ⚙️ NLP Pipeline

```text
Raw Headlines
       │
       ▼
Text Cleaning
       │
       ▼
Lowercase Conversion
       │
       ▼
Remove Punctuation
       │
       ▼
Stopword Removal
       │
       ▼
Tokenization
       │
       ▼
CountVectorizer
       │
       ▼
TF-IDF Vectorization
       │
       ▼
Machine Learning Models
       │
       ▼
Prediction
```

---

# 🤖 Models Evaluated

The project compares multiple supervised learning algorithms.

| Model | Description |
|---------|-------------|
| Logistic Regression | Linear baseline classifier |
| SGD Classifier | Efficient linear classifier for sparse text |
| Decision Tree | Rule-based classification |
| Random Forest | Ensemble learning model |
| K-Nearest Neighbors | Distance-based classifier |

Each model was trained using the same TF-IDF feature vectors for fair comparison.

---

# 📈 Model Evaluation

Performance was measured using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

The comparative analysis highlights how different algorithms behave when dealing with high-dimensional sparse textual features.

---

# 🏆 Best Performing Model

After evaluating multiple models, the **SGD Classifier** trained on **TF-IDF features** achieved the best overall performance.

### Why SGD?

- Excellent performance on sparse text data
- Fast training time
- Strong generalization capability
- Highly scalable for large datasets

---

# 📊 Project Workflow

```text
Dataset
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Text Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Count Vectorization
   │
   ▼
TF-IDF Transformation
   │
   ▼
Model Training
   │
   ▼
Performance Evaluation
   │
   ▼
Final Prediction
```

---



# 💡 Key Findings

- TF-IDF features significantly outperformed raw word counts.
- Linear classifiers generalized better than tree-based methods.
- Proper preprocessing contributed more to performance than increasing model complexity.
- Clickbait headlines consistently exhibit predictable linguistic patterns.

---

# 🚀 Future Improvements

Potential enhancements include:

- LSTM Networks
- Bidirectional LSTM
- BERT
- RoBERTa
- DistilBERT
- SHAP Explainability
- Hyperparameter Optimization
- Model Deployment using Flask or FastAPI
- Docker Containerization

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/clickbait-detection.git
```

Navigate into the project

```bash
cd clickbait-detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```text
clickbait-classification.ipynb
```

---

# 📦 Requirements

```
Python >= 3.10
numpy
pandas
matplotlib
seaborn
nltk
scikit-learn
wordcloud
jupyter
```

---

# 🎓 Learning Outcomes

This project demonstrates practical experience in:

- Natural Language Processing (NLP)
- Text preprocessing pipelines
- Feature engineering with TF-IDF
- Machine Learning model comparison
- Classification model evaluation
- Performance analysis
- Error analysis
- End-to-end ML workflow development

---

# 👨‍💻 Author

**Rishabh Gupta**

M.S. Business Analytics  
University of Louisville

**Areas of Interest**

- Machine Learning
- Natural Language Processing
- Predictive Analytics
- Data Science
- Artificial Intelligence

---

## ⭐ If you found this project interesting, consider giving it a star!

It helps others discover the project and supports future improvements.
