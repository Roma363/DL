# Overview

In this lab, you will explore attention mechanisms and Transformers in natural language processing (NLP).

Your task is to predict named entities in English text using the CoNLL-2003 NER dataset. This dataset contains sentences annotated with four types of named entities:

- `PER` – Person
- `LOC` – Location
- `ORG` – Organization
- `MISC` – Miscellaneous entities
- `O` – Tokens outside of named entities

You will:

- Train an LSTM with a manual attention mechanism.
- Fine-tune a BERT-like Transformer model.
- Compare their performance using the Kaggle leaderboard (micro-F1).
- Visualize attention weights to interpret model decisions.

## Evaluation

Submissions are evaluated using the micro-averaged F1 score at the token level.

- Precision (P) = correct predicted entities ÷ all predicted entities
- Recall (R) = correct predicted entities ÷ all gold entities
- F1 = 2 × (P × R) / (P + R)

Micro-averaging means true positives, false negatives, and false positives are aggregated across all entity classes before computing precision, recall, and F1.

### Leaderboard

- **Public score:** computed on a subset of the test set (`Usage = Public`).
- **Private score:** computed on the hidden portion of the test set (`Usage = Private`).
The final ranking will be based on the Private score.

## Deliverables

- Kaggle submission (`data/submission.csv`) with predicted NER tags for each token.
- Lab notebook where you:
  - Implement and train an LSTM+Attention model.
  - Fine-tune a Transformer model.
  - Visualize attention weights.
  - Compare both models in terms of performance and interpretability.
