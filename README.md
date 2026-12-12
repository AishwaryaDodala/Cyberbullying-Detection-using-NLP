# Cyberbullying-Detection-using-NLP
  Detects cyberbullying in Formspring Q&amp;A posts using NLP and machine learning. Includes text preprocessing, stopword removal, stemming, TF-IDF vectorization, multiple classifiers, and GridSearchCV hyperparameter tuning for model evaluation.

## 1.📌 Project Definition
Cyberbullying is a growing concern on social media and online communication platforms. This project aims to detect cyberbullying in Formspring Q&A posts using Natural Language Processing (NLP) and Machine Learning techniques.

The project involves cleaning and preprocessing textual data, converting text into numerical features using TF-IDF, and training multiple machine learning classification models to identify bullying and non-bullying content.

## 2.📁 Dataset Overview
The project uses the Formspring Q&A dataset, containing questions and answers exchanged between users.

- **Total Records:** 13,147
- **Total Features:** 2
- **Input Feature:** Text (Questions and Answers)
- **Target Variable:** Answer
- **Target Classes:** Yes (Cyberbullying), No (Non-Cyberbullying)

### Class Distribution

| Class | Records |
|---|---:|
| No (Non-Cyberbullying) | 12,295 |
| Yes (Cyberbullying) | 852 |
| **Total** | **13,147** |

The dataset is imbalanced, with non-cyberbullying posts representing the majority class.

## 3. 📁 Methodology

### Step 1: Data Preprocessing
- Removed HTML tags and encoded HTML characters.
- Converted text into lowercase.
- Removed English stopwords.
- Applied Porter Stemming to reduce words to their root forms.
- Removed unnecessary characters and cleaned textual data.

### Step 2: Feature Extraction
- Applied TF-IDF (Term Frequency-Inverse Document Frequency).
- Converted textual data into numerical feature vectors.
- Used unigram and bigram features to capture individual words and word combinations.

### Step 3: Train-Test Split
- Divided the dataset into 80% training data and 20% testing data.
- Used stratified sampling to maintain class distribution.

### Step 4: Model Building
Implemented and compared three machine learning classification algorithms:

1. Logistic Regression
2. Multinomial Naive Bayes
3. Linear Support Vector Classifier (LinearSVC)

### Step 5: Hyperparameter Tuning
- Applied GridSearchCV to identify optimal model parameters.
- Used Stratified K-Fold Cross-Validation.
- Used F1-score as the primary tuning metric to evaluate the cyberbullying class.

### Step 6: Model Evaluation
Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## 4.🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Natural Language Processing | NLTK |
| Text Feature Extraction | TF-IDF |
| Machine Learning | Scikit-learn |
| Data Visualization | Matplotlib, Seaborn |
| Model Optimization | GridSearchCV |
| Development Environment | Jupyter Notebook / Google Colab |

## 5.💡 Key Insights

- The dataset contains significantly more non-cyberbullying posts than cyberbullying posts.
- Text preprocessing helps remove unnecessary elements and standardize textual data.
- TF-IDF transforms textual content into meaningful numerical features for machine learning.
- Comparing multiple classification algorithms helps identify a suitable model for cyberbullying detection.
- Precision, Recall, and F1-score are particularly important because of the imbalanced dataset.
- GridSearchCV helps improve model performance by identifying suitable hyperparameters.

## 6. 🔗 Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be applied to identify potentially harmful content in online conversations.

By combining text preprocessing, TF-IDF feature extraction, multiple classification algorithms, and hyperparameter tuning, the project builds a comparative framework for cyberbullying detection.

The model can support automated content moderation by identifying potentially harmful posts. However, human review remains important because language, sarcasm, and context can influence classification results.
