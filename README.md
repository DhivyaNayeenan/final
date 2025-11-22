TASKS TO COMPLETE
1. Create or obtain a multivariate time series dataset

Must include seasonality, trend, and noise

Preprocess the data:

Normalization

Lookback window creation (lag sequences)

Data must be suitable for sequence modeling (LSTM/GRU)

2. Implement and train a baseline forecasting model

You must choose one:

SARIMA, or

Simple MLP neural network

This baseline provides benchmark metrics:

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)

3. Build an advanced model: Seq-to-Seq with Attention

You must design, implement, and train a deep learning model using:

LSTM or GRU,

PLUS an explicit attention mechanism, such as:

Bahdanau Attention

Luong Attention

Framework allowed:

TensorFlow/Keras or

PyTorch

This model must:

Perform multi-step forecasting

Use an attention layer to highlight important timesteps/features

4. Compare Baseline vs Attention model

You must:

Plot predictions vs actual values

Analyze performance metrics (RMSE/MAE)

Extract and visualize attention weights

Explain how the model focused on different timesteps or features

Explain why the attention-based model is better (if it is)

EXPECTED DELIVERABLES
1. Fully working Python code

Must include:

Data preparation

Baseline model (SARIMA/MLP)

Advanced attention-based LSTM or GRU model

Training + evaluation code

Prediction plots

Attention visualization

2. Written technical report

Your report must describe:

The dataset

Preprocessing steps

Hyperparameter choices

Model architecture (both models)

Training details

Quantitative results (RMSE, MAE)

3. Analysis of learned attention weights

You must write an explanation showing:

How the attention mechanism behaved

Why certain timesteps or features got higher weight

How this improves forecasting

What could be optimized next
