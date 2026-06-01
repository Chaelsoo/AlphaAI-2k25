# AI Sentence Meaning Similarity (AISM)

> Do these two sentences mean the same thing?

[Kaggle competition](https://www.kaggle.com/competitions/ai-paraphrase-understanding-challenge-aipuc)

## What's the problem?

Given two sentences, predict whether they are paraphrases of each other (same meaning, different words). Binary classification.

- `"The cat sat on the mat"` vs `"A cat was sitting on a rug"` -> paraphrase
- `"The cat sat on the mat"` vs `"The dog ran outside"` -> not a paraphrase

## My approach

### Embeddings with all-roberta-large-v1
Instead of comparing raw words, I used a pretrained sentence transformer model to turn each sentence into a dense vector (an embedding) that captures its meaning. The intuition is simple: two sentences with similar meanings should have embeddings that are close together in vector space.

```
sentence -> [embed] -> vector of size 1024
```

For each pair, I computed features from both embeddings like element-wise difference, element-wise product, and cosine similarity.

### Logistic Regression on top
Once you have those features, it becomes a simple classification problem. I trained a logistic regression classifier on the training set and used it to predict on the test set.

### Text cleaning
Basic preprocessing before embedding: lowercase everything, strip extra whitespace.

### Why not fine-tune the transformer?
Fine-tuning a large model like RoBERTa would need more compute and time than what the competition format allowed. The embedding + classifier approach is fast and competitive enough.

## Stack

`sentence-transformers` `scikit-learn` `pandas`
