Emotion-Classification-and-Sentiment-Analysis

Text-Based Emotion Classification and Sentiment Analysis

A machine-learning and Natural Language Processing (NLP) project that analyzes text to identify emotions and sentiment.

---
 Project Overview

This project combines supervised emotion classification with lexicon-based sentiment analysis.

A user enters a sentence, and the application returns:

- Predicted Emotion: Using an XGBoost classifier.
- VADER Sentiment: Positive, Negative, or Neutral.
- Opinion Lexicon Sentiment: Positive, Negative, or Neutral.

The project was developed and executed using Google Colab, with project files stored in Google Drive. A Gradio interface provides an interactive way to test predictions.

 Technologies Used

- Python
- Google Colab and Google Drive
- Pandas and NumPy
- Scikit-learn
- XGBoost
- NLTK (VADER and Opinion Lexicon)
- Matplotlib and Seaborn
- Gradio
- Pickle

Machine Learning Models and NLP Methods

Component| Method| Purpose
Emotion Classification| XGBoost + CountVectorizer| Predicts an emotion label from text
Additional Model| Random Forest + TF-IDF| Provides a second model for comparison
Sentiment Analysis| VADER| Assigns Positive, Negative, or Neutral sentiment
Sentiment Analysis| Opinion Lexicon| Compares positive and negative word counts

The emotion labels depend on the labels present in the training dataset.

Dataset: Combined Emotion Dataset downloaded from Kaggle. Please add the original dataset source link and required attribution before publishing.

Project Workflow

1. Load the emotion dataset.
2. Inspect the data and explore the emotion-label distribution.
3. Clean and preprocess the text.
4. Split the data into training and testing sets.
5. Convert text into numerical features using CountVectorizer and TF-IDF.
6. Train and evaluate XGBoost and Random Forest models.
7. Perform VADER and Opinion Lexicon sentiment analysis.
8. Combine the predictions into one function.
9. Save trained models and vectorizers as ".pkl" files.
10. Create an interactive Gradio interface.

Repository Structure

Emotion-Classification-and-Sentiment-Analysis/
│
├── dataset/
│   └── README.md
│
├── models/
│   ├── xgboost_model.pkl
│   ├── count_vectorizer.pkl
│   ├── label_encoder.pkl
│   ├── random_forest_model.pkl
│   ├── tfidf_vectorizer.pkl
│   └── emotion_sentiment_system.pkl
│
├── notebooks/
│   └── emotion_classification.ipynb
│
├── results/
│   └── model_comparison.png
│
├── app.py
│
├── requirements.txt
│
└── README.md

Note: Include only files that you have actually created. The dataset folder can contain download and attribution instructions instead of the dataset itself.

Model Comparison

The following accuracy values were observed during the development run:

Model| Accuracy
XGBoost + CountVectorizer| 89.61%
Random Forest + TF-IDF| 45.68%

These results are based on one particular training and testing split and are not guaranteed for every run.

Run the Project in Google Colab

Step 1: Upload the Notebook

Upload your project notebook to Google Colab.

Step 2: Store the Dataset

Place the downloaded dataset inside the project's "dataset/" folder in Google Drive.

Step 3: Mount Google Drive

from google.colab import drive

drive.mount('/content/drive')

Step 4: Install Dependencies

!pip install -r requirements.txt

Step 5: Configure the Dataset

Update the dataset filename and text/label column names in the notebook according to your CSV file.

Step 6: Execute the Notebook

Run the notebook cells in order:

- Data loading
- Data preprocessing
- Model training
- Model evaluation
- Sentiment analysis
- Combined prediction

 Important Notes

- Fit vectorizers only on training data and use the fitted vectorizers to transform testing data and new user input.
- Use original, uncleaned text for VADER whenever possible because punctuation and capitalization can influence its scores.
- Opinion Lexicon is a simple word-count method and does not reliably understand context, sarcasm, or negation.
- Model predictions are estimates and should not be treated as definitive interpretations of a person's feelings.
- Pickle files should only be loaded from trusted sources.

 Future Improvements

- Tune model parameters and investigate the lower Random Forest accuracy.
- Evaluate class-wise performance.
- Handle class imbalance where necessary.
- Improve text preprocessing.
- Deploy the application as a web-based platform.

Author
Baipalli Janvi
BCA Graduate | AI/ML Learner
Developed as a Machine Learning and Natural Language Processing project.
