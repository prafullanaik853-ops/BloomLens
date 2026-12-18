# BloomLens

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prafullanaik853-ops/BloomLens/blob/main/BloomLens.ipynb)

BloomLens is a machine learning web tool that predicts the Bloom's taxonomy level of an examination question, with a confidence score for each of the six levels. When the user picks a target level, it rewrites the question for that level and checks the result by classifying it again.

## Live demo

**Try it here:** [https://huggingface.co/spaces/paceminiproject/bloom-taxonomy-tool](https://huggingface.co/spaces/paceminiproject/bloom-taxonomy-tool)

## Features

- **Single question tab:** Predict the Bloom's level with confidence for all six levels, rewrite the question to a chosen target level, and verify the rewritten question.
- **Question paper tab:** Paste a full paper (one question per line) to see the level and confidence of every question in a table, along with a pie chart of the overall distribution.

## How it works

1. **Classifier:** TF-IDF models (Logistic Regression, SVM, Random Forest) are compared with a fine-tuned DistilBERT model, and the best one is saved.
2. **Rewriting module:** Removes the leading verb phrase to find the topic, then places it in a template for the target level. FLAN-T5 smooths the wording.
3. **Verification:** The rewritten question is classified again to confirm it matches the target level.
4. **Question paper analyzer:** Classifies every question in a paper and computes the level distribution.
5. **Gradio interface:** A browser page with a Single question tab and a Question paper tab.

## Screenshots

| Single question: prediction | Rewriting and verification |
|---|---|
| ![Prediction](images/prediction.png) | ![Rewriting](images/rewriting.png) |

| Question paper: table of levels | Level distribution |
|---|---|
| ![Table](images/paper-table.png) | ![Pie chart](images/pie-chart.png) |

## Tech stack

Python, pandas, NumPy, scikit-learn, NLTK, Hugging Face Transformers (DistilBERT, FLAN-T5), Matplotlib, Gradio, Google Colab

## How to run

1. Click the **Open In Colab** badge above, or open `BloomLens.ipynb` in Google Colab.
2. Run all cells (**Runtime**, then **Run all**).
3. Open the Gradio link printed by the last cell.

## Dataset

A public Bloom's-labeled question dataset from Kaggle: <https://www.kaggle.com/datasets/vijaydevane/blooms-taxonomy-dataset>

## Limitations

- The tool is only as good as the public dataset it learned from, in size, balance and labeling.
- Questions with no clear Bloom's verb or very little context may get low confidence or a nearby level.
- Rewriting depends on templates, so long multi-part questions may need a teacher's review.
- It works only for English questions and does not use course outcomes or subject knowledge.

## Project

Mini project, Department of CSE, PACE, 2026-2027.

