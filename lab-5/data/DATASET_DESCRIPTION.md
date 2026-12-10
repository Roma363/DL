# Dataset Description

The dataset used in this lab is the CoNLL-2003 English Named Entity Recognition (NER) dataset, originally released for the CoNLL-2003 shared task. It contains newswire text annotated with four types of named entities:

- `PER` – Person
- `LOC` – Location
- `ORG` – Organization
- `MISC` – Miscellaneous entities
- `O` – Tokens outside of named entities

The dataset is tokenized, with one word per line and sentences separated by blank lines. Each token is annotated with its corresponding entity tag using the IOB format (Inside–Outside–Beginning). For simplicity in this lab, we use the flat label set `{O, PER, LOC, ORG, MISC}`.

## Files

- `train.csv` - the training set
- `test.csv` - the test set
- `sample_submission.csv` - a sample submission file in the correct format
- `metaData.csv` - supplemental information about the data

## Columns

- `example_id` - definition of `example_id`
- `feature_1` - definition of `feature_1`
- etc.
