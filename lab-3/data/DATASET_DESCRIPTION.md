# Dataset Description

This is a subset of the CIFAR dataset.

## Files

- `train.csv` - the training set.
- `test.csv` - the test set.
- `sample_submission.csv` - a sample submission file in the correct format.
- `metaData.csv` - supplemental information about the data.

## Submission File

For each `ID` in the test set, predict a probability for the `TARGET` variable.

Required CSV format:

```csv
ID,TARGET
2,0
5,0
6,0
```
