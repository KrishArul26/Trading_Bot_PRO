# 🧠 Trading Strategies

The bot employs a hybrid approach, combining classical technical analysis with cutting-edge deep learning models.

## 📈 Technical Analysis Strategies

### 1. Parabolic SAR (PSAR) Trend Following
*   **Concept**: Uses the Parabolic Stop and Reverse (SAR) indicator to determine the direction of the trend.
*   **Logic**:
    *   **Buy**: When price crosses above the PSAR dots.
    *   **Sell**: When price crosses below the PSAR dots.
*   **Filter**: Often combined with ADX (Average Directional Index) to ensure the trend is strong enough.

### 2. SuperTrend
*   **Concept**: A trend-following indicator based on Average True Range (ATR).
*   **Logic**: clearly identifies buy/sell zones and provides dynamic support/resistance levels. Excellent for capturing large market moves.

### 3. UT Bot Alert
*   **Concept**: A popular volatility-based strategy.
*   **Logic**: Uses ATR and Key Value to detect changes in volatility and trend direction, generating clean entry and exit signals.

### 4. Candlestick Pattern Recognition
*   **Concept**: Identifies specific price patterns that predict future movements.
*   **Patterns Detected**:
    *   Engulfing (Bullish/Bearish)
    *   Doji (Indecision)
    *   Hammer / Shooting Star
    *   Morning / Evening Star

---

## 🤖 Deep Learning / AI Models

The bot integrates advanced AI models to predict price movements, serving as a "confirmation" layer for technical strategies or as a standalone signal.

### 1. LSTM (Long Short-Term Memory)
*   **Type**: Recurrent Neural Network (RNN).
*   **Application**: Time-series forecasting.
*   **Input**: Sequence of past Close prices, Volume, and Technical Indicators.
*   **Output**: Predicted Close price for the next timeframe.
*   **Advantage**: Capable of learning long-term dependencies and patterns in market data that are invisible to standard indicators.

### 2. CNN (Convolutional Neural Network)
*   **Type**: Deep Neural Network.
*   **Application**: Pattern recognition in time-series data (treated as 1D images).
*   **Advantage**: Excellent at detecting local patterns and features in short-term price action.

### 3. Linear Regression & ML
*   **Application**: Feature-based prediction.
*   **Features**: ATR, RSI, VWAP, etc.
*   **Goal**: Predict the probability of price increasing vs. decreasing in the next N periods.
