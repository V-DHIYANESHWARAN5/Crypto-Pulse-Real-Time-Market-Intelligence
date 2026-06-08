# Create README.md content
readme_content = """# 📈 Live Crypto Pulse: Real‑Time Market Intelligence

A real‑time cryptocurrency monitoring system that fetches live prices, stores them in MongoDB Atlas, runs advanced aggregations, and generates AI‑powered market insights using Google Gemini.

## ✨ What Makes This Different

- **Live data** from CoinGecko API (free, no key needed)
- **Cloud database** (MongoDB Atlas) – no local setup
- **Real‑time aggregations** (latest prices, volatility, market cap rankings)
- **AI commentary** from Gemini – turns raw numbers into human insights
- **Runs entirely in Google Colab** – zero infrastructure

## 🛠️ How It Works

1. Every minute (or once, as configured) the script fetches current prices for Bitcoin, Ethereum, Solana, Cardano, Dogecoin.
2. Data is stored in MongoDB Atlas with timestamp, price, market cap, and 24h change.
3. MongoDB aggregation pipelines compute:
   - Latest price & 24h change per coin
   - Price volatility (standard deviation)
   - Highest market cap coin
4. Gemini API receives the latest summary and produces a short, investor‑friendly market insight.
5. All results are displayed as clean tables and text.

## 🚀 Run It Yourself (Google Colab)

1. Copy the notebook cell code from the repository.
2. Add two secrets in Colab:
   - `MONGODB_URI` – your MongoDB Atlas connection string
   - `GOOGLE_API_KEY` – your Gemini API key
3. Run the cell.

## 📊 Sample Output
