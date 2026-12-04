# Dataset Description

The dataset for this competition (both `train` and `test`) was generated from a deep learning model trained on the [Podcast Listening Time Prediction](https://www.kaggle.com/datasets/ysthehurricane/podcast-listening-time-prediction-dataset) dataset. Feature distributions are close to, but not exactly the same, as the original. Feel free to use the original dataset as part of this competition, both to explore differences as well as to see whether incorporating the original in training improves model performance.

## Files

- `train.csv` - the training dataset; `Listening_Time_minutes` is the target.
- `test.csv` - the test dataset; your objective is to predict the `Listening_Time_minutes` for each row.
- `sample_submission.csv` - a sample submission file in the correct format.

## Submission File

For each `id` in the test set, you must predict the `Listening_Time_minutes` of the podcast. The file should contain a header and have the following format:

```csv
id,Listening_Time_minutes
750000,45.437
750001,45.437
750002,45.437
```
