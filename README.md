<!-- readme-refresh 2026-11 -->
<div align="center">

# 🇮🇳 Indian Stock Lookup

**A Flask site for live NSE stock prices**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/yfinance-720E9E?style=for-the-badge&logo=yahoo&logoColor=white" alt="yfinance" />

</div>

## Problem statement

Retail investors in India often want one quick number (today's price and a few key details for an NSE stock)
without opening a full trading app.

## Solution

A small Flask website: pick a stock from the list and the server fetches its live price and key details from
Yahoo Finance through yfinance.

## ✨ Highlights

- Pick an NSE stock and see its price and key details
- Data fetched live with yfinance

<!-- body -->
A small Flask website: pick an NSE stock (Reliance, TCS, Infosys, HDFC Bank and more) and see its current price and
key details, fetched live with yfinance.

```bash
pip install flask yfinance
python app.py        # http://localhost:5000
```

## Architecture

```
index.html (stock picker) -> Flask route -> yfinance (TICKER.NS) -> stock.html (price + details)
```

## Tech stack

Python, Flask, yfinance, HTML (Jinja templates).

## Setup

```bash
pip install -r requirements.txt
python app.py        # http://localhost:5000
```

## Limitations and future work

- yfinance data can be delayed and is not an official NSE feed.
- Add charts, search by any symbol and caching.


---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
