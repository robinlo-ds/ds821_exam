# DS821 exam: distilling LLM news sentiment

Exam project for DS821 News and Market Sentiment Analytics (SDU, December 2026).

**Question.** A quantitative hedge fund is deciding whether to pay for LLM-based news sentiment. Can a small, fast model trained on LLM labels for Nasdaq news headlines match the LLM's accuracy and its power to predict next-day returns, at a fraction of the cost?

**Data.** FNSPID (Dong, Fan and Peng 2024), news headlines matched to Nasdaq tickers and daily prices, 2009 to 2023, from [Hugging Face](https://huggingface.co/datasets/Zihan1004/FNSPID). Licensed CC BY-NC 4.0. The data is not stored in this repository: notebook 01 downloads it into `data/`.

## Notebooks

Run them in order from the `notebooks/` folder. Each one starts with its goal, its plan and how long it takes.

| Notebook | What it does | Where it runs |
| --- | --- | --- |
| `01_data_audit.ipynb` | Downloads FNSPID (both news files, 2009 to 2023), keeps date, headline and ticker, filters to tickers with prices, and counts what every step removes | Laptop CPU |
| `02_sample.ipynb` | Splits the headlines into a hand-labelled gold set (300), an LLM teacher pool (3,000) and a return-test set, with no shared headlines | Laptop CPU |
| `03_llm_teacher.ipynb` | Labels the gold set, the teacher pool and 20,000 return-test headlines with Qwen2.5-7B-Instruct (4-bit), reading the label from next-token probabilities, and measures speed and tokens | Google Colab, T4 GPU |
| `04_students.ipynb` | Trains TF-IDF + logistic regression and DistilBERT on the teacher labels, adds FinBERT, draws the learning curve, measures speed and scores every return-test headline | Google Colab, T4 GPU |
| `05_evaluate.ipynb` | Accuracy of all four models against the 300 hand labels (macro-F1, kappa, bootstrap CIs), consistency of the hand labels, confusion matrices, error analysis, learning curve, speed and cost per 1M headlines | Laptop CPU |
| `06_returns.ipynb` | Next-day return regressions with date fixed effects, signal retention of the students relative to the LLM, a long-short portfolio, and an early/late split | Laptop CPU |

`labels/guideline.md` holds the rules for the hand labels, and `labels/` holds the hand labels and every model's labels on the gold set and the LLM sample. `results/` holds the tables and figures used in the paper. Large files (`data/`) are not in the repository; notebooks 01, 02 and 04 recreate them.

## Set-up

```
pip install -r requirements.txt
```

## Use of AI

Claude (Anthropic) was used as a coding assistant for the notebooks. See the Use of AI declaration in the report.
