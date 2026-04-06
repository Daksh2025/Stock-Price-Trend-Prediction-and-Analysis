<div align="center">
 
```
███████╗████████╗ ██████╗  ██████╗██╗  ██╗    ██████╗ ██████╗ ███████╗██████╗ ██╗ ██████╗████████╗
██╔════╝╚══██╔══╝██╔═══██╗██╔════╝██║ ██╔╝    ██╔══██╗██╔══██╗██╔════╝██╔══██╗██║██╔════╝╚══██╔══╝
███████╗   ██║   ██║   ██║██║     █████╔╝     ██████╔╝██████╔╝█████╗  ██║  ██║██║██║        ██║   
╚════██║   ██║   ██║   ██║██║     ██╔═██╗     ██╔═══╝ ██╔══██╗██╔══╝  ██║  ██║██║██║        ██║   
███████║   ██║   ╚██████╔╝╚██████╗██║  ██╗    ██║     ██║  ██║███████╗██████╔╝██║╚██████╗   ██║   
╚══════╝   ╚═╝    ╚═════╝  ╚═════╝╚═╝  ╚═╝    ╚═╝     ╚═╝  ╚═╝╚══════╝╚═════╝ ╚═╝ ╚═════╝   ╚═╝  
```
 
### *Forecasting tomorrow's market with the power of deep learning*
 
<br>
 
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
 
<br>
 
> **Bidirectional LSTM · SVR · Random Forest · Gradient Boosting**  
> Four models, one mission — predict the closing price before the bell rings.
 
</div>
 
---
 
<br>
 
## ✦ &nbsp;What Is This?
 
A self-contained Jupyter Notebook that pulls **live stock data** from Yahoo Finance, enriches it with technical indicators, and pits a deep-learning **Bidirectional LSTM** against three battle-tested classical regressors — all to answer the eternal question:
 
&nbsp;&nbsp;&nbsp;&nbsp;📈 &nbsp;*What will the stock close at tomorrow?*
 
Each model is trained, evaluated, and visualised so you can see exactly where the neural network wins — and where it doesn't.
 
<br>
 
---
 
## ✦ &nbsp;Feature Highlights
 
<br>
 
|  | Feature | Detail |
|:---:|---|---|
| 📡 | **Live Data Pipeline** | End date auto-set to `today` — always trains on the freshest available data |
| 📊 | **Technical Indicators** | SMA-20 & SMA-50 computed and merged automatically |
| 🧠 | **Deep Learning Model** | Stacked Bidirectional LSTM with Dropout regularisation |
| 🌲 | **Classical Baselines** | SVR, Random Forest, and Gradient Boosting for fair comparison |
| 📐 | **Dual Preprocessing** | 3-D tensors for LSTM · Flattened 2-D arrays for classical models |
| 📉 | **Rich Metrics** | RMSE, MAE, and Directional Accuracy per model |
| 🔭 | **Next-Day Forecast** | Predicts the next trading session's closing price |
 
<br>
 
---
 
## ✦ &nbsp;Tech Stack
 
<br>
 
```
📦 Dependencies
│
├── yfinance          →  OHLCV market data via Yahoo Finance
├── pandas            →  Data wrangling & time-series handling  
├── numpy             →  Numerical operations & array magic
├── matplotlib        →  Actual vs. Predicted visualisations
├── scikit-learn      →  SVR · Random Forest · Gradient Boosting · MinMaxScaler
└── tensorflow/keras  →  Bidirectional LSTM architecture
```
 
<br>
 
---
 
## ✦ &nbsp;Getting Started
 
<br>
 
**① &nbsp;Clone the repo**
```bash
git clone https://github.com/your-username/stock-predict.git
cd stock-predict
```
 
**② &nbsp;Create a virtual environment** *(recommended)*
```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```
 
**③ &nbsp;Install dependencies**
```bash
pip install yfinance pandas numpy matplotlib scikit-learn tensorflow
```
 
**④ &nbsp;Launch the notebook**
```bash
jupyter notebook Code_for_the_Model.ipynb
```
 
> Run all cells top-to-bottom. The full pipeline — download → engineer → train → evaluate → forecast — runs automatically.
 
<br>
 
---
 
## ✦ &nbsp;Model Architecture
 
<br>
 
### 🧠 &nbsp;Bidirectional LSTM
 
```
Input  →  (60 timesteps × 6 features)
           │
           ▼
    ┌─────────────────────────────┐
    │  Bidirectional LSTM  ×128   │  ← reads sequence forwards & backwards
    └─────────────────────────────┘
           │  Dropout 0.3
           ▼
    ┌─────────────────────────────┐
    │  Bidirectional LSTM  ×128   │
    └─────────────────────────────┘
           │  Dropout 0.3
           ▼
    ┌─────────────────────────────┐
    │       Dense  ×1             │  ← predicted Close price (scaled)
    └─────────────────────────────┘
 
Optimizer : Adam    Loss : MSE    Epochs : 200    Batch : 64
```
 
<br>
 
### 🌲 &nbsp;Classical Regressors
 
Input shape for all three: `(3086 samples × 360 features)` — 60 timesteps × 6 features, flattened.
 
| Model | Key Settings |
|---|---|
| **SVR** | `kernel = 'rbf'` |
| **Random Forest** | `n_estimators = 100` · `random_state = 42` |
| **Gradient Boosting** | `n_estimators = 100` · `random_state = 42` |
 
<br>
 
---
 
## ✦ &nbsp;Evaluation Metrics
 
<br>
 
```
┌──────────────────────┬────────────────────────────────────────────────────────┐
│  RMSE                │  Root Mean Squared Error (USD) — punishes big misses   │
├──────────────────────┼────────────────────────────────────────────────────────┤
│  MAE                 │  Mean Absolute Error (USD) — average daily miss size   │
├──────────────────────┼────────────────────────────────────────────────────────┤
│  Directional Acc.    │  % of days where predicted up/down direction matched   │
└──────────────────────┴────────────────────────────────────────────────────────┘
```
 
<br>
 
---
 
## ✦ &nbsp;Configuration
 
Tweak these constants at the top of the notebook to experiment with any stock:
 
```python
SEQUENCE_LENGTH = 60            # Lookback window (trading days)
TICKER_SYMBOL   = "AAPL"        # Any valid Yahoo Finance ticker
START_DATE      = "2013-01-01"  # Historical start date
END_DATE        = date.today()  # Always uses today automatically
```
 
> **Try it with:** `MSFT` · `TSLA` · `GOOGL` · `NVDA` · `BTC-USD`
 
<br>
 
---
 
## ✦ &nbsp;Project Structure
 
```
stock-predict/
│
├── 📓  Code_for_the_Model.ipynb   ← everything lives here
└── 📄  README.md
```
 
<br>
 
---
 
<div align="center">
 
### ⚠️ &nbsp;Disclaimer
 
*This project is built for **educational and research purposes only**.  
Predictions made by this model should **never** be used as financial advice  
or as a basis for real investment decisions.  
Past performance is not indicative of future results.*
 
<br>
 
---
 
*Made with* ❤️ *and way too many training epochs*
 
</div>
