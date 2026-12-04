# AI vs Human text

## Project goal

The goal of this project is to teach models to tell whether a text was written by a human or by an AI. I train a few different models and compare how well they work.

---

## Dataset

The data comes from Kaggle: [ai-vs-human-text](https://www.kaggle.com/datasets/shanegerami/ai-vs-human-text)

It has two columns:

- `text`: the text itself
- `generated`: `0` if a human wrote it, `1` if an AI wrote it

---

## Methods used
   - **Baseline:** always guesses the most common category. It is only used as a point of comparison.
   - **Logistic Regression:** decides based on which words usually appear in human or AI texts.
   - **Naive Bayes:** calculates how likely a text is human or AI from the words it contains.
