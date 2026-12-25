<div align="center">

<img src="frontend/public/logo.png" alt="XGBCoin logo" width="120" />

# 📈 XGBCoin

### Real-time Bitcoin price direction prediction for the next hour

An XGBoost model reads 30 technical indicators and predicts whether Bitcoin is likely to move **Bullish** or **Bearish** in the next hour — served by a FastAPI backend and shown on a live dashboard.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-classifier-EC6E33?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-Hosting-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Spaces-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**🌐 [Live Demo](https://xgbcoin-live.web.app/)** · **⚙️ [Backend API](https://alicelieselou-xgbcoin-api.hf.space/)**

</div>

---

## ✨ Features

- **🔮 Next-Hour Direction Prediction** — Bullish/Bearish probabilities for Bitcoin's next 1-hour candle, updated from live market data.
- **📊 30 Technical Indicators** — RSI, MACD, Stochastic, ADX, CCI, Williams %R, ATR, Bollinger Bands, EMA/SMA, Ichimoku, OBV, MFI, VWAP, and more, computed with pandas-ta.
- **🕯️ Live Dashboard** — Candlestick chart (TradingView Lightweight Charts), current price, indicator values, and prediction history in one view.
- **⚡ FastAPI Backend** — A lightweight Python API that loads the trained XGBoost model and serves predictions as JSON.
- **☁️ Fully Deployed** — Frontend on Firebase Hosting, backend containerized with Docker on Hugging Face Spaces.

## 🔄 How It Works

```text
Training (notebook)                          Serving (live)
───────────────────                          ──────────────
Coinbase BTC-USD hourly candles              Binance Vision BTCUSDT data
        │                                            │
        ▼                                            ▼
Feature engineering:                         30 technical indicators
30 technical indicators                              │
        │                                            ▼
        ▼                                    XGBoost model (.pkl)
XGBoost classifier                                   │
        │                                            ▼
        └────► model + feature columns ────► Bullish / Bearish probability
                                                     │
                                                     ▼
                                             Dashboard (Firebase)
```

## 🧠 Model Information

| Item | Detail |
| :--- | :--- |
| Algorithm | XGBoost classifier |
| Task | Binary classification: next-1-hour BTC direction (Bullish / Bearish) |
| Training data | ~25,000 hourly BTC-USD candles from Coinbase |
| Features | 30 technical indicators |
| Training notebook | [`notebook/XGBoost_v3_0_Mod.ipynb`](notebook/XGBoost_v3_0_Mod.ipynb) |

### Recorded evaluation (from the training notebook)

| Metric | Score |
| :--- | :--- |
| Accuracy | 0.7279 |
| Precision | ~0.61 |
| Recall | ~0.70 |
| Macro F1 | ~0.71 |
| Test set size | 4,961 samples |

> These figures are the results recorded in the training notebook's test-set evaluation. They describe historical backtest performance, not a guarantee of live prediction accuracy.

## 🔌 API Endpoints

Base URL (production): `https://alicelieselou-xgbcoin-api.hf.space`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | API root / status |
| `GET` | `/health` | Health check |
| `GET` | `/api/predict` | Latest next-hour direction prediction with probabilities |
| `GET` | `/api/history` | Recent prediction history |

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Machine Learning | XGBoost, scikit-learn, pandas, NumPy |
| Indicators | pandas-ta-classic |
| Backend | FastAPI + Uvicorn (Python 3.10, Docker) |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5.3.3 |
| Charts | TradingView Lightweight Charts 3.8.0 |
| Hosting | Firebase Hosting (frontend) · Hugging Face Spaces (backend) |
| Market Data | Coinbase (training) · Binance Vision (live inference) |

## 🗂️ Project Structure

```text
XGBCoin/
├── backend/
│   ├── app/
│   │   ├── main.py               # FastAPI app: /, /health, /api/predict, /api/history
│   │   └── model/                # Trained XGBoost model + feature columns (.pkl)
│   ├── Dockerfile                # Python 3.10, Uvicorn on port 7860 (HF Spaces)
│   ├── requirements.txt
│   └── run.py                    # Local backend runner
├── frontend/
│   ├── index.html                # Dashboard page
│   ├── css/style.css
│   ├── js/chart.js               # Chart, indicators, API calls
│   └── public/logo.png
├── notebook/
│   └── XGBoost_v3_0_Mod.ipynb    # Data prep, training, evaluation
├── firebase.json                 # Firebase Hosting config (public: frontend/)
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10+ and pip

### 1. Clone and install

```bash
git clone https://github.com/AlicelieseLou/XGBCoin.git
cd XGBCoin
pip install -r backend/requirements.txt
```

### 2. Run the backend

```bash
python backend/run.py
```

The API runs locally at `http://127.0.0.1:8000` — try `http://127.0.0.1:8000/health`.

### 3. Run the frontend

```bash
python -m http.server 5500 --directory frontend
```

Open `http://localhost:5500`.

> **Note:** `frontend/js/chart.js` currently points to the deployed production API on Hugging Face Spaces, so the local frontend shows live production predictions out of the box. To test against your local backend instead, change the API base URL in `chart.js` to `http://127.0.0.1:8000`.

### Retrain the model

Open [`notebook/XGBoost_v3_0_Mod.ipynb`](notebook/XGBoost_v3_0_Mod.ipynb) and run it end to end — it covers data collection, feature engineering, training, and evaluation, and exports the model files used by the backend.

## 🔭 Future Improvements

- Pin dependency versions in `requirements.txt` for reproducible deployments
- Align training and inference data sources (currently Coinbase vs. Binance)
- Add more algorithms/models for comparison (e.g. LightGBM, LSTM)
- Backtesting dashboard with historical prediction performance

## ⚠️ Disclaimer

XGBCoin is an **educational project**. Its predictions are statistical estimates based on historical patterns — they are **not financial advice** and cannot guarantee future prices. Cryptocurrency trading is highly volatile; never trade based solely on this tool. Always do your own research.

## 📄 License

For educational purposes.

---

<div align="center">

Built by [Wilson Leonardo](https://github.com/AlicelieseLou) 🇮🇩

</div>
