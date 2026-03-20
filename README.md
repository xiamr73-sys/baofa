# Explosive Perpetual Radar

Real-time Binance USDT-M breakout monitor with:
- 1m price/volume breakout scoring
- Funding + OI confirmation
- On-chain confirmation from DexScreener + GeckoTerminal
- Sentiment confirmation from Binance Global Long/Short + Alternative Fear&Greed
- Trailing-stop and whale-risk exits

## Run

```bash
python3 -m binance_futures_monitor.explosive_spot_radar --dry-run
```

## Key env vars

See `.env.example` in this repo.
