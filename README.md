# Women's Clothing Reviews Analysis & Data Preparation

## 🚀 Live Dashboard
Explore the interactive Streamlit application:

[**Open Women's Clothing Reviews Dashboard**](https://finalprojectde-ppd6482kcgpvckbx5issww.streamlit.app/)

## 📌 Project Overview
This project focuses on preparing, analyzing, and visualizing women's clothing customer review data using Python and Streamlit.

The project demonstrates how raw e-commerce review data can be explored, cleaned, transformed, and analyzed to extract meaningful insights about customer satisfaction, product ratings, and recommendations.

It combines Data Engineering concepts with Natural Language Processing (NLP) to understand customer feedback and identify common patterns in reviews.

## 🎯 Project Objectives
- Explore and understand the dataset using Pandas.
- Identify and handle missing values and duplicate records.
- Apply data cleaning and preprocessing techniques.
- Perform categorical encoding and numerical scaling.
- Apply NLP preprocessing and text analysis.
- Create meaningful visualizations and extract insights.
- Build an interactive dashboard using Streamlit.
- Implement Python logging to monitor preprocessing operations.

## 📂 Dataset Description
The project uses the **Women's Clothing E-Commerce Reviews** dataset.

The dataset contains customer reviews and product-related information, including:

- Customer age
- Product ID
- Review title and review text
- Product rating
- Recommendation indicator
- Positive feedback count
- Product department and category

The dataset is used to analyze customer opinions and understand factors related to satisfaction and dissatisfaction.

**Dataset Source:** [Kaggle – Women's Clothing E-Commerce Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)

## 🧹 Data Cleaning & Validation
The data cleaning stage includes:

- Identifying and handling missing values.
- Detecting and removing duplicate records.
- Checking data consistency and quality.
- Handling missing categorical values.
- Validating the dataset after cleaning.

## ⚙️ Data Preprocessing & Feature Engineering
The preprocessing stage includes:

- One-Hot Encoding for categorical features.
- Min-Max Scaling for numerical features.
- Text preprocessing for customer reviews.
- Stopword removal while preserving important negation words such as "not", "no", and "nor".
- Applying reusable preprocessing functions.

## 💬 NLP Analysis
Natural Language Processing techniques are used to analyze customer reviews, including:

- Text cleaning and preprocessing.
- Word frequency analysis.
- Positive and negative review exploration based on ratings.
- Review length analysis.
- Most frequent words by rating.

## 📊 Streamlit Dashboard
The interactive dashboard includes four main sections:

1. **Overview:** Key performance indicators, rating distribution, recommendation analysis, and department ratings.
2. **Customer Reviews:** Search and filter customer reviews by rating and department.
3. **NLP Analysis:** Explore review sentiment groups, frequent words, and review length.
4. **Insights:** Present key findings and data quality information.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Streamlit
- Matplotlib / Seaborn (if used in the notebook)
- GitHub
- Google Colab

## 📁 Project Structure

```text
Final_projectDE/
│
├── app.py
├── Womens_Clothing_Project.py
├── cleaned_dataset.csv
├── project10.log
├── requirements.txt
└── README.md
```

## ▶️ How to Run the Project Locally

1. Clone the repository:

```bash
git clone https://github.com/NoorAlwedyan/Final_projectDE.git
```

2. Navigate to the project directory:

```bash
cd Final_projectDE
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

## 📌 Conclusion
This project demonstrates a complete data preparation and visualization workflow, from exploring and cleaning raw data to preprocessing customer reviews and presenting useful insights through an interactive Streamlit application.

It highlights how data engineering and NLP techniques can help transform unstructured customer feedback into meaningful information that supports better understanding of customer satisfaction and product performance.
