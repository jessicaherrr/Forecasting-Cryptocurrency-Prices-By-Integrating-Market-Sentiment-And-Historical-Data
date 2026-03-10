# Forecasting-Cryptocurrency-Prices-By-Integrating-Market-Sentiment-And-Historical-Data
#Cryptocurrency Price Forecasting #Sentiment Analysis #Topic Modeling #LSTM #FinBERT
 
Author: Jessica He
 
Mentor: Dr. Sonya Zhang

Institution: California State Polytechnic University, Pomona

This repository contains the code for my research investigating whether integrating market sentiment with historical data improves cryptocurrency price forecasting accuracy. We propose a hybrid modeling framework that combines historical cryptocurrency price data with textual features extracted from financial news using FinBERT for sentiment analysis.

Our methodology systematically compares sentiment-enhanced deep learning models (LSTM) with traditional price-only benchmark models. The results provide empirical evidence that market sentiment significantly improves prediction accuracy when derived from relevant, cryptocurrency-specific news sources.

Specifically, crypto-focused news features enhance forecast performance across Bitcoin, Ethereum, and Solana, achieving MAE reductions of 66.1%, 15.3%, and 4.8%, respectively. In contrast, general financial news sentiment negatively impacts model performance.

Additionally, temporal optimization techniques -- shorter lookback windows and exponential recency weighting -- further improve Bitcoin price prediction, reducing forecasting error by 45–75% across multiple experimental runs.
