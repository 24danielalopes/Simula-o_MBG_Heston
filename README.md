# Stock Price Simulation: Geometric Brownian Motion & Heston Model

A **Simulation** project exploring **Geometric Brownian Motion (GBM)** and the **Heston stochastic volatility model**, covering simulations with chosen parameters as well as empirical analysis and calibration on historical Apple (`AAPL`) prices (`2021-12-01` to `2026-11-30`).

## Repository Contents
- `Trabalho_Simulação.Rmd` — R Markdown source code for parameter-based simulations, parameter estimation/calibration, and comparative plots.
- `Trabalho_Simulação.html` — Knitted HTML output containing the code, outputs, and charts.
- `Trabalho_de_Simulação.pdf` — Written report covering the theoretical background, results, and discussion (This report is written in Portuguese).
- `dados_aapl.csv` — Daily historical price dataset for `AAPL` used in the empirical section.

## How to Run
1. Open `Trabalho_Simulação.Rmd` in RStudio.
2. Install the `quantmod` package if you do not already have it (`install.packages("quantmod")`).
3. Click **Knit** to run the chunks in order and generate the HTML output.
