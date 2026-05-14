RNN Architecture for IMDB Sentiment Analysis

Overview

This project demonstrates the implementation of a Recurrent Neural Network (RNN) using PyTorch for sentiment analysis on the IMDB movie review dataset.

The notebook covers the complete deep learning pipeline:

* Data preprocessing
* Text cleaning
* Feature engineering
* Model building
* Training and evaluation

The goal is to classify movie reviews as positive or negative using Natural Language Processing (NLP) techniques.

Technologies Used

* Python
* PyTorch
* NumPy
* Pandas
* Scikit-learn
* NLP preprocessing techniques

Dataset

The project uses the IMDB Dataset containing movie reviews with sentiment labels.

Target Labels:

* Positive Review = 1
* Negative Review = 0

Preprocessing Steps

The notebook performs multiple preprocessing operations:

1. Convert text to lowercase
2. Remove URLs
3. Remove punctuation
4. Remove HTML tags
5. Remove stopwords
6. Apply stemming
7. Encode sentiment labels
8. Vectorize text data

Model Architecture

The project implements a custom RNN model using PyTorch.

Architecture Components:

* Input Layer
* RNN Layer
* Hidden States
* Fully Connected Layer
* Sigmoid Output

Loss Function:

* Binary Cross Entropy Loss (BCELoss)

Optimizer:

* Adam Optimizer

Training Pipeline

The notebook includes:

* Train-test split
* TensorDataset creation
* DataLoader setup
* Forward propagation
* Loss calculation
* Backpropagation
* Model evaluation

Learning Outcomes

Through this project, you will understand:

* Fundamentals of RNNs
* Sequential data processing
* NLP preprocessing pipeline
* Text vectorization
* Binary text classification
* PyTorch model development

Future Improvements

* Replace RNN with LSTM or GRU
* Use pretrained embeddings
* Add attention mechanism
* Improve accuracy with hyperparameter tuning
* Deploy the model as a web app

Author

Developed as part of an AI/ML learning journey focused on Deep Learning and NLP.
