# CIBC Quarterly Report Text Classification + Metrics Chatbot

Classifies paragraphs from **CIBC quarterly reports (2005–2024)** into financial topics, then answers simple questions about one report's key figures.

---

## What it does

1. **Collect.** Downloads CIBC quarterly report PDFs from the investor-relations site (2005–2024) and extracts the text with `pdfplumber`.
2. **Label.** Assigns each paragraph a topic with **keyword rules**: Income, Risk & Capital, Income + Risk, Investment & Shareholder, or Uncategorized.
3. **Classify.** Trains Random Forest, Logistic Regression and Naive Bayes on **TF-IDF** (1–3-grams, 3,000 features) and on **Word2Vec** vectors.
4. **Test on later years.** Models train on **2005–2018** reports and are tested on **2019–2024** reports they never saw.
5. **Chatbot.** A rule-based extractor pulls headline figures (revenue, net income, EPS, ROE, CET1…) from the Q3 2024 report and answers questions about them.

## Results

| Model | Features | Random 20% hold-out (2005–2018) | **Unseen years (2019–2024)** |
|---|---|---|---|
| Random Forest | TF-IDF | 97% | **88%** |
| Logistic Regression | TF-IDF | 92% | 79% |
| Naive Bayes | TF-IDF | 80% | 71% |
| Random Forest | Word2Vec | 91% | 71% |
| Logistic Regression | Word2Vec | 66% | 63% |

- **TF-IDF beat Word2Vec** for every model. Short, keyword-heavy financial text suits word counts better than averaged embeddings.
- **Accuracy drops on later years (97% → 88%).** Report wording changed over time, so testing on a random split alone would overstate performance.
- The hardest class was Investment & Shareholder: fewest examples, lowest recall.

## Limitations (read before trusting the numbers)

- **The labels come from keyword rules, not from people.** So accuracy measures how well a model reproduces those rules, not whether it understands the topic. The honest next step is a small hand-labelled sample to measure true accuracy.
- Two rule patterns are joined by a missing comma (`'investors' 'expenses'` → `'investorsexpenses'`, `'capital' 'liquidity'` → `'capitalliquidity'`), so they never match.
- Some chart values in the notebook are typed in by hand, not read from the model output.
- The chatbot takes the first number after a keyword. That works for revenue and net income, but for **CET1 ratio it returns "1"** (from "Tier **1**") instead of the real ratio.

## Run it

Everything is in one notebook: `NLP_classification_chatbot_final.ipynb`.

```bash
pip install pandas numpy scikit-learn nltk gensim pdfplumber requests matplotlib seaborn wordcloud
jupyter notebook NLP_classification_chatbot_final.ipynb
```

The first cell downloads the report PDFs from cibc.com. Some older quarters return 404 and are skipped.

## Tech

Python · pdfplumber · NLTK · scikit-learn · gensim (Word2Vec) · pandas · matplotlib / seaborn
