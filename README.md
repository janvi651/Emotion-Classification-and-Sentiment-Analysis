# Emotion-Classification-and-Sentiment-Analysis
Text Based Emotion Classification and Sentiment Analysis
A machine-learning and NLP project that analyzes text to identify an emotion and its sentiment.
Project overview
This project combines supervised emotion classification with lexicon-based sentiment analysis. A user enters a sentence, and the application returns:
Predicted emotion using an XGBoost classifier.
VADER sentiment: Positive, Negative, or Neutral.
Opinion Lexicon sentiment: Positive, Negative, or Neutral.
The project was developed and run in Google Colab, with project files stored in Google Drive. A Gradio interface provides an interactive way to test the predictions.
Technologies used
Python
Google Colab and Google Drive
Pandas and NumPy
Scikit-learn
XGBoost
NLTK (VADER and Opinion Lexicon)
Matplotlib and Seaborn
Pickle for saving trained model objects
Machine-learning models and NLP methods
Component               Method                  Purpose
Emotion classification  XGBoost +               Predicts an emotion CountVectorizer         label from text
Additional model        Random Forest + TF-IDF  Provides a second model experiment                                      for comparison
Sentiment analysis      VADER                   Assigns Positive, Negative, or Neutral sentiment
Sentiment analysis      Opinion Lexicon         Compares positive and negative word counts
The emotion labels depend on the labels present in the training dataset. The dataset used in this project is the Combined Emotion Dataset downloaded from Kaggle. Please include the dataset source link and any required attribution here before publishing the repository.
Project workflow
Load the emotion dataset.
Inspect the data and explore the emotion-label distribution.
Clean and preprocess the text.
Split the data into training and testing sets.
Convert text into numerical features using CountVectorizer and TF-IDF.
Train and evaluate XGBoost and Random Forest.
Run VADER and Opinion Lexicon sentiment analysis.
Combine the predictions in one function.
Save model and vectorizer objects as .pkl files.
Repository structure
A suggested structure for GitHub:
Text-Based-Emotion-Classification/
├── dataset/
│   └── README.md                 # Dataset download and attribution instructions
├── models/
│   ├── xgboost_model.pkl
│   ├── count_vectorizer.pkl
│   ├── label_encoder.pkl
│   ├── random_forest_model.pkl
│   ├── tfidf_vectorizer.pkl
│   └── emotion_sentiment_system.pkl
├── notebooks/
│   └── emotion_classification.ipynb
├── results/
│   └── model_comparison.png      # Optional: add your generated result image
├── app.py                        # Optional: standalone Gradio app, if created
├── requirements.txt
└── README.md
Only include files that actually exist in your repository. Do not upload a large dataset or private information. If the dataset license permits redistribution, follow its terms; otherwise provide download instructions instead.
Model comparison
In the test run recorded during development:
Model                         Accuracy
XGBoost + CountVectorizer       89.61% Random Forest + TF-IDF          45.68%
These are results from one particular train/test split and configuration, not guaranteed performance. Results can change with dataset versions, preprocessing, random splits, and hyperparameters. Accuracy alone does not describe every class equally; review the precision, recall, F1-score, and confusion matrix as well.
Run the project in Google Colab
Upload the notebook to Google Colab.
Put the downloaded dataset in the project's dataset/ folder in Google Drive.
Mount Google Drive in Colab:
from google.colab import drive
drive.mount('/content/drive')
Install dependencies:
!pip install -r requirements.txt
Update the dataset filename and the text/label column names in the notebook to match your CSV.
Run the notebook cells in order: data loading, preprocessing, training, evaluation, sentiment analysis, and interface.
demo.launch(share=True)
Colab will display a temporary share link while the runtime is active.
Important notes
The notebook must fit the vectorizers on the training text only, then use the fitted vectorizers to transform test text and new user input.
Use the original, uncleaned text for VADER where possible, because punctuation and capitalization can affect its scores.
Opinion Lexicon is a simple word-count method. It does not reliably understand context, sarcasm, or negation.
Model predictions are estimates and should not be treated as definitive interpretations of a person's feelings.
Pickle files should only be loaded from trusted sources.
Future improvements
Tune model parameters and investigate the lower Random Forest score.
Evaluate class-wise performance and handle class imbalance if needed.
Add more robust text preprocessing and validation.
Deploy the application as a hosted web app.
Add tests and document dataset licensing and attribution.
Author
Baipalli Janvi
BCA Graduate | AI/ML Learner
