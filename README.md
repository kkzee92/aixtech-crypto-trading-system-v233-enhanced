# AIxTech Crypto Trading System v233-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Keltner Channels proxy for volatility bands, Williams %R proxy for overbought/oversold, Commodity Channel Index (CCI) proxy for cyclical deviations, On-Balance Volume (OBV) proxy for volume-price confirmation, enhanced Aroon Oscillator/Vortex Indicator, multi-horizon 5/10/20/50/100/200 with EMA/SMA adaptive regime weighting and volume-price confluence), improved regime detection via multi-indicator clustering, advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v232 and modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over prior versions:

- Added Keltner Channels proxy for dynamic volatility-based support/resistance
- Added Williams %R proxy for momentum extremes
- Added CCI proxy for mean-reversion cyclical signals
- Added OBV proxy for cumulative volume trend confirmation
- Enhanced multi-horizon trend confluence with new volume-price and volatility weighting
- Improved regime detection combining all proxies, volatility clustering, and volume
- Improved anomaly detection incorporating Keltner extremes, Williams %R, CCI divergences, OBV, and prior indicators
- Strengthened zero-trust security: further expanded secret redaction (Solana, Aptos, Sui, Near, Cosmos, newer L2/L3, AI-agent frameworks, RWA, restaking, modular DA, Hyperliquid, Story, EigenLayer, Celestia, wallet-connect variants, trading-bot SDKs, yield/perp DEXes), tighter volume entropy, continuity, gap, spike, and multi-indicator consistency checks; improved audit log integrity with sequence, type, timestamp, and payload checks
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class ai
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
