# SMS Spam Detection Using NLP and DistilBERT

## Project Overview
An end-to-end Natural Language Processing (NLP) project that classifies SMS messages as Spam or Ham (Legitimate). It explores traditional NLP techniques, classical machine learning models, and Transformer-based classification using DistilBERT.

## Dataset
- SMS Spam Collection Dataset
- 5,572 SMS messages
- 4,825 Ham messages
- 747 Spam messages

## Project Workflow

### Part 1: Data Preprocessing
- Unicode normalization
- Text cleaning
- Tokenization
- Stop-word removal
- Sentence segmentation

### Part 2: NLP Techniques
- Bag of Words (BoW)
- TF-IDF
- N-gram analysis
- Laplace smoothing
- Word2Vec embeddings
- PCA-based word embedding visualization

### Part 3: Model Development
- Multinomial Naive Bayes
- Logistic Regression
- Fine-tuned DistilBERT

### Part 4: Model Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Error Analysis

### Part 5: Interactive Dashboards
- Dataset overview
- Spam and Ham word analysis
- Word2Vec embedding visualization
- Model performance comparison
- Live SMS spam checker
- Batch SMS prediction
- Error analysis and dataset exploration

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- NLTK
- Scikit-learn
- Gensim
- TensorFlow / PyTorch
- Hugging Face Transformers
- Plotly
- Gradio
- IPyWidgets

## Project Files
- `SMS_Spam_Detection.ipynb` – Complete implementation, model training, evaluation, and dashboard code.

## Objective
To understand and implement a complete NLP pipeline and compare traditional machine learning approaches with Transformer-based models for SMS spam classification.
