# FAQ Chatbot

A production-ready FAQ chatbot built with Python, NLTK, and Scikit-learn. Matches user questions against a FAQ database using TF-IDF vectorization and cosine similarity, with a Flask-powered web UI.

Built as part of my internship at **CodeAlpha**.

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.x-black?style=flat-square&logo=flask)
![NLTK](https://img.shields.io/badge/NLTK-3.x-green?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange?style=flat-square&logo=scikit-learn)
![Accuracy](https://img.shields.io/badge/Accuracy-89.5%25-brightgreen?style=flat-square)

---

## Screenshots

> Home screen with suggestion chips

![Home Screen](screenshots/home.jpeg)

> Chatbot answering a question with category badge and confidence score

![Chat in Action](screenshots/chat.jpeg)

---

## Features

- NLP preprocessing pipeline (tokenization, lemmatization, stop-word removal)
- TF-IDF vectorization with cosine similarity matching
- Synonym expansion layer for informal and indirect phrasings
- 20 FAQ entries across 6 categories (Account, Billing, Technical, Privacy, Features, Support)
- 89.5% accuracy across 38 paraphrased test cases
- Edge case handling for empty input, gibberish, and off-topic queries
- Debug mode to inspect similarity scores live
- REST API endpoint (`/ask`) for easy integration
- Clean web UI with typing indicator, category badges, and suggested questions
- CLI mode for terminal usage

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.9+ |
| NLP | NLTK (tokenization, lemmatization, stopwords) |
| ML / Similarity | Scikit-learn (TF-IDF, cosine similarity) |
| Web Server | Flask |
| Frontend | HTML, CSS, JavaScript |
| Data | JSON |

---

## Project Structure

```
faq-chatbot/
├── faq_engine.py        # Core NLP engine (preprocessing + matching)
├── chatbot_cli.py       # Command-line interface
├── app.py               # Flask web server + UI
├── test_chatbot.py      # Automated accuracy test suite
├── faq_data.json        # FAQ dataset (20 entries, 6 categories)
└── README.md
```

---

## How It Works

```
User Query
    │
    ▼
Synonym Expansion        (informal phrasings → canonical keywords)
    │
    ▼
Preprocessing Pipeline   (lowercase → strip punctuation → tokenize → remove stopwords → lemmatize)
    │
    ▼
TF-IDF Vectorization     (query vector built against indexed FAQ corpus)
    │
    ▼
Cosine Similarity        (scored against all 20 FAQ entries)
    │
    ▼
Threshold Check          (score ≥ 0.15 → return answer, else fallback)
    │
    ▼
Response
```

---

## Getting Started

### Prerequisites

- Python 3.9 or higher
- pip

### Installation

```bash
# 1. Clone the repo
git clone git clone https://github.com/dakshh17/CodeAlpha_faq-chatbot.git
cd faq-chatbot

# 2. Install dependencies
pip install flask nltk scikit-learn

# 3. Download NLTK data (run once)
python -c "import nltk; nltk.download('punkt_tab'); nltk.download('stopwords'); nltk.download('wordnet')"
```

### Run the Web UI

```bash
python app.py
```

Open `http://localhost:5000` in your browser.

### Run the CLI

```bash
python chatbot_cli.py
```

Type questions directly in the terminal. Type `debug` to toggle similarity scores, `quit` to exit.

### Run the Test Suite

```bash
python test_chatbot.py
```

Outputs accuracy across 38 paraphrased test cases and 4 edge cases.

---

## API Reference

### POST `/ask`

Send a question and receive the best matching FAQ answer.

**Request:**
```json
{
  "question": "How do I reset my password?"
}
```

**Response:**
```json
{
  "matched": true,
  "answer": "To reset your password, click 'Forgot Password' on the login page...",
  "question": "How do I reset my password?",
  "category": "Account",
  "confidence": 0.389,
  "all_scores": [
    ["How do I reset my password?", 0.389],
    ["How do I change my email address?", 0.148]
  ]
}
```

### GET `/health`

```json
{
  "status": "ok",
  "faqs": 20
}
```

---

## Accuracy Results

| Metric | Score |
|---|---|
| Match accuracy (38 test cases) | 89.5% (34/38) |
| Edge cases handled | 4/4 |
| Similarity threshold | 0.15 |

Categories tested: password reset, account creation/deletion, billing, payments, refunds, browser support, bug reporting, data backup, privacy, export, offline usage, mobile app, support contact, multilingual support.

---

## Adding Your Own FAQs

Edit `faq_data.json` and add entries following this structure:

```json
{
  "id": 21,
  "category": "YourCategory",
  "question": "Your question here?",
  "answer": "Your detailed answer here."
}
```

The engine rebuilds its TF-IDF index automatically on next startup. No code changes needed.

---

## Deployment

### Render.com (free)

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) and create a new Web Service
3. Connect your GitHub repo
4. Set build command:
   ```
   pip install -r requirements.txt && python -c "import nltk; nltk.download('punkt_tab'); nltk.download('stopwords'); nltk.download('wordnet')"
   ```
5. Set start command:
   ```
   gunicorn -w 2 -b 0.0.0.0:$PORT app:app
   ```

Create `requirements.txt`:
```
flask
gunicorn
nltk
scikit-learn
```

### Local Production (Gunicorn)

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

---

## Internship

This project was built during my internship at **CodeAlpha** as part of a hands-on AI/ML development track.

---

## License

MIT License. See [LICENSE](LICENSE) for details.
"# CodeAlpha_faq-chatbot" 
"# CodeAlpha_faq-chatbot" 
