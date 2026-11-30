# Sentiment Analysis of Product Reviews

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logoColor=white&logo=python)](https://www.python.org/)

A rule-based sentiment analysis pipeline that classifies Amazon product reviews (Cell Phones & Accessories category) as **Positive**, **Negative**, or **Neutral**, using word-frequency weighting instead of a trained ML model.

## How It Works

Rather than training a classifier, the script derives sentiment-bearing phrases directly from the labeled ratings in the dataset, then scores new text against that learned vocabulary.

```mermaid
flowchart TD
    A[Raw reviews<br/>Cell_Phones_and_Accessories_5.json] --> B[Extract reviewText + rating]
    B --> C[Clean text<br/>lowercase, strip punctuation/digits,<br/>remove stopwords & accessory terms]
    C --> D[Split by rating<br/>rating > 3 → positive · rating < 3 → negative]
    D --> E[Count word frequencies<br/>per sentiment class]
    E --> F[Remove words common to both<br/>→ neutral phrases, weight 0]
    F --> G[Weight remaining phrases<br/>+freq/max → positive · -freq/max → negative]
    G --> H[Score each review<br/>sum of matched phrase weights]
    H --> I{Score ≥ 3 → Positive<br/>Score ≤ -3 → Negative<br/>else → Neutral}
    I --> J[review_sentiments.txt]
```

## Features

- **Data preprocessing** — extracts `reviewText` and `rating` from the raw JSON, strips punctuation, digits, stopwords, and accessory-specific noise terms (e.g. "iphone 4s", "usb cable").
- **Thematic analysis** — buckets reviews into positive/negative groups by star rating and computes per-word frequency counts for each.
- **Weighted phrase model** — turns frequency counts into a signed weight per phrase (positive weight for phrases skewed toward positive reviews, negative weight for the reverse, zero for phrases common to both).
- **Rule-based scoring** — sums matched phrase weights for a given review text and buckets the result into Positive / Negative / Neutral using fixed thresholds (±3).
- **File output** — writes every review alongside its computed sentiment and score to `review_sentiments.txt`.

## Tech Stack

- Python 3 (standard library only: `json`, `string`, `re`)

## Installation

```bash
git clone https://github.com/AlizaSaadi/SentimentAnalysis.git
cd SentimentAnalysis
```

No external dependencies — only the standard library is used.

You'll also need:
1. The dataset: `Cell_Phones_and_Accessories_5.json` (Amazon reviews, 5-core subset) placed in the repo root.
2. A stopwords file named `NLTK's list of english stopwords` (one word per line) in the repo root — this is read as a plain text file, not via the `nltk` package.

## Usage

```bash
python sentiment_analysis_code.py
```

This reads the dataset, builds the weighted phrase model, classifies every review, and writes the results to `review_sentiments.txt` in the format:

```
Review: <original review text>
Sentiment: ('Positive' | 'Negative' | 'Neutral', <score>)
```

## Project Structure

```
SentimentAnalysis/
├── sentiment_analysis_code.py   # end-to-end preprocessing + rule-based classifier
└── README.md
```
