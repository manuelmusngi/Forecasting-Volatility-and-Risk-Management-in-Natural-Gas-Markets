#### Forecasting Volatility and Risk Management in Natural Gas Markets

**Quantitative Finance | Natural Gas | GARCH | Volatility Forecasting | VaR | Expected Shortfall**

#### Overview

This project is an exercise in modeling and development of a Python-based quantitative framework for forecasting volatility and evaluating financial risk in Henry Hub natural gas spot and futures markets.

Inspired by the research of **Charles and Darné (2026)**, the project investigates how extreme price movements and outlier-adjustment techniques affect volatility forecasting and risk measurement.

The objective is to compare econometric volatility models, evaluate their predictive performance, and assess downside risk under extreme market conditions.

#### Research Objectives

- Analyze historical Henry Hub spot and NYMEX natural gas futures prices.
- Identify extreme returns using statistical outlier-detection methods.
- Forecast volatility using GARCH, GJR-GARCH, EGARCH, and GAS models.
- Compare forecasts using original and outlier-adjusted returns.
- Estimate Value at Risk (VaR) and Expected Shortfall (ES).
- Evaluate model performance through rolling-window forecasts and statistical backtesting.
- Examine volatility and risk during extreme weather and market disruptions.

#### Data Sources

The project uses historical natural gas market data, storage inventories, and weather observations from the following sources.

#### Data Sources

The project uses historical natural gas market data, storage inventories, and weather observations from the following sources.

| Source | Dataset | Link |
|---|---|---|
| **EIA** | Henry Hub Daily Spot Prices | *https://www.eia.gov/dnav/ng/hist/rngwhhdD.htm* |
| **CME Group** | NYMEX Natural Gas Futures | *https://www.cmegroup.com/markets/energy/natural-gas/natural-gas.html* |
| **EIA** | Natural Gas Storage Inventories | *https://www.eia.gov/naturalgas/storage/* |
| **NOAA** | Historical Weather Observations | *https://www.ncei.noaa.gov/cdo-web/* |

**Data Period:** January 2014–December 2022, with potential extensions to more recent observations.

**Note:** Historical futures data may require licensed access. All datasets will undergo cleaning, date alignment, and validation before model estimation.

**Research period:** 2014–2022, with potential extensions using more recent data.

#### Methodology

#### 1. Data Preparation
- Collect and clean historical market data.
- Calculate daily logarithmic returns.
- Analyze return distributions, volatility clustering, and extreme observations.

#### 2. Outlier Detection
- Boudt, Peterson, and Croux (BPC) method.
- Laurent, Lecourt, and Palm (LLP) method.
- Compare original and adjusted returns.

#### 3. Volatility Forecasting
- GARCH(1,1)
- GJR-GARCH(1,1)
- EGARCH(1,1)
- Generalized Autoregressive Score (GAS)

#### 4. Model Evaluation
- Rolling-window forecasting
- Mean Squared Error (MSE)
- QLIKE loss
- Out-of-sample R²
- Diebold-Mariano tests

#### 5. Risk Management
- Value at Risk (VaR)
- Expected Shortfall (ES)
- Kupiec coverage test
- Dynamic Quantile backtesting
- Historical stress testing

#### Project Structure

**Data**
- `data/raw/` - Historical market data
- `data/processed/` - Cleaned prices and returns

**Python Modules**
- `src/data_loader.py` - Data collection
- `src/preprocessing.py` - Data preparation
- `src/outlier_detection.py` - Extreme-return detection
- `src/volatility_models.py` - GARCH and GAS models
- `src/forecasting.py` - Rolling volatility forecasts
- `src/risk_metrics.py` - VaR and Expected Shortfall
- `src/backtesting.py` - Model evaluation
- `src/visualization.py` - Research charts

**Outputs**
- `notebooks/` - Exploratory research
- `figures/` - Visualizations
- `results/` - Forecasts and risk reports
- `tests/` - Unit tests

 
├── README.md\
├── requirements.txt\
├── pyproject.toml\
├── .gitignore\
├── LICENSE\
│\
├── config/\
│   └── settings.yaml\
│\
├── data/\
│   ├── raw/\
│   │   ├── henry_hub_spot.csv\
│   │   ├── henry_hub_futures.csv\
│   │   ├── natural_gas_storage.csv\
│   │   └── weather.csv\
│   │\
│   ├── processed/\
│   │   ├── natural_gas_returns.csv\
│   │   ├── cleaned_returns.csv\
│   │   └── model_dataset.csv\
│   │\
│   └── external/\
│\
├── notebooks/\
│   ├── 01_data_exploration.ipynb\
│   ├── 02_return_distributions.ipynb\
│   ├── 03_outlier_detection.ipynb\
│   ├── 04_garch_modeling.ipynb\
│   ├── 05_volatility_forecasting.ipynb\
│   ├── 06_var_expected_shortfall.ipynb\
│   ├── 07_backtesting.ipynb\
│   └── 08_stress_testing.ipynb\
│\
├── src/\
│   └── ng_volatility/\
│       ├── __init__.py\
│       ├── data_loader.py\
│       ├── preprocessing.py\
│       ├── exploratory_analysis.py\
│       ├── outlier_detection.py\
│       ├── volatility_models.py\
│       ├── forecasting.py\
│       ├── risk_metrics.py\
│       ├── backtesting.py\
│       ├── stress_testing.py\
│       └── visualization.py\
│\
├── scripts/\
│   ├── download_data.py\
│   ├── prepare_data.py\
│   ├── train_models.py\
│   ├── run_backtest.py\
│   └── generate_report.py\
│\
├── tests/\
│   ├── test_preprocessing.py\
│   ├── test_outlier_detection.py\
│   ├── test_forecasting.py\
│   └── test_risk_metrics.py\
│\
├── results/\
│   ├── forecasts/\
│   ├── risk_metrics/\
│   ├── model_comparison/\
│   └── reports/\
│\
└── figures/\
    ├── price_history.png\
    ├── return_distributions.png\
    ├── outlier_detection.png\
    ├── volatility_forecasts.png\
    ├── var_backtesting.png\
    └── expected_shortfall.png\
    
#### Technology Stack

- **Python:** Pandas, NumPy, SciPy
- **Econometrics:** ARCH, Statsmodels
- **Visualization:** Matplotlib, Seaborn
- **Development:** JupyterLab, Git, GitHub

#### Development Roadmap

- [ ] Data acquisition and preprocessing
- [ ] Exploratory data analysis
- [ ] Outlier detection
- [ ] GARCH-family model implementation
- [ ] GAS model implementation
- [ ] Rolling-window volatility forecasting
- [ ] VaR and Expected Shortfall estimation
- [ ] Risk backtesting and stress testing
- [ ] Visualization and research reporting

#### Expected Outcomes

The project aims to demonstrate how volatility forecasting and outlier treatment influence risk estimation in natural gas markets.

Potential applications include:

- Energy derivatives trading
- Market risk monitoring
- Portfolio hedging
- Extreme-event risk assessment
- Quantitative energy research

#### Research Reference

Charles, A., & Darné, O. (2026). *Forecasting volatility and risk management in natural gas markets.* International Economics, 187, 100714.

**Paper:** *[Forecasting volatility and risk management in natural gas market](https://www.sciencedirect.com/science/article/pii/S2110701726000387?via%3Dihub)*

---

**Project Status:** Under Development

**Focus:** Quantitative Research | Energy Markets | Financial Risk Management
