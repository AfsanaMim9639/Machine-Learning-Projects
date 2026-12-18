
# 📰 Fake News Classification Using Machine Learning

A machine learning project that classifies news articles as **fake** or **genuine** using NLP-based text preprocessing, TF-IDF feature extraction, and classical ML classifiers.

---

## 📊 Project Overview

The spread of misinformation is a growing problem. This project builds and compares multiple machine learning models to automatically detect fake news from article text, using the **WELFake dataset** (72,134 news articles).

### ✨ Key Highlights

- 🧹 Complete NLP preprocessing pipeline (punctuation removal, stopword removal, lemmatization)
- 🔢 TF-IDF vectorization with 363,127 features
- 🤖 Three models trained and benchmarked: Multinomial NB, Bernoulli NB, Logistic Regression
- 📈 Evaluation with accuracy, confusion matrix, classification report and ROC curves
- ☁️ Word cloud visualization for fake vs. genuine news
- 💾 Trained model saved with Pickle for deployment
- 🔮 Custom text prediction on unseen news input

---

## 📁 Dataset

| Property | Details |
|----------|---------|
| **Name** | WELFake Dataset |
| **Total Articles** | 72,134 |
| **Columns** | `title`, `text`, `label` |
| **Target** | `label` (binary: fake / genuine) |
| **Missing Values** | 558 in `title`, 39 in `text` (filled with blank) |

---

## 🛠️ Technology Stack

**Language:** Python

**Libraries:** Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn, Plotly, WordCloud, scikit-plot

**Environment:** Jupyter Notebook

---

## ⚙️ Methodology

```
Data Loading → Cleaning → EDA → Text Preprocessing → TF-IDF → Train/Test Split → Model Training → Evaluation → Prediction → Model Saving
```

1. **Data Cleaning** – Dropped unused index column and handled missing values
2. **Exploratory Data Analysis** – Class distribution (donut chart) and word clouds for both classes
3. **Text Preprocessing** – Punctuation removal, English stopword removal, WordNet lemmatization
4. **Feature Extraction** – TF-IDF Vectorizer (363,127 features)
5. **Train/Test Split** – 70% training / 30% testing (`random_state=42`)
6. **Model Training** – Multinomial Naive Bayes, Bernoulli Naive Bayes, Logistic Regression
7. **Evaluation** – Accuracy, confusion matrix, precision, recall, F1-score, ROC curve
8. **Deployment Prep** – Best model saved as `logistic_regression_model.pkl`

---

## 🏆 Results

| Model | Accuracy |
|-------|:--------:|
| Multinomial Naive Bayes | 87.67% |
| Bernoulli Naive Bayes | 85.48% |
| **Logistic Regression** ⭐ | **95.03%** |

### Logistic Regression – Confusion Matrix

|  | Predicted 0 | Predicted 1 |
|--|:-----------:|:-----------:|
| **Actual 0** | 9,956 | 657 |
| **Actual 1** | 418 | 10,610 |

✅ **Logistic Regression** performed best and was selected as the final model.

---

## 🚀 Setup & Installation

### Prerequisites

- Python 3.8+
- Jupyter Notebook

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/AfsanaMim9639/<your-repo-name>.git

# 2. Navigate to the project directory
cd <your-repo-name>

# 3. Install dependencies
pip install pandas numpy scikit-learn nltk matplotlib seaborn plotly wordcloud scikit-plot

# 4. Download NLTK data
python -c "import nltk; nltk.download('stopwords'); nltk.download('wordnet')"

# 5. Add the dataset (WELFake_Dataset.csv) to the project folder

# 6. Launch the notebook
jupyter notebook Fake_News_Classification_Using_ML.ipynb
```

---

## 🔮 Predict on Custom Text

```python
random_text = input()

preprocessed_text = preprocess_text(random_text)
lemmatized_text = lemmatize_text(preprocessed_text)
text_vector = vectorizer.transform([lemmatized_text])

for model in models:
    print(type(model).__name__, model.predict(text_vector))
```

---

## 📂 Project Structure

```
├── Fake_News_Classification_Using_ML.ipynb
├── WELFake_Dataset.csv
├── logistic_regression_model.pkl
└── README.md
```

---

## 🔭 Future Improvements

- Experiment with SVM, Random Forest and XGBoost
- Apply deep learning models (LSTM, BERT) for better contextual understanding
- Deploy as a web app using Flask / Streamlit
- Add cross-validation and hyperparameter tuning

---

## 👩‍💻 Developer

**Afsana Mim**

[![GitHub](https://img.shields.io/badge/GitHub-AfsanaMim9639-black?style=for-the-badge&logo=github)](https://github.com/AfsanaMim9639)

---

## 🙏 Acknowledgments

- WELFake Dataset
- [Scikit-learn](https://scikit-learn.org/)
- [NLTK](https://www.nltk.org/)
