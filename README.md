# ✈️ Travel App Review Analysis

### *Uncovering User Complaints from Traveloka & Tiket using NLP*

---

## 🧠 Overview

This project analyzes **negative user reviews** from travel & accommodation apps to uncover the most common user complaints.

Using **Natural Language Processing (NLP)** and **topic modeling**, I transformed thousands of messy reviews into clear, actionable insights.

---

## 🎯 Objectives

* Identify **key pain points** experienced by users
* Compare complaint patterns between platforms
* Demonstrate an **end-to-end NLP pipeline**

---

## 📦 Dataset

Kaggle datasets:

* [Traveloka](https://www.kaggle.com/datasets/mgustiansyah/traveloka-id-application-rating-and-review-dataset)
* [Tiket](https://www.kaggle.com/datasets/sasyablossom/tiket-com-app-sentiment-analysis-reviews)

---

## ⚙️ Tech Stack

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Sastrawi

---

## 🔄 Pipeline

```text
Raw Reviews → Cleaning → Text Processing → Vectorization → LDA → Visualization → Insights
```

---

## 🧹 1. Data Cleaning

> Preparing raw data for analysis

* Removed irrelevant columns
* Handled missing values
* Filtered only **negative reviews**
* Standardized column names
* Merged datasets with `source` label

---

## ⚙️ 2. Data Processing

> Turning messy text into usable input

* Lowercasing
* Removing links, symbols, and noise
* Reducing repeated characters (e.g. *“lamaaaa” → “lamaa”*)
* Removing emojis
* Stopword removal (default + custom: *aja, nya, kok, dll*)
* Filtering short/low-quality reviews

> ⚠️ Stemming was skipped due to performance constraints (~30k rows)

---

## 🤖 3. Topic Modeling (LDA)

> Automatically discovering complaint patterns

Used **Latent Dirichlet Allocation (LDA)** to group reviews into topics based on word patterns.

👉 Instead of reading thousands of reviews manually, LDA clusters similar complaints together.

---

## 🔢 4. Feature Engineering

> Converting text into numbers

I tested two approaches:

* TF-IDF → less interpretable topics
* CountVectorizer → clearer, more meaningful topics ✅

> 🔥 **Final choice:** CountVectorizer + LDA (`lda2`)

---

## 📊 5. Results & Insights

### 🧾 Key Complaint Categories

* Refund delays
* Payment & PayLater issues
* Customer service problems
* Booking/reservation issues
* Pricing complaints

---

### 📈 Visualization

* Bar chart → overall complaint distribution
* Comparison chart → Traveloka vs Tiket

👉 Makes patterns easier to understand and compare across platforms

---

## 🔍 Key Findings

* **Refund delays** are a major issue across users
* **Payment & PayLater** problems are frequently reported
* **Customer service responsiveness** needs improvement
* **Pricing complaints** are consistent across both platforms

---

## 🚀 Final Thoughts

This project demonstrates a complete NLP workflow:

```text
Data → Processing → Modeling → Visualization → Insight
```

More importantly, it shows how unstructured user feedback can be transformed into **meaningful, decision-ready insights**.

---

## ⭐ Highlights

* End-to-end NLP pipeline
* Real-world dataset
* Model comparison (TF-IDF vs Count)
* Business-oriented insights

---

## 📬 Contact

If you have feedback or ideas, feel free to reach out or open an issue!
