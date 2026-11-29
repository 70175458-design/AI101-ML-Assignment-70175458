# AI Use Disclosure

**Student:** Syeda Shireen Fatima | **Roll No. / SAP ID:** 70175458 | **Section:** A
**Course:** AI-101 Introduction to Artificial Intelligence, The University of Lahore
**Tasks covered:** A2 (Concrete Strength), B3 (Clothing Reviews), C2 (XSum Summarisation)
**AI tool used:** Claude (Anthropic, Claude Sonnet 5.5), through the Claude chat app

## Summary

I used Claude throughout these three tasks: for the notebook code, for the explanations of the methods, and for writing the report. I did not hide this help. I also worked to understand the data and each concept used in the tasks (the dataset, how it was cleaned and split, why each model was chosen, what each metric means, and how to read the results and figures), so that I can explain my own submission.

## Where AI was used

| Component | How Claude helped |
|---|---|
| Notebooks (`A2_notebook.ipynb`, `B3_notebook.ipynb`, `C2_notebook.ipynb`) | Claude helped write and structure the code: data loading and cleaning, train/validation/test splits, feature engineering, model training and tuning, evaluation, figures and tables. |
| Understanding the data and concepts | Claude explained the datasets and each concept step by step, for example regression vs classification, cross-validation, TF-IDF, class weights, macro-F1, ROUGE, attention, fine-tuning T5, and hallucination in summaries. I used these explanations to understand what I was running. |
| Reports | Claude helped me make the report: it drafted the text of the sections and laid out the LaTeX document from my notebook outputs (the C2 report is in this repository). |
| C2 hallucination review (`model2_20_summaries_for_review.csv`) | Claude read the 20 Model 2 summaries against their articles and gave first-pass yes/no labels (18 yes, 2 no). |
| `README.md`, `requirements.txt`, `.gitignore`, this file | Generated with Claude from my notebooks, their printed outputs and the library versions they reported. |

## What I did myself

- I ran the notebooks in Google Colab and the results, figures and tables in this repository are the outputs of those runs (random seed 5458).
- I worked through the data and the concepts behind each task with Claude's explanations until I understood them.
- I reviewed the results and the report content before submitting. `[CONFIRM: also say here that you re-read the 20 C2 summaries and agree with the labels, or tell me if you changed any]`
- I take responsibility for this submission.

## Notes on the results

All numbers in the README and the report come from the notebook outputs. The results come from a single split and a single run per task, and Claude's first-pass labels for the C2 summaries are a small manual check, not a full evaluation.
