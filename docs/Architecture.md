# 🏛️ System Architecture

This document outlines the high-level architecture of the **Trading Bot PRO** system, illustrating how different components interact to enable automated trading.

## 🧩 High-Level Design

The system is designed with a modular architecture, separating data ingestion, strategy execution, and trade management. This ensures scalability and ease of maintenance.

```mermaid
graph TD
    subgraph "External World"
        Exchange[("📉 Crypto/Stock Exchange")]
        News[("📰 News Sources")]
    end

    subgraph "Trading Bot Core"
        DataFeed["📡 Data Feed Handler"]
        StrategyEngine["⚙️ Strategy Engine"]
        RiskManager["🛡️ Risk Manager"]
        OrderExecutor["⚡ Order Executor"]
        DB[("💾 Local Database / Logs")]
    end

    Exchange <-->|API| DataFeed
    Exchange <-->|API| OrderExecutor
    News -->|API| DataFeed

    DataFeed -->|Market Data| StrategyEngine
    StrategyEngine -->|Signals| RiskManager
    RiskManager -->|Validated Orders| OrderExecutor
    
    DataFeed --> DB
    OrderExecutor --> DB
```

## 🔄 Data Flow

1.  **Data Ingestion**: The `Data Feed Handler` connects to exchange APIs (via WebSocket or REST) to fetch real-time price data (candles, ticker info) and potentially news sentiment data.
2.  **Analysis & Signal Generation**:
    *   The `Strategy Engine` processes this data.
    *   It runs multiple strategies in parallel (e.g., Technical Indicators, AI Models).
    *   When conditions are met, a "Buy" or "Sell" signal is generated.
3.  **Risk Assessment**:
    *   The signal is passed to the `Risk Manager`.
    *   It checks account balance, current exposure, and calculates position size based on configured risk parameters (e.g., max 2% risk per trade).
    *   It attaches Stop-Loss and Take-Profit levels.
4.  **Execution**:
    *   The `Order Executor` formats the order and sends it to the exchange.
    *   It monitors the order status (Filled, Partially Filled, Rejected) and updates the local state.

## 🧠 Component Breakdown

### 1. Strategy Engine
The heart of the bot. It is designed to be plug-and-play, allowing new strategies to be added without modifying the core loop.

```mermaid
classDiagram
    class Strategy {
        +analyze(data)
        +generate_signal()
    }
    class TechnicalStrategy {
        +calculate_indicators()
    }
    class AIStrategy {
        +predict_price()
    }
    
    Strategy <|-- TechnicalStrategy
    Strategy <|-- AIStrategy
```

### 2. Deep Learning Module
A specialized component for AI-driven strategies.
*   **Preprocessing**: Normalizes data, handles missing values, and creates sliding window sequences.
*   **Inference**: Runs pre-trained models (LSTM/CNN) to forecast future price movements.
*   **Training**: (Offline) Periodically retrains models on new data to adapt to changing market conditions.
