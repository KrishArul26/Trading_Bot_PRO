# ✨ Features & Capabilities

**Trading Bot PRO** is packed with features designed to give traders an edge.

## 🤖 Automated Trading
*   **24/7 Operation**: Runs continuously on a server, never missing a market move.
*   **Multi-Pair Support**: Monitors and trades many Forex pairs simultaneously through the OANDA broker API.

## 🛡️ Risk Management
*   **Stop-Loss & Take-Profit**: Every trade is placed with a stop-loss and take-profit level.
*   **Position Sizing**: Calculates the exact amount to buy/sell based on account equity and risk tolerance.

## 🧠 AI & Sentiment Analysis
*   **Local LLM Integration**: Powered by **Ollama** running **Llama 3.2 (1B)** for privacy-focused, offline inference.
*   **News Sentiment**: Analyzes financial headlines in real-time to gauge market mood (Positive/Negative/Neutral).
*   **Few-Shot Prompting**: Uses advanced prompting techniques to ensure high accuracy in financial context classification.

## 📊 Analytics & Reporting
*   **Real-time Dashboard**: (Optional web interface) Displays current positions, open orders, and account balance.
*   **Performance Logging**: Detailed logs of every decision made by the bot for backtesting and auditing.
*   **Notification System**: Sends Telegram alerts for trade activity.

## 🔧 Configuration
*   **YAML-based Config**: Easy-to-read configuration file to adjust:
    *   Trading Pairs
    *   Timeframes (1m, 5m, 1h, 4h, 1d)
    *   Strategy Parameters (RSI thresholds, MA periods)
    *   API Keys (securely managed)

## 🧪 Backtesting
*   **Historical Simulation**: Run strategies against historical data to verify performance before going live.
*   **Metrics**: Generates reports including Max Drawdown, Win Rate, and Profit Factor.
