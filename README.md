# Topic Modeling on News Articles

This project demonstrates topic modeling on BBC news articles using Python and popular machine learning libraries.

## Features

- Loads BBC news dataset using KaggleHub
- Text preprocessing with spaCy and NLTK
- Topic modeling using LDA (Latent Dirichlet Allocation) and NMF (Non-negative Matrix Factorization)
- Visualization of topics with pyLDAvis

## Requirements

- Python 3.8+
- Jupyter Notebook
- KaggleHub
- spaCy (`en_core_web_sm` model)
- NLTK (with `stopwords`)
- scikit-learn
- pyLDAvis

## Usage

1. Install dependencies:
    ```sh
    pip install kagglehub spacy nltk scikit-learn pyLDAvis
    python -m spacy download en_core_web_sm
    ```

2. Open `Topic Modeling on News Articles.ipynb` in Jupyter Notebook or VS Code.

3. Run all cells to:
    - Load and inspect the dataset
    - Preprocess text data
    - Apply LDA and NMF topic modeling
    - Visualize topics

## Dataset

- BBC News dataset from Kaggle: [gpreda/bbc-news](https://www.kaggle.com/datasets/gpreda/bbc-news)