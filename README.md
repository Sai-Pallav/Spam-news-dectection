# Spam News Detection

This repository compares Logistic Regression, Multinomial Naive Bayes, and Linear SVM on fake news detection. Each algorithm has its own fixed notebook inside its folder, and `Model_Comparison_and_Benchmark.ipynb` at the root compares all three models side by side across standard, debiased, and unseen-subject splits.

## What was wrong in the original notebooks

When I reviewed the three original notebooks, a few bugs were distorting the scores:

1. All three notebooks called `vectorizer.fit_transform` on `test_data` instead of `vectorizer.transform`. That built a separate vocabulary for the test split, so Logistic Regression scored 52.49% and Naive Bayes scored 58.54% on test data.
2. In the SVM notebook, `classifier.fit` was called on `vec_train_data` and then called a second time on `vec_test_data`. That overwrote the trained model with test data, giving 100.0% test accuracy and 69.42% train accuracy.
3. The SVM folder is named Support Vector Regression, though the code inside uses `SVC` with a linear kernel for binary classification. At full dataset scale, I also benchmarked `LinearSVC` with Platt sigmoid calibration so it outputs calibrated probabilities quickly.
4. Calling `.toarray()` on a 35,918 by 50,000 TF-IDF matrix allocated roughly 14 GB of dense memory instead of keeping sparse matrices.
5. The raw `true.csv` and `fake.csv` files contain 631 empty article bodies, 5,614 duplicate texts, and Reuters datelines in 99.21% of real news versus 0.04% of fake news. Without removing duplicates and datelines, models can memorize publisher tags instead of writing style.

## Dataset summary

| Check | Count or rate |
| :--- | ---: |
| Raw rows from `true.csv` and `fake.csv` | 44,898 |
| Empty article bodies removed | 631 |
| Exact duplicate texts removed | 5,614 |
| Conflicting labels removed | 0 |
| Clean deduplicated dataset | 38,653 |
| Real articles in clean dataset | 21,194 |
| Fake articles in clean dataset | 17,459 |
| Train and test split at 80 to 20 | 30,922 train, 7,731 test |
| Reuters tag prevalence in real vs fake | 99.21% vs 0.04% |

## Pipeline flow

Raw text goes through text normalization, either in standard mode or in debiased mode where Reuters datelines, wire tags, URLs, and social handles are stripped out. Normalized text is vectorized using sparse 50,000-feature TF-IDF with unigrams and bigrams, sublinear term frequency, and `min_df=2`. From there, Logistic Regression with L2 regularization `C=10.0`, Multinomial Naive Bayes with `alpha=0.01`, and calibrated Linear SVM with `C=4.0` are tuned using 5-fold stratified cross-validation, and the three debiased pipelines are saved to `artifacts/models/`.

## Benchmark results on 7,731 held-out articles

### Standard setup with wire and dateline tokens

| Model | Accuracy | Precision Fake | Recall Fake | Macro F1 | ROC-AUC | PR-AUC | Log Loss | Brier Score | 5-Fold CV F1 | Train sec |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM Calibrated | 99.66% | 0.9960 | 0.9966 | 0.9966 | 0.9998 | 0.9998 | 0.0115 | 0.0028 | 0.9963 | 29.19 |
| Logistic Regression | 99.51% | 0.9960 | 0.9931 | 0.9950 | 0.9997 | 0.9997 | 0.0272 | 0.0050 | 0.9940 | 28.63 |
| Multinomial Naive Bayes | 96.66% | 0.9610 | 0.9654 | 0.9663 | 0.9942 | 0.9934 | 0.1060 | 0.0261 | 0.9658 | 19.47 |

### Debiased setup with datelines, wire tags, URLs, and handles stripped

