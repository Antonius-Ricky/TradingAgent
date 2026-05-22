# Enhancing Multi-Agent Trading Systems with Retrieval-Augmented Technical Reasoning for Financial Decision Support

## Overview

This project proposes an enhancement to the TradingAgents framework by integrating Retrieval-Augmented Generation (RAG), historical market memory retrieval, technical stock screening, and smart money analysis for financial decision support.

The system is designed to assist traders and investors in analyzing stock market conditions through:

* technical indicator analysis,
* historical market pattern retrieval,
* broker accumulation analysis,
* and multi-agent financial reasoning.

The project uses the open-source TradingAgents framework as the baseline architecture and extends it with additional retrieval and analysis components.

---

# Research Objective

This research aims to:

1. Enhance multi-agent trading systems using retrieval-augmented historical market memory.
2. Improve technical stock screening and financial reasoning.
3. Integrate smart money and broker flow analysis into trading agents.
4. Evaluate whether retrieval-based reasoning improves decision support quality.

---

# Baseline Framework

This project is built upon the following open-source framework:

## TradingAgents

GitHub Repository:
[https://github.com/tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents)

TradingAgents is a multi-agent financial reasoning framework that includes:

* Technical Analysis Agent
* News/Sentiment Agent
* Risk Management Agent
* Bull vs Bear Debate Agent
* Portfolio Decision Agent

---

# Proposed Architecture

```text
Market Data
    ↓
Technical Feature Extraction
    ↓
Smart Money Analysis Agent
    ↓
Historical Pattern Retrieval Agent (RAG)
    ↓
Multi-Agent Financial Reasoning
    ↓
Risk Management Agent
    ↓
Final Trading Decision Support
```

---

# Dataset / Data Used

## Data Sources

* Yahoo Finance (yfinance API)
* IDX historical stock data
* TradingView public market data

## Data Types

### OHLCV Data

* Open
* High
* Low
* Close
* Volume

### Technical Indicators

* RSI
* MACD
* EMA 20 / EMA 50
* Bollinger Bands
* ATR
* Volume Ratio

### Smart Money / Broker Flow Data

* Broker accumulation
* Net buy / net sell
* Foreign flow
* Institutional accumulation

---

# Proposed Method

## 1. Technical Feature Extraction

The system calculates technical indicators from historical market data.

### Features Used

| Feature         | Description              |
| --------------- | ------------------------ |
| RSI             | Momentum indicator       |
| MACD            | Trend reversal indicator |
| EMA             | Trend direction          |
| ATR             | Volatility measurement   |
| Volume Ratio    | Volume spike detection   |
| Bollinger Bands | Price volatility         |

---

## 2. Smart Money Analysis

A Smart Money Agent analyzes institutional accumulation behavior.

### Analysis Includes

* Broker accumulation detection
* Net buy / net sell analysis
* Volume concentration analysis
* Foreign flow tracking
* Repeated accumulation detection

### Example

| Broker | Net Buy |
| ------ | ------- |
| YP     | +120B   |
| CC     | +85B    |

Possible reasoning:

```text
Strong institutional accumulation detected over the last 5 trading sessions.
```

---

## 3. Retrieval-Augmented Generation (RAG)

The proposed system uses historical market memory retrieval before generating trading analysis.

Instead of relying solely on LLM reasoning, the system retrieves similar historical market conditions and provides them as context for the agents.

### Historical Market Memory Example

```json
{
  "ticker": "BBRI",
  "date": "2024-01-12",
  "RSI": 31,
  "MACD": "bullish crossover",
  "VolumeRatio": 2.3,
  "Trend": "uptrend",
  "FutureReturn5D": 8.2
}
```

---

## 4. Similarity Retrieval

The research compares several retrieval methods.

| Method                     | Description                    |
| -------------------------- | ------------------------------ |
| Cosine Similarity          | Vector similarity search       |
| Euclidean Distance         | Distance-based retrieval       |
| DTW (Dynamic Time Warping) | Time-series pattern similarity |

---

## 5. Multi-Agent Financial Reasoning

The system uses multiple AI agents for collaborative analysis.

| Agent                | Responsibility                 |
| -------------------- | ------------------------------ |
| Technical Agent      | Technical indicator analysis   |
| Smart Money Agent    | Broker accumulation analysis   |
| Retrieval Agent      | Historical pattern retrieval   |
| Risk Agent           | Volatility and risk assessment |
| Final Decision Agent | Final investment reasoning     |

---

# Experiment Scheme

## Experiment 1 — Baseline Comparison

Compare:

* Original TradingAgents
* TradingAgents + RAG
* TradingAgents + RAG + Smart Money Analysis

Metrics:

* reasoning quality
* signal accuracy
* decision consistency

---

## Experiment 2 — Retrieval Method Comparison

Compare:

* Cosine Similarity
* Euclidean Distance
* DTW

Metrics:

* retrieval relevance
* reasoning quality
* screening performance

---

## Experiment 3 — Technical Screening Performance

Evaluate:

* breakout detection
* volume accumulation detection
* reversal detection

Metrics:

* precision
* recall
* profitability simulation

---

# Parameters / Variables

## Independent Variables

| Variable             | Description                  |
| -------------------- | ---------------------------- |
| Retrieval Method     | Similarity search algorithm  |
| Top-k Retrieval      | Number of retrieved memories |
| Technical Indicators | Features used in retrieval   |
| Agent Configuration  | Number/type of agents        |

---

## Dependent Variables

| Variable             | Description                   |
| -------------------- | ----------------------------- |
| Signal Accuracy      | Correctness of trading signal |
| Retrieval Relevance  | Similarity quality            |
| Reasoning Quality    | Financial explanation quality |
| Decision Consistency | Stability of decisions        |

---

# Evaluation Metrics

## Quantitative Metrics

| Metric           | Description                 |
| ---------------- | --------------------------- |
| Accuracy         | Correct signal percentage   |
| Precision        | Positive prediction quality |
| Recall           | Detection coverage          |
| Sharpe Ratio     | Risk-adjusted return        |
| Maximum Drawdown | Risk measurement            |

---

## Qualitative Metrics

* reasoning explainability
* contextual relevance
* decision clarity
* financial interpretability

---

# Technologies and Libraries

## Programming Language

* Python

## Libraries

* LangGraph
* LangChain
* pandas
* pandas-ta
* yfinance
* FAISS / ChromaDB
* NumPy
* OpenAI API / Qwen / DeepSeek

---

# Expected Contribution

This research is expected to contribute:

1. A retrieval-augmented multi-agent financial reasoning system.
2. Historical market memory retrieval for trading decision support.
3. Integration of smart money analysis into trading agents.
4. Improved explainability in AI-assisted financial screening.

---

# Future Work

Possible future improvements include:

* multimodal chart understanding,
* candlestick image embedding,
* reinforcement learning optimization,
* portfolio optimization,
* and real-time streaming market analysis.

---

# Conclusion

This project proposes an enhancement to the TradingAgents framework through retrieval-augmented technical reasoning and historical market memory retrieval.

By integrating technical indicators, smart money analysis, and retrieval-based contextual reasoning, the proposed system aims to improve financial decision support and stock screening quality while remaining computationally feasible for academic research.
