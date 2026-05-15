# 🎬 IMDB Movie Review Sentiment Analysis using Naive Bayes

## 📌 Project Overview

This project is a **Natural Language Processing (NLP)** based Machine Learning project that predicts whether a movie review is **Positive 😊** or **Negative 😞** using the **Naive Bayes Algorithm**.

The dataset used in this project is the famous **IMDB Movie Reviews Dataset**. The reviews are cleaned and preprocessed before training the model.

---

# 🚀 Features

* Text Cleaning & Preprocessing
* Stopwords Removal
* Stemming using Porter Stemmer
* Label Encoding
* TF-IDF / Text Vectorization
* Sentiment Prediction
* Naive Bayes Classification
* Accuracy Evaluation

---

# 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* NLTK
* Scikit-learn
* Regular Expressions (re)
* Jupyter Notebook

---

# 📂 Dataset

Dataset Used: **IMDB Movie Review Dataset**

The dataset contains:

* Movie Reviews
* Sentiment Labels (Positive / Negative)

---

# ⚙️ Project Workflow

## 1️⃣ Import Dataset

The IMDB dataset is loaded using Pandas.

## 2️⃣ Data Cleaning

Reviews are cleaned by:

* Removing HTML tags
* Removing URLs
* Removing punctuation
* Converting text to lowercase

## 3️⃣ Stopwords Removal

Common English stopwords are removed while keeping important words like:

* not
* no
* never
* but
* however

## 4️⃣ Stemming

Words are converted into their root form using **Porter Stemmer**.

Example:

* liked → like
* playing → play

## 5️⃣ Encoding Labels

Positive and negative labels are converted into numerical values.

## 6️⃣ Text Vectorization

Text data is converted into numerical vectors for machine learning.

## 7️⃣ Model Training

The Naive Bayes Algorithm is trained on the processed dataset.

## 8️⃣ Prediction & Evaluation

The model predicts sentiment and evaluates performance using accuracy score.

---

# 📊 Machine Learning Algorithm Used

## 🔹 Naive Bayes Classifier

Naive Bayes is a probabilistic machine learning algorithm mainly used for:

* Text Classification
* Spam Detection
* Sentiment Analysis

It works very efficiently with NLP tasks.

---

# 📈 Project Output

The model can classify movie reviews as:

✅ Positive Review

❌ Negative Review

---

# ▶️ How to Run the Project

## Step 1

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

## Step 2

Install required libraries:

```bash
pip install pandas numpy nltk scikit-learn
```

## Step 3

Open the Jupyter Notebook:

```bash
jupyter notebook
```

## Step 4

Run all cells.

---

# 📚 Learning Outcomes

Through this project, I learned:

* NLP preprocessing techniques
* Text cleaning methods
* Stopwords handling
* Stemming
* Sentiment analysis
* Naive Bayes Algorithm
* Machine Learning workflow

---

# 🤝 Contribution

Contributions are welcome.

If you want to improve this project, feel free to fork the repository and submit a pull request.

---

# 📄 License

This project is open-source and available under the MIT License.

---

# 👨‍💻 Author

** Krishna Great**

Made with ❤️ using Python and Machine Learning.