| Model | Accuracy | Precision Fake | Recall Fake | Macro F1 | ROC-AUC | PR-AUC | Log Loss | Brier Score | 5-Fold CV F1 | Train sec |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM Calibrated | 99.21% | 0.9925 | 0.9900 | 0.9920 | 0.9994 | 0.9993 | 0.0246 | 0.0062 | 0.9921 | 37.29 |
| Logistic Regression | 98.99% | 0.9934 | 0.9843 | 0.9898 | 0.9993 | 0.9991 | 0.0394 | 0.0086 | 0.9896 | 30.84 |
| Multinomial Naive Bayes | 95.76% | 0.9492 | 0.9573 | 0.9572 | 0.9914 | 0.9902 | 0.1321 | 0.0331 | 0.9574 | 23.07 |

### Unseen subject shift stress test on 11,960 articles

To test generalization beyond political news, models were trained in debiased mode on 26,693 articles from `politicsNews`, `News`, and `politics`, then tested on 11,960 unseen-subject articles from `worldnews`, `left-news`, `Government News`, `US_News`, and `Middle-east`.

| Model | Unseen Subject Accuracy | Macro F1 | ROC-AUC |
| :--- | :---: | :---: | :---: |
| Linear SVM Calibrated | 97.21% | 0.9510 | 0.9944 |
| Logistic Regression | 95.90% | 0.9308 | 0.9930 |
| Multinomial Naive Bayes | 89.46% | 0.8361 | 0.9542 |

Linear SVM handles unseen subjects much better than Naive Bayes, which drops sharply because its independence assumption over-counts correlated topic terms and rare proper nouns.

## Charts

- [Model Comparison Across Regimes](reports/figures/model_comparison_metrics.png)
- [ROC and Precision-Recall Curves](reports/figures/roc_and_pr_curves.png)
- [Confusion Matrices](reports/figures/confusion_matrices.png)
- [Calibration and Training Latency](reports/figures/calibration_and_latency.png)
- [Standard vs Debiased Top N-grams](reports/figures/top_features_explainability.png)

## How to run

Install dependencies:

```bash
pip install -r requirements.txt
```

Open [Model_Comparison_and_Benchmark.ipynb](Model_Comparison_and_Benchmark.ipynb) for the full comparison, diagnostic charts, and live multi-model predictions, or open the individual fixed notebooks:

- [Logistic Regression.ipynb](Spam%20News%20Detection%20-%20Logistic%20Regression/Logistic%20Regression.ipynb) runs `LogisticRegression` on 38,653 deduplicated articles and hits 99.51% standard and 98.99% debiased accuracy.
- [Naive bayes.ipynb](Spam%20News%20Detection%20-%20Naive%20Bayes/Naive%20bayes.ipynb) runs `MultinomialNB` on 38,653 deduplicated articles and hits 96.66% standard and 95.76% debiased accuracy.
- [Support Vector Regression.ipynb](Spam%20News%20Dectection%20-%20Support%20Vector%20Regression/Support%20Vector%20Regression.ipynb) runs linear `SVC` on 9,864 deduplicated rows from `news.csv` and hits 99.90% debiased accuracy after removing the test-set overwrite bug.

You can also load the best saved debiased model directly in Python:

```python
import joblib
model = joblib.load("artifacts/models/debiased_linear_svm.joblib")
```

## Project layout

```text
├── Model_Comparison_and_Benchmark.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── artifacts/
│   ├── metrics/
│   │   ├── comparison_report.json
│   │   ├── comparison_table.csv
│   │   └── data_audit.json
│   └── models/
│       ├── debiased_linear_svm.joblib
│       ├── debiased_logistic_regression.joblib
│       └── debiased_multinomial_nb.joblib
├── reports/figures/
│   ├── calibration_and_latency.png
│   ├── confusion_matrices.png
│   ├── model_comparison_metrics.png
│   ├── roc_and_pr_curves.png
│   └── top_features_explainability.png
├── Spam News Detection - Logistic Regression/
├── Spam News Detection - Naive Bayes/
└── Spam News Dectection - Support Vector Regression/
```
