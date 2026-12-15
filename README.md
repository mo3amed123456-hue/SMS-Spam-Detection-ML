# SMS Spam Detection — Research Paper Track 2

## Contents
- `SMS_Spam_Detection_Final.ipynb`: cleaned, portable notebook (run from repository root).
- `data/spam.csv`: supplied SMS Spam Collection CSV.
- `Research_Paper_SMS_Spam_Detection_Final.pdf`: final paper with measured results.
- `Research_Paper_SMS_Spam_Detection_Final.docx`: editable paper source.
- `model_comparison_results_cv.csv`: 5-fold training cross-validation results (mean ± SD).
- `model_comparison_results_test.csv`: held-out test results.
- `error_analysis.csv`: misclassified messages from the selected model.
- `figures/`: class distribution, confusion matrices, and model comparison plot.
- `Final_Presentation_Video_5min.mp4`: five-minute overview video.
- `Video_Narration_Script.txt`: narration transcript.

## Research question
Which TF-IDF + classical classifier pipeline (Multinomial Naive Bayes, Logistic Regression, or Linear SVM) gives the best spam precision/recall trade-off on the SMS Spam Collection, and how stable are its results under stratified 5-fold cross-validation?

## Method
The supplied CSV has 5,572 rows. We retain `v1` and `v2` as label and message, remove duplicate/empty records, and obtain 5,169 messages (4,516 ham, 653 spam). A stratified 80/20 split creates 4,135 training and 1,034 test messages. TF-IDF is kept inside each Scikit-learn Pipeline to avoid fitting the vocabulary on validation/test data. Model selection uses the mean Spam F1 from 5-fold cross-validation on the training partition only. The held-out test set is used once for final reporting.

## Reproduced results
Selected model: **Linear SVM**. Held-out test scores: Accuracy **0.9816**, Spam Precision **0.9912**, Spam Recall **0.8626**, Spam F1 **0.9224**. Confusion matrix: `[[902, 1], [18, 113]]` (rows actual ham/spam; columns predicted ham/spam).

## Setup and run
Recommended: Python 3.11 or later. From this repository root:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook SMS_Spam_Detection_Final.ipynb
```

Run all cells from top to bottom. The notebook expects `data/spam.csv` relative to the repository root. It writes the result CSV files to the current working directory.

## Reproducibility
- Random seed: `42`
- Split: stratified 80/20
- Cross-validation: stratified 5-fold, shuffled
- Scoring: Accuracy, Spam Precision, Spam Recall, Spam F1
- The vectorizer is inside a Pipeline, so it is fitted only on each training fold.
- Environment used for the reported run: Python 3.13.5, pandas 2.2.3, NumPy 2.3.5, scikit-learn 1.8.0.

## Scientific contribution and scope
This is a methodological/reproducibility contribution, not a new classification algorithm: the work applies a consistent leakage-aware protocol, class-specific metrics, fold variability, a held-out test set, and error inspection to three transparent baselines. It is a baseline study on the 2011 SMS Spam Collection, not evidence of generalization to current or multilingual SMS.

## Data source
SMS Spam Collection, UCI Machine Learning Repository; originally compiled by Almeida and colleagues. The included CSV is the exact file supplied for this project.
