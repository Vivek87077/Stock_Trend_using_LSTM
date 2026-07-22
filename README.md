📈 Stock Trend Prediction using LSTM

AI-powered Stock Trend Prediction using Deep Learning (LSTM) that fetches
real-time market data from Yahoo Finance, predicts future stock prices,
visualizes trends with EMA charts, and compares predicted vs actual prices
through an interactive Flask dashboard.

----------------------------------------------------

📋 Table of Contents

🚀 Features
⚡ Quick Start
📸 Screenshots
🏗️ Architecture
🧠 LSTM Model
📊 Dataset
📖 API / Data Flow
📈 Results
📂 Project Structure
🛠️ Tech Stack
🔮 Future Scope
🤝 Contributing
📄 License

----------------------------------------------------

🌟 Features

• Real-time stock data from Yahoo Finance
• LSTM-based stock price prediction
• EMA (20/50/100/200) visualization
• Prediction vs Actual graphs
• Interactive Flask dashboard
• Download prediction data as CSV
• Support for multiple stock symbols

----------------------------------------------------

🧠 Model

Algorithm:
Long Short-Term Memory (LSTM)

Framework:
TensorFlow + Keras

Sequence Length:
100 Days

Input Features:
OHLCV

Output:
Next Stock Price

----------------------------------------------------

📊 Dataset

Source:
Yahoo Finance (yfinance)

Features

Open
High
Low
Close
Volume

----------------------------------------------------

📸 Screenshots

(Home)

(Prediction Page)

(EMA Chart)

(Prediction Graph)

----------------------------------------------------

🏗️ Architecture

User
↓

Flask

↓

Yahoo Finance API

↓

Preprocessing

↓

LSTM Model

↓

Prediction

↓

Visualization

----------------------------------------------------

📂 Project Structure

Stock-Trend-Prediction/

app.py

model/

dataset/

templates/

static/

requirements.txt

README.md

----------------------------------------------------

🛠️ Tech Stack

Python

TensorFlow

Keras

LSTM

Pandas

NumPy

Flask

Matplotlib

Plotly

Scikit-learn

Yahoo Finance API

Git

----------------------------------------------------

📈 Results

• Historical stock trend visualization

• EMA Analysis

• Actual vs Predicted comparison

• Real-time stock prediction

----------------------------------------------------

🔮 Future Scope

• News Sentiment Analysis

• Transformer Models

• Portfolio Prediction

• Multi-stock Forecasting

• Live Deployment
