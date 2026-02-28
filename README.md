# 📰 News Article Summarizer

An end-to-end **NLP project** that fetches any news article from a URL and generates a concise, intelligent summary using Natural Language Processing techniques.

This project follows a structured NLP pipeline including article extraction, text preprocessing, word frequency analysis, sentence scoring, and deployment using Streamlit.

---

## Problem Statement

The objective of this project is to build a text summarization system that condenses long news articles into key sentences — saving reading time while preserving the most important information.

The system provides:

- **Extractive Summary** — Top-ranked sentences from the article
- **Key Entities** — Named persons, organizations, locations, and events
- **Article Statistics** — Word count, sentence count, and compression ratio

---

## Dataset / Input

The system accepts any publicly accessible news article URL and extracts:

- Article Title
- Authors
- Publish Date
- Full Article Text

### Supported Sources (Examples)

- TechCrunch
- Times of India
- India Today
- The Verge
- And many more open-access news sites

> ⚠️ Some sites like Reuters block automated access (401 Forbidden). This is a site-level restriction, not a bug.

---

## NLP Pipeline

The project follows a structured text processing workflow:

### 1. Article Extraction

- Downloads and parses the article using `newspaper3k`
- Extracts title, authors, publish date, and body text

---

### 2. Text Preprocessing

- Tokenized using `spaCy`
- Removed stopwords using `spaCy`'s built-in English stop word list
- Removed punctuation characters

---

### 3. Word Frequency Analysis

- Counts frequency of every meaningful word
- Normalizes frequencies to a 0–1 scale (dividing by max frequency)

---

### 4. Sentence Scoring

- Each sentence is scored by summing the normalized frequencies of its words
- Higher scores indicate more information-dense sentences

---

### 5. Summary Generation

- Top N sentences selected by score
- Re-ordered to preserve original article flow
- N is user-controlled (2 to 10 sentences)

---

### 6. Keyword / Entity Extraction

- Uses `spaCy` Named Entity Recognition (NER)
- Extracts entities of types: `PERSON`, `ORG`, `GPE`, `EVENT`, `PRODUCT`

---

##  Output Metrics

The app displays:

- Total Word Count
- Total Sentence Count
- Summary Length (sentences chosen)
- Reduction Percentage (how much the article was compressed)

---

##  Deployment

The summarizer is deployed using **Streamlit**.

The web application allows users to:

- Paste any news article URL
- Select number of summary sentences via a slider
- View the generated summary instantly
- Explore extracted key entities
- See article metadata (title, authors, publish date)

---

##  Run Locally
```bash
pip install -r Requirements.txt
python -m spacy download en_core_web_sm
streamlit run app.py
```

---

##  CLI Mode

You can also run the summarizer directly from the terminal:
```bash
python news_summarizer.py
```

---

##  Project Structure
```
news-article-summarizer/
│
├── app.py                  # Streamlit web application
├── news_summarizer.py      # Core NLP summarization logic
├── log_code.py             # Logger utility
├── Requirements.txt        # Python dependencies
├── app_streamlit.log       # Streamlit session logs
├── news_summarizer.log     # Summarizer execution logs
└── README.md
```

---

##  Tech Stack

- Python
- newspaper3k
- spaCy
- NLTK
- Streamlit

---

##  Requirements
```
nltk==3.8.1
newspaper3k==0.2.8
spacy==3.7.4
lxml==4.9.3
lxml_html_clean
Pillow==10.2.0
requests==2.31.0
streamlit
```

---

## Analytical Impact

- Demonstrates end-to-end NLP extractive summarization pipeline
- Implements TF-based sentence ranking without external APIs
- Applies spaCy NER for intelligent keyword extraction
- Deploys NLP model using Streamlit with real-time logging

---

## Author

**Hema Malini Gangumalla**  
Aspiring Data Scientist  
📧 hemamalinig07@gmail.com

---

## License

MIT License
