
# Text Classification Lab

## Project Overview
This project focuses on sentiment classification using the Rotten Tomatoes movie reviews dataset. It uses machine learning techniques to classify movie reviews as positive or negative.

## Dataset
The dataset is obtained from Hugging Face and contains movie reviews with two sentiment labels:
- 0: Negative
- 1: Positive

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Hugging Face Datasets
- Joblib
- Jupyter Notebook

## Project Features
- Dataset loading and exploration
- Displaying dataset records
- Text preprocessing and cleaning
- Class distribution visualization
- Bag of Words feature extraction
- TF-IDF feature extraction
- Multinomial Naive Bayes classification
- Model comparison
- Sentiment prediction
- Model saving and loading

## Model Performance

| Model | Accuracy |
|---|---:|
| BoW + MultinomialNB | 73.50% |
| TF-IDF + MultinomialNB | 73.17% |

The BoW + MultinomialNB model achieved the highest accuracy of 73.50%.

## Project Structure

text-classification-lab/
- data/
  - reviews_raw_backup.csv
  - reviews_raw.csv
  - reviews_clean.csv
- outputs/
  - class_balance.png
  - model_comparison.csv
  - predictions.csv
  - sentiment_model.joblib
- text_classification_lab.ipynb
- requirements.txt
- README.md
- .gitignore

## Installation

1. Clone the repository.
2. Create a virtual environment.
3. Install the required libraries.

pip install -r requirements.txt

## Run the Project

Open the Jupyter Notebook:

text_classification_lab.ipynb

Run the notebook cells in order to explore the dataset, preprocess reviews, train models, and perform sentiment predictions.

## Saved Model

The trained model is saved at:

outputs/sentiment_model.joblib

The saved file contains the trained vectorizer and classification model.
