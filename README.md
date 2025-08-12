# Elvvo_NLP_Internship
# 🚀 NLP Internship Projects – Elvvo
This repository contains three **Natural Language Processing (NLP)** projects developed during my internship at **Elvvo**. The projects leverage state-of-the-art **Large Language Models (LLMs)**, semantic similarity techniques, and classic machine learning approaches to solve real-world problems.

## 📂 Projects Overview
### **1️⃣ Abstractive Summarization with Pretrained LLMs**
**Objective:** Generate concise, human-readable summaries from long-form text using transformer-based architectures.  
**Techniques Used:**  
- **Models:** BART, T5, PEGASUS (HuggingFace Transformers)  
- **Preprocessing:** Tokenization, text cleaning, sequence truncation handling  
- **Fine-tuning:** Transfer learning on summarization datasets  
- **Evaluation:** ROUGE score for performance measurement  
**Results:** Produced high-quality summaries with strong semantic coherence and readability.

### **2️⃣ Resume Screening using NLP**
**Objective:** Build an AI-powered system to match resumes with job descriptions based on semantic similarity.  
**Techniques Used:**  
- **Preprocessing:** Lowercasing, stopword removal, lemmatization  
- **Embedding Model:** Sentence-BERT (all-MiniLM-L6-v2)  
- **Similarity Matching:** Cosine similarity for ranking resumes  
- **Optimization:** Batch encoding for large dataset efficiency  
**Results:** Automated ranking pipeline capable of accurately shortlisting resumes, significantly reducing manual review time.

### **3️⃣ Fake vs Real News Prediction**
**Objective:** Classify news articles as real or fake to combat misinformation.  
**Techniques Used:**  
- **Preprocessing:** Tokenization, stemming, lemmatization, TF-IDF vectorization  
- **Models:** Logistic Regression, Naïve Bayes, Random Forest  
- **Feature Engineering:** N-grams for contextual feature extraction  
- **Evaluation:** Accuracy, Precision, Recall, F1-Score  
**Results:** Built a robust classifier with strong performance across all metrics.

## 🛠️ Tech Stack
- **Languages:** Python  
- **Libraries & Frameworks:** `transformers`, `sentence-transformers`, `scikit-learn`, `numpy`, `pandas`, `matplotlib`, `seaborn`  
- **Environment:** Jupyter Notebook

## 📊 Key Skills Demonstrated
- Natural Language Processing (NLP)  
- Large Language Models (LLMs)  
- Semantic similarity & vector embeddings  
- Machine Learning model training & evaluation  
- Text preprocessing & feature engineering

## 📌 How to Run the Notebooks
1. Clone the Repository: `git clone https://github.com/Zain-ul-abdeen-773/Elvvo_NLP_Internship.git`  
2. Install Dependencies: `pip install -r requirements.txt`  
3. Run Jupyter Notebook: `jupyter notebook`  
4. Open the desired `.ipynb` file and execute the cells.

## 📄 Dataset Information
- **Abstractive Summarization:** Domain-specific summarization datasets (public & custom)  
- **Resume Screening:** Resume & job description text samples (anonymized)  
- **Fake News Detection:** Publicly available fake/real news datasets

## 🤝 Acknowledgments
Special thanks to **Elvvo** for providing mentorship, resources, and a collaborative environment to work on these projects.
