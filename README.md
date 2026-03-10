# NPS – Comment Analysis

Project for analyzing **NPS comments** using **Natural Language Processing (NLP)** techniques in Portuguese.
The goal is to clean and normalize the text and identify **relevant terms** in comments from **promoters, detractors, and neutral respondents**.

## Technologies

- Python
- pandas
- nltk
- spaCy
- scikit-learn
- matplotlib

## Process Steps

### 1. Data Loading

Comments are loaded from an Excel spreadsheet containing NPS responses.

### 2. Preprocessing

The text goes through a cleaning process:

- removal of rows without comments
- text normalization (single case)
- emoji removal
- punctuation removal
- tokenization

### 3. Stopword Removal

Uses the **Portuguese stopword list from NLTK**, removing common words that do not add meaningful information to the analysis.
Some words are intentionally kept (e.g., “não”, “tem”, “teve”) because they are important for context.

### 4. Lemmatization

Applies **lemmatization using spaCy**, converting words to their base form to standardize the analysis.

Example:

```
atendimentos → atendimento
demorando → demorar
```

### 5. Analysis

#### Word Clouds by NPS Classification

For each NPS group:

- Promoter
- Neutral
- Detractor

A **word cloud based on word frequency** is generated to highlight the most common terms in each category.

#### TF-IDF with Bigrams

The project also applies **TF-IDF with bigrams (two-word expressions)** to identify **relevant phrases**, such as:

- “tempo espera”
- “bom atendimento”
- “demora consulta”

This helps identify **recurring themes in the comments**.

## Outputs

The project generates:

- **word cloud visualizations** for each NPS group
- charts showing the **top relevant bigrams**
- tables with **terms ranked by TF-IDF score**

## Installation

Install the required dependencies:

```bash
pip install pandas nltk spacy scikit-learn matplotlib
```

Download the spaCy Portuguese model:

```bash
python -m spacy download pt_core_news_sm
```

Download the NLTK stopwords dataset:

```python
import nltk
nltk.download('stopwords')
```

## Objective

Help with the **qualitative interpretation of NPS comments**, making it easier to identify:

- positive aspects mentioned by promoters
- issues reported by detractors
- recurring topics in customer feedback.
