# Sentiment Analysis for Customer Feedback (Airline Industry)

## Overview
This project implements a reproducible Natural Language Processing (NLP) sentiment classification pipeline on the **Twitter US Airline Sentiment** dataset (`crowdflower/twitter-airline-sentiment`) to categorize customer feedback into **positive**, **neutral**, and **negative** sentiments.

## Project Structure
- `customer_feedback_sentiment_analysis.ipynb`: End-to-end pipeline covering data loading, text preprocessing (cleaning, tokenization, negation-aware stop-word removal, lemmatization), bigram TF-IDF feature extraction, 5-fold stratified hyperparameter tuning , holdout evaluation, top sentiment term inspection, and plot generation.
- `outputs/sentiment_evaluation.png`: Generated comparison chart and confusion matrix after running the script.
- `outputs/confusion_matrices_all.png`: Generated grid of confusion matrices for all evaluated models.
- `outputs/optimization_curves.png`: Generated plots showing the optimization convergence for gradient-based methods.
- `README.md`: Setup, execution, and reproduction instructions.

## Setup & Reproduction
1. **Download the Dataset:**
   - Visit [Twitter US Airline Sentiment on Kaggle](https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment).
   - Download `Tweets.csv` and place it in the parent project folder (or set `TWEETS_CSV_PATH=data/Tweets.csv`).

2. **Create a Virtual Environment & Install Dependencies:**
3. **Run the Jupyter Notebook:**
   Click to open `customer_feedback_sentiment_analysis.ipynb` in Jupyter Notebook or Jupyter Lab, and execute the cells sequentially to reproduce the results.