# Cost-Sensitive Naive Bayesian Anti-Spam Filtering

## 1. Project Overview

This project implements a cost-sensitive Multinomial
Naive Bayes classifier from scratch using the Ling-Spam
corpus.

The objective is to investigate the effects of vocabulary
size, preprocessing methods, training corpus size and
misclassification costs on spam filtering performance.

## 2. Dataset

The Ling-Spam corpus contains 2,893 emails:

- Ham emails: 2,412
- Spam emails: 481
- Cross-validation folds: 10

Four preprocessing versions are evaluated:

- Bare
- Stop
- Lemm
- Lemm_Stop

The original dataset can be obtained from the course
materials on PutraBlast.

## 3. Methodology

- Email tokenization and term-frequency vectorization
- Binary Mutual Information feature selection
- Multinomial Naive Bayes implemented from scratch
- Laplace smoothing (alpha = 1)
- Log-space classification
- Cost factors: 1, 9 and 99
- Ten-fold cross-validation
- Stratified training subsampling

Feature selection and model training are performed
using training data only to prevent data leakage.

## 4. Experiments

| Experiment | Description |
|---|---|
| Experiment 1 | Effect of vocabulary size |
| Experiment 2 | Effect of preprocessing methods |
| Experiment 3 | Effect of training corpus size |
| Experiment 4 | Comparison with no-filter baseline |

Evaluation metrics include Precision, Recall,
Weighted Accuracy (Wacc), and Total Cost Ratio (TCR).

## 5. Repository Files

| File | Description |
|---|---|
| Group_Assignment_1_Spam_Filtering.ipynb | Complete implementation and experiments |
| Spam_Filter_Results.zip | Seven CSV files and four experimental figures |
| README.md | Project documentation |
| requirements.txt | Required Python libraries |

## 6. How to Run the Project

1. Download the notebook from this repository.
2. Open the notebook in Google Colab.
3. Obtain lingspam_public.tar.gz from the course materials.
4. Run the first code cell and upload the dataset.
5. Execute all remaining code cells in sequence.
6. View the experimental results and generated figures.

The experiment outputs are saved in:

/content/spam_filter_results/

The notebook uses a fixed random seed of 42 for
reproducible training subsampling.

## 7. Key Findings

- Using all available training vocabulary words produced
  the best results in Experiment 1.
- Stop-word removal without lemmatization was selected
  as the best overall preprocessing configuration.
- Increasing the training corpus size generally improved
  classifier performance.
- Under the highest cost factor, high weighted accuracy
  did not guarantee beneficial spam filtering.

### Final Baseline Comparison

| Cost Factor | Model Wacc | Baseline Wacc | Model TCR | Baseline TCR |
|---|---:|---:|---:|---:|
| 1 | 99.2395% | 83.3737% | 21.8636 | 1.0000 |
| 9 | 99.5809% | 97.8323% | 5.1720 | 1.0000 |
| 99 | 99.6627% | 99.7990% | 0.5960 | 1.0000 |

## 8. References

- Androutsopoulos et al. (2000).
  An Evaluation of Naive Bayesian Anti-Spam Filtering.
- Mitchell, T. M. (1997). Machine Learning.

This repository was prepared for Group Assignment 1
at Universiti Putra Malaysia.
