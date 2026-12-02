# Overview

In this lab, you will train and evaluate small neural networks on a subset of the CIFAR dataset, comparing optimization algorithms, regularization techniques, normalization layers, and learning rate schedules across both feed-forward and convolutional architectures.

## Tasks

- Compare optimization algorithms (e.g., SGD, Adam, RMSProp) on training a small neural network.
- Implement regularization techniques (e.g., L1, L2, Dropout) to reduce overfitting.
- Analyze the impact of learning rate schedules (e.g., step decay, cosine annealing).
- Use visualizations to track model performance (loss curves, training vs. validation accuracy).
- Implement both a feed-forward neural network and a CNN solution (without either of them, the lab will not be considered done).
- Add normalization layers.

## Allowed Tools

- PyTorch or TensorFlow

## Evaluation

Submissions are evaluated on **area under the ROC curve (ROC AUC)** between the predicted probability and the observed target.

## Submission File

For each `ID` in the test set, predict a probability for the `TARGET` variable.

Required CSV format:

```csv
ID,TARGET
2,0
5,0
6,0
```
