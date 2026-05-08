# Kyzen MailShield - AI Spam Detection System

Kyzen MailShield is an advanced, AI-powered email spam classification system built with Python, Flask, HTML, CSS, JavaScript, and Machine Learning. It provides real-time detection of spam and malicious emails using Natural Language Processing (NLP).

## 🌟 Features

- **Real-Time Classification**: Predicts if an email is Spam or Safe instantly without page reloads.
- **AI Models**: Automatically selects the best performing model among Naive Bayes, Logistic Regression, and Random Forest using TF-IDF vectorization.
- **Modern UI/UX**: Features a beautiful glassmorphic, cyber-themed interface with dark/light mode toggle and smooth animations.
- **Smart Features**:
  - Voice Input (Web Speech API)
  - Drag-and-Drop file upload
  - Suspicious Keyword Highlighting
  - Spam Probability Meter
  - Local History & CSV Export
- **Analytics Dashboard**: Graphical statistics of total scans, spam count, and safe emails using Chart.js.

## 🛠️ Technology Stack

- **Backend**: Flask (Python)
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Machine Learning**: scikit-learn, pandas, numpy, nltk
- **Visualization**: Chart.js

## 🚀 Setup Instructions

Follow these steps to run the project locally.

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd Kyzen-MailShield
```

### 2. Install Dependencies
Make sure you have Python installed. Install the required packages using pip:
```bash
pip install -r requirements.txt
```

### 3. Train the Machine Learning Model
Before running the server, you need to train the models and generate the required pickle files. The script will automatically download the dataset.
```bash
python model_training.py
```
*Expected Output: Evaluation metrics for 3 models, and it will save `spam_model.pkl` and `vectorizer.pkl`.*

### 4. Start the Application
Run the Flask server:
```bash
python app.py
```
Open your browser and navigate to `http://127.0.0.1:5000`.

## 🧠 Machine Learning Pipeline

1. **Dataset**: Uses a standard SMS/Email Spam Collection dataset.
2. **Preprocessing**: 
   - Lowercasing, removing special characters/numbers.
   - Tokenization & Stopword removal (NLTK).
   - Lemmatization (NLTK WordNet).
3. **Feature Extraction**: TF-IDF Vectorizer with max 5000 features.
4. **Model Selection**: Evaluates Multinomial Naive Bayes, Logistic Regression, and Random Forest. Automatically selects the one with the highest accuracy.

## 📸 Screenshots
*(Add screenshots of your scanner UI, probability meter, and analytics dashboard here)*

## 🔮 Future Enhancements
- Integration with real email clients via IMAP/SMTP.
- Phishing link detection.
- Deep Learning (LSTM / BERT) implementation for better contextual understanding.

## 📄 License
This project is open-source and available under the MIT License.
