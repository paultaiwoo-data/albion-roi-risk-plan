# Albion National Bank — AI ROI Prediction & Financial Risk Plan

A collaborative consultancy project (Sysdoc scenario) evaluating an internal AI assistant (**Albion Assist** / *"Chatbox"*) and establishing a financial risk management plan for a mid-sized UK bank (**Albion National Bank** — 5,000 employees, £190M annual revenue, 530,000 customers) over an 8-quarter (2-year) horizon.

## System Architecture
- **Query Classification & Routing:** Fine-tuned **BERT** model to classify and route internal user queries.
- **Knowledge Retrieval:** **Dense Passage Retrieval (DPR)** over standard operating procedures (SOPs), policies, and internal knowledge bases.
- **Demand & Adoption Forecasting:** **Prophet + LSTM** models to forecast interaction volumes and chatbot adoption trends.
- **ROI & Cost Engine:** **Linear Regression** combined with a financial cost engine to estimate cost savings and return on investment.

## Projected 2-Year Outcomes (8 Quarters)
- **Chatbot Share:** Scales from **20%** in Y1 Q1 to **95%** in Y2 Q3–Q4.
- **Quarterly Interactions:** Grows from **750,000** to **910,000**.
- **Quarterly Savings:** Projected to rise from **£12.78M** (Y1 Q1) to **£16.99M** (Y2 Q4).
- **Operational Impact:** Targets reductions in weekly internal queries, quarterly support tickets, resolution time, interaction costs, and annual internal friction costs (from £12–15M pre-chatbot down to £2–4M post-chatbot).

## Financial Risk Management & Governance
- **Risk Identification & Assessment:** Covers operational, financial, and compliance risks—including inaccurate ROI predictions, overfitting to historical data, over-reliance on AI outputs, system malfunctions, low adoption, cost overruns, underperformance, lack of explainability, and security risks—supported by a risk matrix and ongoing treatment/monitoring cadence.
- **Rollout & Mitigations:** Recommends a phased deployment starting in lower-risk areas, **SHAP** explainability for model transparency, and alignment with **ISO/IEC 42001** AI management principles.

## Repository Contents
- `docs/` — Financial risk plan, architecture notes, and risk register
- `src/` — Prototype scripts for ROI modelling and risk analysis
- `tests/` — Unit tests for calculation and forecasting logic
