# Overview

Learn how to build, train, and analyze Recurrent Neural Networks (RNNs) for sequence data.

Students will:

- Implement an RNN-based model (SimpleRNN, LSTM, or GRU).
- Apply it to a sequence dataset (time series or text).
- Compare different RNN variants.
- Visualize hidden states to understand what the model learns.

## Tasks

### Baseline Model

- Implement a vanilla RNN with one hidden layer.
- Train for sequence prediction.
- Track loss and (if classification) accuracy.

### Compare Architectures

- Replace vanilla RNN with GRU and LSTM.
- Train each and compare convergence and performance.
- Discuss which variant works best and why.

## Grading

- 50% submission
- 50% code and answers to the questions

## Evaluation

Submissions are scored on **Root Mean Squared Error (RMSE)** between the predicted value $\hat{y}_i$ and the original value $y_i$ for each instance $i$:

$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

## Submission File

For each `id` in the test set, you must predict the `Listening_Time_minutes` of the podcast. The file should contain a header and have the following format:

```csv
id,Listening_Time_minutes
750000,45.437
750001,45.437
750002,45.437
```
