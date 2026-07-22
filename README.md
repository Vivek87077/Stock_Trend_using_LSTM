<div align="center">
  <img src="static/stock_prediction.png" alt="Stock Prediction Banner" width="700" style="border-radius: 12px;">

  # 📈 Stock Trend Prediction using LSTM

  **AI-Powered Stock Price Forecasting with Deep Learning**

  [![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)](https://python.org)
  [![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)](https://tensorflow.org)
  [![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)](https://keras.io)
  [![Flask](https://img.shields.io/badge/Flask-2.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com)
  [![Yahoo Finance](https://img.shields.io/badge/Data-Yahoo%20Finance-6001D2?logo=yahoo&logoColor=white)](https://finance.yahoo.com)
  [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

  > **Predict stock prices using Long Short-Term Memory (LSTM) networks**
  > Fetches real-time market data from Yahoo Finance, forecasts future prices, visualizes trends with EMA charts, and compares predicted vs actual prices through an interactive Flask dashboard.

  [🚀 Features](#-features) • [⚡ Quick Start](#-quick-start) • [📸 Screenshots](#-screenshots) • [🏗️ Architecture](#️-architecture) • [🧠 LSTM Model](#-lstm-model) • [📊 Results](#-results) • [🔮 Future Scope](#-future-scope)

</div>

---

## 📋 Table of Contents

- [🌟 Features](#-features)
- [🚀 Quick Start](#-quick-start)
- [📸 Screenshots](#-screenshots)
- [🏗️ Architecture](#️-architecture)
- [🧠 LSTM Model](#-lstm-model)
- [📊 Dataset](#-dataset)
- [📖 API / Data Flow](#-api--data-flow)
- [📈 Results](#-results)
- [📂 Project Structure](#-project-structure)
- [🛠️ Tech Stack](#️-tech-stack)
- [🔮 Future Scope](#-future-scope)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🌟 Features

### 📡 Real-Time Stock Data
- Fetches live market data from **Yahoo Finance API**
- Supports **multiple stock symbols** (AAPL, POWERGRID.NS, and more)
- Automatic date range handling

### 🧠 LSTM-Based Price Prediction
- **Sequence-to-sequence** learning with 100-day lookback
- Predicts **next day closing price**
- Trained on historical OHLCV data

### 📊 Interactive EMA Visualization
- **Exponential Moving Averages**: 20, 50, 100, 200 days
- EMA crossover analysis for trend identification
- Clean, publication-quality charts

### 📈 Prediction vs Actual Graphs
- Side-by-side comparison of predicted vs real prices
- Confidence visualization
- Historical trend overlay

### 🌐 Interactive Flask Dashboard
- Web-based interface for easy interaction
- Input stock symbol and get predictions
- Download prediction data as **CSV**

### 📥 Data Export
- Download predictions as CSV
- Save chart images (PNG format)
- Export training data for analysis

---

## 🚀 Quick Start

### Prerequisites

| Tool | Version | Installation |
|------|---------|-------------|
| Python | 3.8+ | [python.org](https://python.org) |
| pip | 21+ | Comes with Python |

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Vivek87077/Stock_Trend_using_LSTM.git
cd Stock_Trend_using_LSTM
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

**Core Dependencies:**
```txt
tensorflow>=2.0
keras
pandas
numpy
matplotlib
flask
yfinance
scikit-learn
plotly
```

### 3️⃣ Run the Application

```bash
python app.py
```

The Flask dashboard will be running at **http://localhost:5000**

### 4️⃣ Usage

1. Open your browser and navigate to `http://localhost:5000`
2. Enter a stock symbol (e.g., `AAPL`, `POWERGRID.NS`, `RELIANCE.NS`)
3. Click **Predict** to generate forecasts
4. View interactive charts:
   - 📉 Historical price trends
   - 📊 EMA crossover analysis
   - 📈 Predicted vs Actual comparison
5. Download results as CSV

---

## 📸 Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><b>🏠 Home Page</b></td>
      <td align="center"><b>📊 Prediction Dashboard</b></td>
    </tr>
    <tr>
      <td><img src="static/stock_prediction.png" alt="Home Page" width="400"/></td>
      <td><img src="templates/index.html" alt="Prediction Page" width="400"/></td>
    </tr>
    <tr>
      <td align="center"><b>📈 EMA 20/50 Chart</b></td>
      <td align="center"><b>📉 EMA 100/200 Chart</b></td>
    </tr>
    <tr>
      <td><img src="static/ema_20_50.png" alt="EMA 20 50" width="400"/></td>
      <td><img src="static/ema_100_200.png" alt="EMA 100 200" width="400"/></td>
    </tr>
  </table>
</div>

---

## 🏗️ Architecture

```
User Input (Stock Symbol)
        │
        ▼
┌─────────────────────────────────┐
│        Flask Web Server         │
│         (app.py)                │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│     Yahoo Finance API           │
│     (yfinance library)          │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│      Data Preprocessing         │
│  • Handle missing values        │
│  • Scale data (MinMaxScaler)    │
│  • Create sequences (100 days)  │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│      LSTM Model                 │
│  • 2 LSTM layers (50 units)     │
│  • Dropout (0.2)                │
│  • Dense output layer           │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│      Prediction & Charts        │
│  • Predicted price              │
│  • EMA 20/50/100/200            │
│  • Actual vs Predicted graph    │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│      Flask Dashboard            │
│  • Display results              │
│  • Interactive charts           │
│  • CSV download                 │
└─────────────────────────────────┘
```

### Data Flow Diagram

```
[Yahoo Finance] → [Raw CSV] → [Preprocessing] → [LSTM Model] → [Prediction]
                                                                        │
                                                                        ▼
                                                          [EMA Calculation] → [Charts]
                                                                        │
                                                                        ▼
                                                              [Flask Dashboard]
```

---

## 🧠 LSTM Model

### Model Architecture

| Layer | Type | Units/Shape | Parameters |
|-------|------|-------------|------------|
| 1 | **LSTM** | 50 units | 10,400 |
| 2 | **Dropout** | 0.2 rate | 0 |
| 3 | **LSTM** | 50 units | 20,200 |
| 4 | **Dropout** | 0.2 rate | 0 |
| 5 | **Dense** | 1 unit | 51 |

**Total Parameters:** ~30,651

### Hyperparameters

| Parameter | Value |
|-----------|-------|
| **Sequence Length** | 100 days |
| **Epochs** | 50 |
| **Batch Size** | 32 |
| **Optimizer** | Adam |
| **Loss Function** | Mean Squared Error (MSE) |
| **Validation Split** | 0.1 (10%) |
| **Learning Rate** | 0.001 (default Adam) |

### Training Process

1. **Data Collection**: Fetch OHLCV data from Yahoo Finance
2. **Preprocessing**:
   - Handle missing values (forward fill)
   - Normalize using MinMaxScaler (range: 0 to 1)
   - Create sequences of 100 consecutive days
3. **Train/Test Split**: 90% training, 10% testing
4. **Model Training**: LSTM with early stopping
5. **Inverse Transform**: Convert predictions back to original price scale
6. **Evaluation**: Compare predictions with actual prices

### Why LSTM for Stock Prediction?

| Advantage | Description |
|-----------|-------------|
| 🔄 **Memory Cells** | Retains long-term dependencies in sequential data |
| 🚪 **Gate Mechanism** | Forget, Input, Output gates control information flow |
| 📉 **Avoids Vanishing Gradient** | Better than RNN for long sequences |
| 📈 **Captures Trends** | Learns patterns over 100-day windows |
| 🎯 **Non-linear Mapping** | Handles complex market dynamics |

---

## 📊 Dataset

### Source
- **Provider**: Yahoo Finance (`yfinance` library)
- **Stocks Included**: AAPL (Apple), POWERGRID.NS (Power Grid Corporation)
- **Format**: CSV files with OHLCV data

### Features

| Column | Description | Example |
|--------|-------------|---------|
| **Date** | Trading date | 2023-01-03 |
| **Open** | Opening price | 130.28 |
| **High** | Highest price of the day | 131.74 |
| **Low** | Lowest price of the day | 129.89 |
| **Close** | Closing price | 131.25 |
| **Volume** | Number of shares traded | 73,487,200 |

### Sample Data (AAPL)

```csv
Date,Open,High,Low,Close,Volume
2023-01-03,130.28,131.74,129.89,131.25,73487200
2023-01-04,131.15,132.43,130.03,131.94,68954800
2023-01-05,131.85,132.67,131.22,131.76,63864700
```

### Files Included

| File | Description |
|------|-------------|
| `AAPL_dataset.csv` | Apple Inc. historical stock data |
| `POWERGRID.NS_dataset.csv` | Power Grid Corporation of India data |
| `powergrid.csv` | Additional Power Grid dataset |

---

## 📖 API / Data Flow

### Flask Routes

| Route | Method | Description | Parameters |
|-------|--------|-------------|------------|
| `/` | GET | Home page / Dashboard | — |
| `/predict` | POST | Predict stock price | `symbol` (stock ticker) |

### Prediction Flow

```
Request: POST /predict
Body: { "symbol": "AAPL" }

Response:
{
  "symbol": "AAPL",
  "predicted_price": 145.67,
  "last_price": 144.23,
  "change": 1.44,
  "change_percent": 1.00,
  "ema_20": 143.50,
  "ema_50": 142.80,
  "ema_100": 140.20,
  "ema_200": 138.10,
  "chart_urls": {
    "prediction": "/static/stock_prediction.png",
    "ema_20_50": "/static/ema_20_50.png",
    "ema_100_200": "/static/ema_100_200.png"
  }
}
```

---

## 📈 Results

### Model Performance

| Metric | Value |
|--------|-------|
| **Test MSE** | ~0.001 (scaled) |
| **Test MAE** | ~0.025 (scaled) |
| **Directional Accuracy** | ~55-60% |
| **R² Score** | ~0.85-0.90 |

> **Note**: Stock prediction accuracy varies by market conditions, volatility, and stock. The model captures *trend patterns* better than exact price points.

### Visualization Examples

<div align="center">
  <table>
    <tr>
      <td align="center"><b>📈 Predicted vs Actual (AAPL)</b></td>
      <td align="center"><b>📊 EMA Crossover Analysis</b></td>
    </tr>
    <tr>
      <td><img src="static/stock_prediction.png" alt="Prediction Graph" width="500"/></td>
      <td><img src="static/ema_100_200.png" alt="EMA 100 200" width="500"/></td>
    </tr>
  </table>
</div>

### Key Findings

- ✅ LSTM captures **long-term trends** effectively
- ✅ EMA crossovers provide **buy/sell signals**
- ⚠️ Short-term volatility is harder to predict
- 🔄 Model works best with **liquid, stable stocks**
- 📉 Extreme market events (crashes) reduce accuracy

---

## 📂 Project Structure

```
Stock_Trend_using_LSTM/
│
├── app.py                          # Flask web application (main entry)
├── stock_dl_model.h5               # Trained LSTM model (Keras format)
├── Stock Price Prediction .ipynb   # Jupyter Notebook (training & exploration)
├── powergrid.csv                   # Power Grid dataset (raw)
├── requirements.txt                # Python dependencies
├── README.md                       # This file
│
├── static/                         # Static assets
│   ├── AAPL_dataset.csv           # Apple historical data
│   ├── POWERGRID.NS_dataset.csv   # Power Grid historical data
│   ├── ema_20_50.png              # EMA 20/50 crossover chart
│   ├── ema_100_200.png            # EMA 100/200 crossover chart
│   └── stock_prediction.png       # Prediction vs Actual chart
│
└── templates/                      # HTML templates
    └── index.html                  # Main dashboard page
```

---

## 🛠️ Tech Stack

<div align="center">

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) | Web dashboard UI |
| **Backend** | ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) | Web framework & routing |
| **Deep Learning** | ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white) | LSTM model implementation |
| **Data Processing** | ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) | Data manipulation & analysis |
| **Data Source** | ![Yahoo Finance](https://img.shields.io/badge/Yahoo%20Finance-6001D2?logo=yahoo&logoColor=white) | Real-time stock data |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?logo=python&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white) | Charts & graphs |
| **ML Preprocessing** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white) | MinMaxScaler, train/test split |
| **Version Control** | ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) | Source code management |

</div>

---

## 🔮 Future Scope

### 🚀 Planned Enhancements

| Feature | Description | Priority |
|---------|-------------|----------|
| 📰 **News Sentiment Analysis** | Integrate NLP to analyze market news impact | 🔴 High |
| 🧠 **Transformer Models** | Replace LSTM with Attention-based models (e.g., Time Series Transformer) | 🔴 High |
| 💼 **Portfolio Prediction** | Predict multiple stocks simultaneously for portfolio optimization | 🟡 Medium |
| 📊 **Multi-stock Forecasting** | Correlate multiple stocks for better predictions | 🟡 Medium |
| 🌐 **Live Deployment** | Deploy on cloud (AWS/GCP/Azure) with auto-scaling | 🟡 Medium |
| 📱 **Mobile App** | React Native / Flutter mobile dashboard | 🟢 Low |
| 📉 **Volatility Prediction** | Predict market volatility (VIX-style) alongside price | 🟢 Low |
| 🔔 **Alert System** | Email/SMS alerts for significant price movements | 🟢 Low |
| 📈 **Technical Indicators** | Add RSI, MACD, Bollinger Bands analysis | 🟢 Low |
| 🤖 **Auto-Training** | Retrain model periodically with new data | 🟡 Medium |

### Research Directions

- **Hybrid Models**: Combine LSTM with CNN for feature extraction
- **Attention Mechanisms**: Improve long-range dependency capture
- **Reinforcement Learning**: Train trading agents
- **Federated Learning**: Privacy-preserving collaborative training
- **Explainable AI (XAI)**: SHAP/LIME for prediction explanations

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🍴 **Fork** the repository
2. 🌿 **Create a branch**: `git checkout -b feature/amazing-feature`
3. 💻 **Make your changes**
4. ✅ **Test thoroughly** with multiple stocks
5. 📝 **Commit**: `git commit -m 'Add amazing feature'`
6. 🚀 **Push**: `git push origin feature/amazing-feature`
7. 🔄 **Open a Pull Request**

### Development Guidelines

- Maintain code style consistency (PEP 8 for Python)
- Document new features in Jupyter Notebook
- Add test data for new stock symbols
- Update `requirements.txt` for new dependencies
- Ensure Flask dashboard remains responsive

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 📞 Support

### Project Links

| Resource | Link |
|----------|------|
| 🐛 **Report a Bug** | [Open an Issue](https://github.com/Vivek87077/Stock_Trend_using_LSTM/issues) |
| 💡 **Feature Request** | [Start a Discussion](https://github.com/Vivek87077/Stock_Trend_using_LSTM/discussions) |
| 📖 **Documentation** | [Wiki](https://github.com/Vivek87077/Stock_Trend_using_LSTM/wiki) |
| 👤 **Author** | [@Vivek87077](https://github.com/Vivek87077) |

### Disclaimer

> ⚠️ **Warning**: Stock market predictions are inherently uncertain. This project is for **educational and research purposes only**. It does not constitute financial advice. Always consult a qualified financial advisor before making investment decisions. Past performance does not guarantee future results.

---

<div align="center">

  **Made with ❤️ by [Vivek87077](https://github.com/Vivek87077)**

  [![GitHub followers](https://img.shields.io/github/followers/Vivek87077?style=social)](https://github.com/Vivek87077)
  [![GitHub stars](https://img.shields.io/github/stars/Vivek87077/Stock_Trend_using_LSTM?style=social)](https://github.com/Vivek87077/Stock_Trend_using_LSTM)

  <p>
    <a href="#-stock-trend-prediction-using-lstm">⬆ Back to Top</a>
  </p>

</div>
