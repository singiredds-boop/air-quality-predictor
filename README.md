# Air Quality Index Predictor

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-Time-Series-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Forecast AQI using ARIMA, random forest, and LSTM with anomaly alerting.

## Tech Stack
sklearn,plotly,pandas,statsmodels

## Project Structure
```
air-quality-predictor/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/air-quality-predictor.git
cd air-quality-predictor
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
