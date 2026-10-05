# 🛡️ Phishing Email Detection

A Python-based Natural Language Processing and Machine Learning project for detecting phishing and spam emails from their textual content.

The project combines text preprocessing, TF-IDF feature extraction, and Logistic Regression to classify suspicious emails.

## 🎯 Objectives

- Detect phishing and spam emails.
- Process and clean email content.
- Extract meaningful textual features.
- Classify emails using Machine Learning.
- Provide interpretable predictions.

## 🔎 Methodology

The project follows a typical NLP classification pipeline:

1. Collect and combine email datasets.
2. Clean and preprocess textual content.
3. Remove HTML tags, URLs, headers, and unnecessary characters.
4. Extract features using TF-IDF.
5. Use unigram and bigram representations.
6. Train a Logistic Regression classifier.
7. Evaluate the model using classification metrics.
8. Provide predictions through an interactive interface.

## 💡 Explainability

The system provides explanations for predictions by identifying textual features that contribute to the classification decision.

## 🖥️ Interface

An interactive interface was developed using **Gradio** to allow users to enter email content and obtain:

- Predicted class
- Phishing probability
- Explanation of relevant textual features

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- NLP
- TF-IDF
- Logistic Regression
- BeautifulSoup
- Regular Expressions
- Joblib
- Gradio

## 👩‍💻 Author

**GHOMARI Alae**
