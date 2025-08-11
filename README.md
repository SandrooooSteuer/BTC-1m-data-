# BTC-1m-data-
This Python script downloads historical 1-minute BTC/USDT data from Binance, and calculats RSI(14;30;50) and EMA(13, 50, 100, 200, 800, 2000) and saves it in a compressed csv .gz file

This Python script downloads historical 1-minute BTC/USDT data from Binance, computes technical indicators, and saves the results in a machine-learning-friendly format.

What it does:

    Fetches BTC/USDT 1-minute candles starting from a chosen date.(only data after 31.12.2017)

    Can resume from the last saved candle if interrupted.

    Autosaves every 50 fetches to avoid losing progress.

    Calculates RSI for 14, 30, and 50 periods.

    Calculates EMA for 13, 50, 100, 200, 800, and 2000 periods.

    Saves data as a compressed CSV (.gz) with columns:

timestamp, epoch_ms, open, high, low, close, volume,
rsi_14, rsi_30, rsi_50,
ema_13, ema_50, ema_100, ema_200, ema_800, ema_2000

Column order and formatting are designed for easy use in AI/ML training.
