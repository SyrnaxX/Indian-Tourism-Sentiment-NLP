# 🇮🇳 General Indian Tourism Sentiment Analysis

A standalone NLP project analyzing general Indian tourist reviews. This serves as a foundational baseline for the larger **WanderWise AI** platform.

## 🎯 Objective
To classify Indian tourist reviews into Positive, Neutral, or Negative sentiments using traditional Machine Learning techniques.

## 🛠️ Tech Stack
- Python, Pandas, Scikit-learn
- TF-IDF Vectorization
- [Linear SVM ]

## ⚠️ Known Limitations & Learnings
This model performs excellently on clearly positive or negative reviews. However, it **struggles with mixed/neutral reviews** (e.g., *"The journey was tiring, but the darshan was peaceful"*). 
* **Why?** TF-IDF is a "Bag-of-Words" approach. It counts word frequencies but lacks contextual understanding of contrasting conjunctions like "but". 
* **Solution Implemented:** In the main WanderWise AI project, we upgraded to a region-specific dataset and explored advanced models (Logistic Regression) to improve neutral classification.
