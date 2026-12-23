
# CryptoWatch - Part 1: Python Foundations

## Project Overview

CryptoWatch is a Cryptocurrency Market Sentiment Tracker.

This part focuses on Python fundamentals and data structures.

## Technologies Used

- Python
- Google Colab
- Pandas

## Folder Structure

- data/ - Dataset files
- part1.ipynb - Python project notebook
- requirements.txt - Required packages
- README.md - Project documentation

## How to Run

1. Open the notebook in Google Colab.
2. Run all cells from top to bottom.
3. Make sure the dataset files are available in the data folder.

## Data Note

The project uses a synthetic dataset provided for the course.

## Conclusion

Part 1 demonstrates Python fundamentals, data cleaning,
data structures, loops, functions and sentiment analysis.


## Dataset Information

The project uses five synthetic CSV datasets:

- prices_daily.csv
- posts.csv
- sentiment_lexicon.csv
- modifiers.csv
- coins.csv

## Post Data Cleaning Results

| Description | Count |
|---|---:|
| Original posts | 33,904 |
| Exact duplicates removed | 501 |
| Posts after exact duplicate removal | 33,403 |
| Missing timestamps | 12 |
| Near duplicates removed | 977 |
| Final cleaned posts | 32,426 |

Near duplicates were identified using normalized text,
the same coin set, and a 15-minute time window.

## Sentiment Analysis

Sentiment labels are assigned using these thresholds:

- Score >= +1: Positive
- Score <= -1: Negative
- Otherwise: Neutral

The starter lexicon contained 67 entries.
Twelve additional crypto-related words and emojis were added.
The extended lexicon contains 79 entries.

### Lexicon Coverage

| Lexicon | Covered Posts | Coverage |
|---|---:|---:|
| Original | 15,166 | 46.77% |
| Extended | 17,817 | 54.95% |

Coverage improved by 8.18 percentage points.

### Sentiment Counts by Source

| Source | Positive | Negative | Neutral |
|---|---:|---:|---:|
| Twitter | 4,580 | 3,271 | 7,043 |
| Reddit | 1,579 | 1,776 | 3,842 |
| News | 1,084 | 1,137 | 2,094 |
| Telegram | 2,552 | 1,129 | 2,339 |

