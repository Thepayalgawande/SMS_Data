# 📱 SMS Spam Classification – Machine Learning Project

A complete **Machine Learning** project that classifies SMS messages into **Spam** or **Ham** using text preprocessing, TF-IDF vectorization, and classical ML algorithms like Naive Bayes and Logistic Regression.
The project includes full EDA, preprocessing, feature engineering, model training, evaluation, and visualizations.

---

## 🚀 Project Overview

SMS spam detection is a common real-world problem faced by telecom companies and messaging platforms.
This project demonstrates a complete **end-to-end ML pipeline** to detect spam messages using classical machine learning.

---

## 📂 Dataset

The dataset used is:

```
sms_data.csv
```

It typically contains:

* **label** → “spam” or “ham”
* **message/text** → SMS content

---

## 🔧 Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* NLTK
* Jupyter Notebook

---

## 🧹 1. Data Cleaning

Steps performed:

* Removing duplicates
* Handling missing values
* Lowercasing
* Removing punctuation, numbers, emojis
* Tokenization
* Stopword removal
* Stemming using **PorterStemmer**

---

## 🔍 2. Exploratory Data Analysis (EDA)

EDA includes:

* Spam vs Ham distribution
* Message length analysis

  * Character count
  * Word count
* Histograms
* Boxplots
* WordCloud visualization for Spam & Ham
* Correlation heatmaps (for numeric features)

---

## 🧩 3. Feature Engineering

Created numeric features:

* `num_chars`
* `num_words`
* `num_sentences`

Converted text into numeric form using:

### ✅ **TF-IDF Vectorization**

This vectorizer represents SMS text as weighted word frequencies.

---

## 🤖 4. Machine Learning Models

Models trained:

* **Multinomial Naive Bayes**
* **Logistic Regression**
* **Support Vector Machine (SVM)**
* (Optional) Decision Tree / Random Forest

---

## 📊 5. Model Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix
* Classification Report

---

## 📁 Repository Structure

```
SMS-Spam-ML/
│── sms_data.csv
│── SMS_Analysis.ipynb
│── figures/
│     ├── spam_wordcloud.png
│     ├── ham_wordcloud.png
│     ├── hist_num_words.png
│     ├── hist_num_chars.png
│── README.md
```

---

## 🎯 Final Results

* Achieved high accuracy and precision using classical ML.
* TF-IDF + Naive Bayes performed exceptionally well for text classification.
* Spam messages show higher word and character counts in general.

---

## 📌 Future Improvements

* Deploy the model using Flask/Streamlit
* Use deep learning models (LSTM, Bi-LSTM)
* Implement BERT-based classification

---

## 🤝 Contributing

Pull requests are welcome.
Feel free to fork and improve the project!

---

## 📜 License

This project is open-source and available under the **MIT License**.

