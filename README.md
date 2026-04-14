# Toxic Comment Classification (NLP)

Deep learning project for multi-label toxic comment classification using recurrent neural networks.

## Project overview

This project was developed to automatically detect harmful online comments and assign one or more toxicity labels.

The model addresses a multi-label text classification task in which each comment can belong to zero, one, or multiple categories.

## Objective

Build a deep learning model based on recurrent layers (LSTM/GRU) to classify comments into the following categories:

- toxic
- severe_toxic
- obscene
- threat
- insult
- identity_hate

## Dataset

The project uses a provided dataset of approximately 160,000 comments labeled across six toxicity categories, distributed through the training program as `Filter_Toxic_Comments_dataset.csv`.

**Note:** the dataset is not included in this repository.

## Workflow

- text preprocessing
- tokenization and sequence encoding
- train / validation / test split
- recurrent neural network modeling
- multi-label prediction with sigmoid outputs
- threshold tuning and evaluation

## Technologies used

- Python
- TensorFlow / Keras
- NLP preprocessing
- Deep Learning

## Evaluation

The model was evaluated using multi-label classification metrics such as F1-score, precision, recall, and category-level performance analysis.

## Learning outcomes

This project helped me develop skills in:

- NLP pipeline design
- text preprocessing
- recurrent neural networks
- multi-label classification
- model evaluation and threshold tuning

## Dataset
The dataset was provided as part of the training program and is not included in this repository.
