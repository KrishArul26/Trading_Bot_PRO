# 🏛️ System Architecture

This document outlines the high-level architecture of **`@Trading_Bot_PRO`**, showing how data flows through the system and how major components interact.

---

## 🧩 High-Level Design

The system is built as a **modular pipeline**:
- **Data layer**: historical + live data ingestion and preprocessing.
- **Intelligence layer**: strategies, ML models, and sentiment analysis.
- **Execution layer**: risk management, order routing, and trade lifecycle.
- **Interface layer**: REST API and React dashboard.

```mermaid
graph TD
    subgraph "External World"
        Exchange[("📉 Broker / Exchange (e.g., OANDA)")]
        News[("📰 News & Macro Sources")]
    end

    subgraph "Local AI Services"
        Ollama[("🦙 Ollama (Local LLM)")]
    end

    subgraph "Trading Bot Core"
        DataFeed["📡 Data Feed Handler"]
        Preproc["🧪 Feature & Data Preprocessor"]
        SentimentAgent["🧠 Sentiment Agent"]
        StrategyEngine["⚙️ Strategy Engine"]
        RiskManager["🛡️ Risk Manager"]
        OrderExecutor["⚡ Order Executor"]
        LogDB[("💾 Logs / Trade History")]
    end

    subgraph "Presentation Layer"
        API["🌐 Flask REST API"]
        UI["📊 React Frontend Dashboard"]
    end

    Exchange <-->|Price, Orders| DataFeed
    Exchange <-->|Orders| OrderExecutor
    News -->|Headlines| DataFeed

    DataFeed --> Preproc
    Preproc --> StrategyEngine

    DataFeed -->|Headlines| SentimentAgent
    SentimentAgent <-->|Inference| Ollama
    SentimentAgent -->|Sentiment Score| StrategyEngine

    StrategyEngine -->|Signals| RiskManager
    RiskManager -->|Validated Orders| OrderExecutor

    DataFeed --> LogDB
    OrderExecutor --> LogDB
    RiskManager --> LogDB

    LogDB --> API
    API --> UI
```

---

## 🔄 End-to-End Trade Lifecycle

The following sequence diagram illustrates what happens when `@Trading_Bot_PRO` opens a trade:

```mermaid
sequenceDiagram
    participant EX as Exchange
    participant DF as Data Feed
    participant STR as Strategy Engine
    participant RM as Risk Manager
    participant OE as Order Executor
    participant LOG as Logs/DB

    EX->>DF: Stream latest candles / ticks
    DF->>STR: Normalized market data
    STR->>STR: Run indicators, ML models, sentiment filters
    STR-->>RM: Signal (BUY / SELL / HOLD) + confidence
    RM->>RM: Check risk rules, exposure, max loss
    RM-->>OE: Validated order (instrument, size, SL/TP)
    OE->>EX: Submit order
    EX-->>OE: Order status (filled / rejected)
    OE->>LOG: Record trade + metadata
```

This view is useful in interviews or discussions to explain **how a single candle update can propagate into a real trade**, with clear responsibility boundaries.

---

## 🧠 Component Breakdown

### 1. Strategy Engine
The **Strategy Engine** is the heart of the bot and is designed to be **pluggable**:
- Each strategy implements a common interface (accepts preprocessed data, returns a signal).
- Strategies can be:
  - Purely indicator-based (PSAR, SuperTrend, UT Bot, candlestick patterns).
  - ML-based (LSTM/CNN forecasts, classification models).
  - Hybrid (technical filter + ML confirmation + sentiment overlay).

Conceptually:

```mermaid
classDiagram
    class Strategy {
        +name: string
        +timeframe: string
        +analyze(market_data) Signal
    }
    class TechnicalStrategy {
        +calculate_indicators()
    }
    class MLStrategy {
        +load_model()
        +predict_features()
    }
    class HybridStrategy {
        +combine_signals()
    }

    Strategy <|-- TechnicalStrategy
    Strategy <|-- MLStrategy
    Strategy <|-- HybridStrategy
```

At runtime, a **strategy orchestrator** can run multiple strategies in parallel and combine their outputs via voting, weighting, or hierarchy (e.g., only take trades when both trend and AI agree).

---

### 2. Deep Learning & Model Pipeline
The **Deep Learning Module** powers AI-based strategies and can be viewed as two environments:
- **Offline** (research/backtesting/training).
- **Online** (inference during live trading).

Key steps:
- **Preprocessing**: Clean missing data, resample to consistent timeframes, build sliding windows for time-series inputs.
- **Feature Engineering**: Add indicators (ATR, RSI, VWAP, etc.), normalized price/volume changes, volatility regimes.
- **Training**: Train and validate models (e.g., LSTM, CNN, linear models) on historical data, store artifacts (weights + config).
- **Inference**: Load pre-trained models in the trading environment and generate forecasts or probability scores.

---

### 3. Sentiment Agent
The **Sentiment Agent** provides a macro/news-aware overlay:
- Connects to a **local LLM** (via Ollama) to keep latency low and data private.
- Consumes cleaned headlines (e.g., from economic calendars, news APIs, curated RSS).
- Uses structured prompting to classify sentiment and detect **risk-on / risk-off** regimes.
- Outputs:
  - A **numeric sentiment score** (e.g., \(-1\) to \(+1\)).
  - Optional tags such as "High-Impact News", "Central Bank", "Geopolitical".

This can be wired into strategies as:
- A **filter** (e.g., disable new longs during strongly negative sentiment).
- A **weighting factor** that increases or decreases position size.

---

### 4. Risk Manager
The **Risk Manager** enforces all capital protection rules:
- Validates that every signal complies with:
  - Maximum risk per trade (e.g., 1–2% of equity).
  - Maximum number of concurrent trades.
  - Daily/weekly loss caps.
- Computes:
  - Position size using stop-loss distance and risk budget.
  - Final stop-loss and take-profit levels (fixed or ATR-based).
- Handles **trade management** policies (e.g., trailing stop, breakeven logic).

---

### 5. Order Executor & API Layer
- **Order Executor**: Wraps broker/exchange APIs, normalizes requests and responses, and retries on transient errors.
- **Flask REST API** (`server.py` in the private implementation):
  - Exposes endpoints for:
    - Account summary and open trades.
    - Technical snapshots, historical prices.
    - Trade history for the dashboard.
- **React Frontend**:
  - Uses the API to display positions, PnL, charts, and risk metrics.
  - Allows manual close of trades and high-level status checks (bot running, last error, etc.).

Together, these pieces form a **full-stack trading platform** where the core logic stays on the server, and the UI is read-only or lightly interactive, suitable for demos.
