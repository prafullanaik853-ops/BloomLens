# BloomLens

BloomLens is a machine learning web tool that predicts the Bloom's taxonomy level of an examination question, with a confidence score for each of the six levels. It can also rewrite a question to a target level and verify the result by classifying it again.

## Features
- Single question: predict the level, rewrite to a target level, and verify
- Question paper: classify every question and show a pie chart of the level distribution

## Tech stack
Python, scikit-learn (TF-IDF with Logistic Regression, SVM, Random Forest), DistilBERT, FLAN-T5, Gradio

## How to run
Open `bloom_taxonomy.ipynb` in Google Colab and run all cells. A Gradio link will appear at the end.

## Dataset
Public Bloom's-labelled dataset from Kaggle.
