# Experiment Report

## Research Title

Enhancing Multi-Agent Trading Systems with Retrieval-Augmented Technical Reasoning for Financial Decision Support

---

## Introduction

Financial market analysis is a complex task that involves interpreting technical indicators, market trends, trading volume, and institutional trading behavior.

This research proposes an enhancement to the TradingAgents framework by integrating Retrieval-Augmented Generation (RAG), historical market memory retrieval, technical screening, and smart money analysis for financial decision support.

---

## Dataset / Data Used

### Data Sources
- Yahoo Finance (yfinance API)
- IDX historical stock data
- TradingView public market data

### Data Types
- OHLCV market data
- Technical indicators
- Broker accumulation data
- Volume and volatility data

---

## Experiment Scheme

### Experiment 1 — Baseline Comparison

Compare:
- Original TradingAgents
- TradingAgents + RAG
- TradingAgents + RAG + Smart Money Analysis

Metrics:
- reasoning quality
- signal accuracy
- decision consistency

---

## Methods Used

### 1. Multi-Agent Financial Reasoning

| Agent | Responsibility |
|---|---|
| Technical Agent | Technical indicator analysis |
| Smart Money Agent | Broker accumulation analysis |
| Retrieval Agent | Historical pattern retrieval |
| Risk Agent | Volatility and risk assessment |
| Final Decision Agent | Final investment reasoning |

---

### 2. Retrieval-Augmented Generation (RAG)

The system retrieves historical market conditions before generating reasoning.

Retrieved historical setups are used as contextual memory for the agents.

---

## Conclusion

This research enhances the TradingAgents framework through retrieval-augmented technical reasoning and historical market memory retrieval.
