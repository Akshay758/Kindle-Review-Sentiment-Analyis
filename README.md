# Kindle Sentiment Analysis (NLP Project)

## 🧠 Overview
This project focuses on analyzing Amazon Kindle Store reviews and building a machine learning model to classify reviews as **positive or negative** using Natural Language Processing (NLP).

---

## 🎯 Objective
- Perform sentiment analysis on customer reviews  
- Clean and preprocess raw text data  
- Convert text into numerical features using NLP techniques  
- Build ML models for classification  
- Compare model performance  

---

## 📂 Dataset Description

- **asin** → Product ID  
- **reviewText** → Full review text  
- **overall / rating** → Rating (1–5 stars)  
- **reviewTime** → Review date  
- **reviewerID** → Unique user ID  
- **summary** → Short review title  

---

## 🛠️ Technologies Used

- Python 🐍  
- Pandas  
- NumPy  
- Scikit-learn  
- NLTK  
- BeautifulSoup  
- Regex  

---

## 🔄 Workflow

### 1️⃣ Data Cleaning
- Lowercasing text  
- Removing HTML tags  
- Removing URLs  
- Removing special characters  
- Removing stopwords  

---

### 2️⃣ Feature Engineering
- Bag of Words (CountVectorizer)  
- TF-IDF Vectorization  

---

### 3️⃣ Model Building
- Gaussian Naive Bayes  
- Multinomial Naive Bayes  
- Logistic Regression  

---

### 4️⃣ Model Training
- Train-test split (80/20)  
- Model fitted on TF-IDF features  

---

### 5️⃣ Evaluation Metrics
- Accuracy Score  
- Confusion Matrix  
- Precision, Recall, F1-score  

---

## 📈 Results

- TF-IDF performed better than CountVectorizer  
- Logistic Regression gave the best performance  
- Final accuracy achieved: **~88%**  

---

## 🔍 Key Insights

- Feature engineering plays a major role in NLP performance  
- TF-IDF captures word importance better than simple counts  
- Proper preprocessing improves model accuracy significantly  

---

## 🚀 How to Run

```bash
# Clone repository
git clone https://github.com/your-username/amazon-sentiment-analysis.git

# Install dependencies
pip install -r requirements.txt

# Open notebook
jupyter notebook
