# AI-101 Machine Learning Assignment

**Student:** Syeda Shireen Fatima | **Roll No. / SAP ID:** 70175458 | **Section:** [Section]
**Course:** AI-101 Introduction to Artificial Intelligence, Department of Intelligent Systems, The University of Lahore
**Instructor:** Dr. Muhammad Awais, AI Architect

This repository holds three machine-learning tasks. Each task has its own folder with a Google Colab notebook, the figures and tables it produces, a `requirements.txt` and an AI disclosure file.

| Task | Problem | Type | Dataset | Best model | Headline result (test set) |
|---|---|---|---|---|---|
| **A2** | Predict concrete compressive strength | Regression | UCI Concrete Compressive Strength | Gradient Boosting (engineered features) | RMSE 4.019 MPa, R² 0.945 |
| **B3** | Predict star rating of a clothing review | 5-class text classification | Women's E-Commerce Clothing Reviews (Kaggle) | Linear SVM, class-balanced | Accuracy 0.666, macro-F1 0.475 |
| **C2** | One-sentence summary of a BBC news article | Abstractive summarisation | XSum (Hugging Face) | T5-small, fine-tuned | ROUGE-1/2/L 31.20 / 10.08 / 24.20 |

## Repository layout

```
AI101-ML-Assignment-70175458/
├── README.md                          <- this file (covers all three tasks)
├── A2_Concrete_Strength/              <- Task A2
│   ├── A2_notebook.ipynb
│   ├── figures/
│   ├── requirements.txt
│   └── AI_DISCLOSURE.md
├── B3_Clothing_Reviews/               <- Task B3
│   ├── B3_notebook.ipynb
│   ├── figures/
│   ├── results/
│   ├── requirements.txt
│   └── AI_DISCLOSURE.md
├── C3 image captioning/               <- Task C2 (XSum summarisation) files
│   ├── C2_notebook.ipynb
│   ├── figures/
│   ├── C2_Summarisation_Report.pdf    <- 2-page report
│   ├── C2_Summarisation_Report.tex
│   ├── requirements.txt
│   └── AI_DISCLOSURE.md
└── .gitignore
```

Note: the folder `C3 image captioning` contains the files of **Task C2** (text summarisation on XSum), not an image-captioning task.

## Task A2: Concrete compressive strength (regression)

- **Data:** UCI dataset id 165, loaded automatically with `ucimlrepo`. 1,030 rows, 8 inputs (cement, slag, fly ash, water, superplasticizer, coarse and fine aggregate, age) and the target strength in MPa. 25 exact duplicates were removed (1,005 rows left).
- **Method:** 80/20 train/test split (804 / 201), 5-fold cross-validation with `GridSearchCV`. Two feature sets: base (8 features) and engineered (adds water/cement ratio and log age). Models: Linear Regression, Polynomial + Ridge, Random Forest, Gradient Boosting, MLP.
- **Result:** Gradient Boosting on engineered features was best (CV RMSE 4.577, test MAE 2.692, RMSE 4.019, R² 0.945). A plain linear model on base features reached R² 0.616, so feature engineering and non-linear models both matter. The water/cement ratio is the most important feature in the Random Forest.

## Task B3: Clothing review star rating (text classification)

- **Data:** Kaggle `nicapotato/womens-ecommerce-clothing-reviews` (CC0), downloaded automatically with `kagglehub`. 23,486 reviews, 845 with empty text removed (22,641 left). The `Recommended` flag is excluded to avoid label leakage.
- **Method:** stratified 70/15/15 split. TF-IDF text features (word 1 to 2 grams, 20,000 features) plus numeric and categorical fields. Logistic Regression, Linear SVM and Random Forest, each with and without class weights. Model chosen on validation macro-F1; test set used once per model.
- **Result:** class-balanced Linear SVM, accuracy 0.666 and macro-F1 0.475 (majority-class accuracy: 0.554); 79% of its errors are only one star away. Text carries almost all the signal: structured fields alone reach only 0.510 accuracy.

## Task C2: Abstractive summarisation of BBC news (XSum)

- **Data:** `EdinburghNLP/xsum`, 20,000 train / 1,000 validation / 1,000 test articles sampled from the official splits.
- **Method:** Lead-1 baseline, a BiGRU encoder-decoder with attention trained from scratch (Model 1), and a fine-tuned `t5-small` (Model 2, beam search with 4 beams). Evaluated with ROUGE-1/2/L.
- **Result:** T5-small scored 31.20 / 10.08 / 24.20, against 19.92 / 4.25 / 16.27 for the GRU model and 16.07 / 1.51 / 11.85 for Lead-1. In a manual check of 20 T5 summaries, 18 contained at least one unsupported fact, so ROUGE alone does not show how faithful the summaries are. The 2-page report is in the `C3 image captioning` folder.

## How to run

**Google Colab (recommended, this is how all results were produced):**
1. Open [colab.research.google.com](https://colab.research.google.com) and upload the notebook of the task.
2. For C2, set *Runtime, Change runtime type, T4 GPU*. A2 and B3 run on CPU.
3. Click *Runtime, Run all*. Datasets and pretrained weights download by themselves.

**Locally:**
```bash
cd <task folder>                # for example A2_Concrete_Strength (use quotes if the name has spaces)
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook <notebook>.ipynb
```
Some cells use `google.colab.files` (zip and download results, or Kaggle fallback upload). They only work on Colab; skip them locally. C2 needs a CUDA GPU to train in reasonable time.

## Reproducibility

- Random seed **5458** is used in every notebook (`random`, `numpy`, `torch`, data splits and models).
- A2 and B3: scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6. C2: torch 2.14.1, transformers 5.22.1, trained on a Colab Tesla T4.
- Each task uses a single split and a single run, so small differences between models (for example macro-F1 0.483 vs 0.475 in B3) are within noise.

## AI use

AI assistance is declared per task in `A2_Concrete_Strength/AI_DISCLOSURE.md`, `B3_Clothing_Reviews/AI_DISCLOSURE.md` and `C3 image captioning/AI_DISCLOSURE.md`.
