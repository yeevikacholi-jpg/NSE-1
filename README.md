# HFT Strategy Project

An end-to-end ML-based trading strategy following the 8-step pipeline
from your lecture, using data from Screener.in.

## Setup (new virtual environment — as required)

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run the pipeline step by step

```bash
# Step 3 — Collect data from Screener.in
python data_collector.py

# Step 4 — Clean, engineer features, generate charts
python feature_engineer.py
# Opens data/chart.html in your browser for EDA

# Step 5 — Train the RL model (~2 min on CPU)
python train_model.py

# Step 6 & 7 — Backtest + metrics
python backtest.py

# Step 8 — Launch the web UI
python app.py
# Open http://127.0.0.1:5000
```

## File structure

```
hft_strategy/
├── config.py              # Project settings
├── data_collector.py      # Step 3: Screener.in scraper
├── feature_engineer.py    # Step 4: cleaning + TA features + charts
├── train_model.py         # Step 5: Gymnasium env + PPO training
├── backtest.py            # Step 6+7: simulation + metrics
├── app.py                 # Step 8: Flask dashboard
├── requirements.txt
├── data/                  # Created at runtime
│   ├── prices.csv
│   ├── features.csv
│   ├── chart.html
│   ├── backtest_results.csv
│   └── trade_log.csv
└── models/
    └── ppo_hft.zip        # Saved after training
```

## Changing the stock

Edit `config.py` → `"ticker": "INFY"` (any Screener.in symbol).

## Notes
- Screener.in provides daily OHLCV data. True HFT requires a broker
  WebSocket (Zerodha Kite, Upstox, etc.) for tick-level feeds.
- This project is for educational purposes only — not financial advice.
