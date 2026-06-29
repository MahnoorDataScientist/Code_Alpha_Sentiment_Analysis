# Code_Alpha_Sentiment_Analysis

## Project Overview

This repository contains my **Task 4: Sentiment Analysis** completed as part of the **CodeAlpha Data Analytics Internship**.

The project builds a machine learning model to classify movie reviews as **positive or negative** using the NLTK Movie Reviews dataset. It uses **TF-IDF vectorization** and a **Logistic Regression model** to perform sentiment classification.

---

## Repository Structure

```text id="r4k2lm"
Code_Alpha_Sentiment_Analysis/
│
├── CodeAlphaTask4(Sentiment).ipynb   # Jupyter Notebook containing full project
├── task4_sentiment_output.png        # Generated visualization output
└── README.md                         # Project documentation
```

---

## Dataset

* **Dataset:** NLTK Movie Reviews Corpus
* **Source:** Built-in dataset from NLTK
* **Classes:**

  * Positive reviews (1)
  * Negative reviews (0)

---

## 🛠️ Technologies Used

* Python
* NLTK
* Pandas / NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## Workflow

### 1. Data Preprocessing

* Lowercasing text
* Removing non-alphabetic words
* Removing stopwords
* Lemmatization using WordNet

### 2. Feature Extraction

* TF-IDF Vectorization
* Unigrams + Bigrams (`ngram_range=(1,2)`)

### 3. Model Training

* Logistic Regression classifier
* Train-test split (80/20)

### 4. Evaluation

* Accuracy score
* Classification report
* Confusion matrix

### 5. Custom Predictions

* Tested model on custom user-written reviews
* Output includes sentiment + confidence score

---

## Visualizations Included

1. Class distribution (Positive vs Negative reviews)
2. Confusion matrix of predictions
3. Top predictive words (positive & negative sentiment indicators)

---

## How to Run

### 1. Clone the repository

```bash id="a1b2c3"
git clone https://github.com/MahnoorDataScientist/Code_Alpha_Sentiment_Analysis.git
```

### 2. Open project folder

```bash
cd Code_Alpha_Sentiment_Analysis
```

### 3. Install dependencies

```bash id="d4e5f6"
pip install numpy matplotlib seaborn nltk scikit-learn
```

### 4. Run Jupyter Notebook

```bash id="g7h8i9"
jupyter notebook
```

### 5. Open and run:

```
CodeAlphaTask4(Sentiment).ipynb
```

---

## Output

After running the notebook, you will get:

* Model accuracy score
* Classification report
* Predictions on custom reviews
* Confusion matrix visualization
* Feature importance plot
* Saved image:

```
task4_sentiment_output.png
```

---

## Learning Outcomes

Through this project, I learned how to:

* Perform text preprocessing for NLP tasks
* Convert text into numerical features using TF-IDF
* Train a machine learning classifier (Logistic Regression)
* Evaluate model performance using multiple metrics
* Visualize classification results
* Analyze most important sentiment-indicating words

---

## Author

**Mahnoor Ramzan**

GitHub: https://github.com/MahnoorDataScientist

---

## If you found this project helpful, consider giving it a star on GitHub!
