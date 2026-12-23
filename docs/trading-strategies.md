# Trading Strategies - v233 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI, MACD histogram, Bollinger %B, Stochastic RSI, ATR, VWAP deviation, Ichimoku Cloud proxy
- Supertrend proxy, Heikin-Ashi direction proxy, ADX proxy, Donchian Channels, Parabolic SAR proxy
- Aroon Oscillator proxy, Vortex Indicator proxy
- **New in v233:** Keltner Channels proxy (volatility bands), Williams %R proxy (momentum extremes), Commodity Channel Index (CCI) proxy (cyclical), On-Balance Volume (OBV) proxy (volume confirmation)
- Multi-horizon trend (5/10/20/50/100/200) with SMA/EMA + adaptive weighting per regime/asset class + volume influence + price-volume confluence (enhanced with all proxies)
- Improved regime classification (trending / high_vol / ranging) using multi-proxy thresholds, volatility clustering, and trend strength
- Anomaly detection with extremes across indicators including new ones

## Asset-Class Specific Weighting
Refined weights emphasizing:
- Higher trend + multi-horizon/Supertrend/ADX/Ichimoku/Aroon/Keltner for major/perp/layer
- Higher momentum + volume/Heikin-Ashi/SAR/Vortex/Williams/OBV for high_vol/meme/ai
- Higher mean-reversion + volume/Donchian/CCI for stable
- Elevated volume and new factors for defi/rwa/modular

## Scoring & Signals
Composite tanh-normalized score with adaptive thresholds and anomaly dampening (now including Keltner extremes, Williams %R, CCI, OBV divergences, and prior indicators).

All signals informational only. Paper-trading focused. No execution.
