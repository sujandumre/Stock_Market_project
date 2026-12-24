#  NEPSE Stock Market Prediction System

An AI-powered stock market prediction platform that combines **Long Short-Term Memory (LSTM)** deep learning with **FinBERT-based financial sentiment analysis** to predict stock price movements in the Nepal Stock Exchange (NEPSE).

The system analyzes historical stock market data and financial news sentiment to generate predictive insights and visualize potential market trends.

##  Key Features

- **Stock Price Prediction:** Forecast future stock prices using LSTM deep learning.
- **Financial Sentiment Analysis:** Analyze financial news headlines using FinBERT.
- **Sentiment Integration:** Incorporate time-decayed news sentiment into stock predictions.
- **Historical Stock Analysis:** Analyze historical NEPSE stock price data.
- **Prediction Visualization:** Compare actual and predicted stock prices through interactive charts.
- **Multi-Stock Support:** Analyze multiple NEPSE-listed companies.

## Technologies Used

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3

**Backend**
- Node.js
- Express.js
- SQL Database

**Machine Learning & AI**
- Python
- TensorFlow / Keras
- LSTM (Long Short-Term Memory)
- FinBERT
- Pandas
- NumPy
- Scikit-learn

##  Machine Learning Approach

### LSTM – Stock Price Prediction

LSTM is used to analyze historical stock price sequences, learn temporal dependencies, and forecast future closing prices.

### FinBERT – Financial Sentiment Analysis

FinBERT extracts positive, negative, and neutral sentiment from financial news headlines.

### Sentiment Integration

Financial news sentiment scores are integrated with historical stock market features. A time-decay function reduces the influence of older news on current predictions.

## 📊 Supported NEPSE Stocks

The model was trained and evaluated using five NEPSE-listed companies:

| Symbol | Sector |
|---|---|
| ADBL | Commercial Banking |
| AHPC | Hydropower |
| BARUN | Hydropower |
| CHCL | Hydropower |
| NTC | Telecommunication |

## 📈 Model Performance

The following R² scores were obtained during model evaluation:

| Stock | R² Score |
|---|---:|
| AHPC | 0.9880 |
| BARUN | 0.9752 |
| ADBL | 0.9664 |
| NTC | 0.9628 |
| CHCL | 0.8496 |

Model performance was also evaluated using Mean Squared Error (MSE), Mean Absolute Error (MAE), and Mean Absolute Percentage Error (MAPE).



##  Installation and Setup

### Prerequisites
- Node.js and npm
- Python
- Git
- SQL Database 

### Clone Repository

```bash
git clone https://github.com/sujandumre/Stock_Market_project.git
cd Stock_Market_project
```

### Backend Setup

```bash
cd backend
npm install
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Python Environment Setup

```bash
cd python
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

##  Contributors

This project was developed collaboratively.

- **Sujan Dumre** – [GitHub](https://github.com/sujandumre)
- **Suman Dumre** = [GitHub](https://github.com/su-man-dumre)
- **Arpan Rijal** - [GitHub](https://github.com/arpanrijal)

##  Disclaimer

This project is intended for educational and research purposes only. Stock price predictions are not guaranteed to be accurate and should not be considered financial advice.
