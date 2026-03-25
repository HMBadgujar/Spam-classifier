# 📩 SMS & Email Spam Classifier

An end-to-end Machine Learning web application that classifies messages and emails as either **Spam** or **Not Spam (Ham)**. Built with Python, this project utilizes Natural Language Processing (NLP) to understand text data and a machine learning model to make real-time predictions via an interactive web interface.

---

## 🎯 Key Functionalities

* **Real-Time Classification:** Users can paste any SMS or email text into the web interface and get an instant "Spam" or "Not Spam" prediction.
* **Robust Text Preprocessing:** Raw text is automatically cleaned in the background. The pipeline converts text to lowercase, tokenizes it, removes special characters, strips out stop words and punctuation, and applies stemming to reduce words to their root form.
* **High Precision Filtering:** The model is specifically optimized for high precision. In spam detection, minimizing False Positives (classifying a crucial email as spam) is heavily prioritized over general accuracy.
* **Web-Based Interface:** A clean, minimal, and fully responsive frontend built so anyone can interact with the model without touching the code.

---

## 🛠️ Tech Stack & Tools

**Core Language & Data Handling**
* **Python 3.x:** The core programming language.
* **Pandas & NumPy:** For data manipulation, cleaning, and structuring.

**Natural Language Processing (NLP)**
* **NLTK (Natural Language Toolkit):** Used for heavy-lifting text processing tasks, including tokenization, stop-word removal, and the `PorterStemmer` algorithm.

**Machine Learning**
* **Scikit-Learn:** Used for vectorization (`TfidfVectorizer`) and training the classification model. 
* **Algorithms Tested:** Evaluated Support Vector Machines (SVM), Random Forest, and Extra Trees, but ultimately selected **Multinomial Naive Bayes** for its superior precision on text data.

**Frontend & Deployment**
* **Streamlit:** Framework used to quickly build and deploy the interactive web application interface.
* **Heroku:** Cloud platform used for hosting the live application.

---

## 🧠 How the Pipeline Works

1. **Input:** The user inputs a raw text string.
2. **Transform:** The custom `transform_text()` function cleans the text (lowercasing, tokenization, removing alphanumerics, stop words, and stemming).
3. **Vectorize:** The cleaned text is passed through a pre-trained TF-IDF Vectorizer (capped at 3000 max features) to convert the words into numerical arrays.
4. **Predict:** The numerical vector is fed into the pre-trained Multinomial Naive Bayes model.
5. **Output:** The model outputs a `1` (Spam) or `0` (Not Spam), which the frontend translates into a user-friendly alert.

---

## 💻 Local Installation & Setup

Want to run this project on your local machine? Follow these steps:

**1. Clone the repository**
`git clone https://github.com/yourusername/your-repo-name.git`
`cd your-repo-name`

**2. Create a virtual environment (optional but recommended)**
`python -m venv venv`
`source venv/bin/activate` *(On Windows use `venv\Scripts\activate`)*

**3. Install dependencies**
`pip install -r requirements.txt`

**4. Download NLTK data**
*Note: You may need to run this briefly in a Python shell to download the required NLTK packages.*
`import nltk`
`nltk.download('punkt')`
`nltk.download('stopwords')`

**5. Run the Streamlit app**
`streamlit run app.py`
