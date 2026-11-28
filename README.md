# Optimizing Foreign Exchange Risk Management & Execution — OneTech Group

## Project Overview
This Financial Risk Management (FRM) project analyzes the foreign exchange (FX) exposure of **OneTech Group**, focusing on its EUR (75%) and USD (25%) export and import trade flows. Because traditional accounting-based FX tracking is backward-looking and ignores tail risk, this study introduces a quantitative risk measurement framework, uncovers hidden execution costs, and proposes a structured **3-month rolling forward hedging strategy**.

## Objectives
* **Quantify FX Exposure:** Measure downside and extreme tail risks across OneTech's EUR and USD cash flows.
* **Identify Hidden FX Costs:** Evaluate implicit execution losses caused by bid–ask spreads and suboptimal transaction timing.
* **Design a Hedging Strategy:** Develop and back-test a dynamic forward hedging program to stabilize margins and cash flows.
* **Forecast Future Exposure:** Model future exchange rate trajectories and trade flow growth to support forward-looking risk decisions.

## Methodology & Quantitative Models
* **Market Risk Metrics:** Calculated Static and Dynamic **Value at Risk (VaR)** and **Expected Shortfall (ES)** at 1% and 5% confidence levels to capture worst-case scenarios and currency diversification benefits.
* **Execution Cost Analysis:** Audited Q1–Q2 2025 FX transactions to quantify implicit losses not captured under standard accounting practices.
* **Back-Testing & Hedging Simulation:** Tested a **70% hedge ratio** using 3-month rolling forward contracts on historical 2024–2025 data.
* **Predictive FX Analytics:** Combined **ARIMA** time-series modeling (for trend and autocorrelation) with **Monte Carlo simulations** (for distribution and tail risk) under a projected 10% trade flow growth scenario.

## Key Findings
* **Significant Tail Risk:** Expected Shortfall analysis confirmed substantial extreme loss potential in both EUR and USD exposures, though low EUR/USD correlation provides partial portfolio diversification.
* **Hidden Profit Drain:** In Q1–Q2 2025 alone, suboptimal execution timing and bid–ask spreads generated implicit cash flow losses of **TND 58,461.98** on EUR and **TND 35,876.07** on USD.
* **Hedging Effectiveness:** Back-testing demonstrated that a 70% rolling forward strategy successfully smoothed earnings volatility across cycles while preserving partial upside participation.

## Team Members (Colombus Capital Case)
* **Aya Arfaoui**
* Mohamed Aziz Labidi
* Malek Lassoued
* Isra Ben Atia
