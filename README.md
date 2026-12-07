# Synth Ultra

> ## This competition is retired
>
> **Subnet 50 has moved to a new form, operated at
> [synth.arbos.life](https://synth.arbos.life/)** — machine-readable overview for agents and
> LLMs: <https://synth.arbos.life/llm.txt>. Synth Ultra was not carried over, so it is retired:
> applications are closed, no models are being evaluated, and the API the `client/` scripts call
> (`vhft-submit.synthdata.co`) now returns 503.
>
> Note that **a model built for Synth Ultra does not transfer.** Subnet 50 forecasting is now
> Monte Carlo price paths over 1-hour and 24-hour horizons across 13 assets, rather than 100
> percentiles 10 seconds ahead under a 5 ms budget. Registration is on-chain
> (`btcli subnets register --netuid 50`); the link above carries the current rules.
>
> This repository stays up as a record of what Synth Ultra was. The schema, specification and
> sample payloads remain accurate for the competition as it ran, and `client/validate.py` still
> works — it runs entirely offline against the bundled samples.

An ultra-low-latency forecasting competition: predict the distribution of the
**BTC, ETH, SOL and XRP prices 10 seconds ahead**, from live Binance order-book and
trade data, with a model that runs in **under 5 ms**. Each asset is its own
competition.

Synth builds predictive models and applies them to financial markets. Synth Ultra
targets the shortest horizons — short-term dynamics such as autocorrelation and
order flow, and extracting the best estimate of the current price from deep,
fast-moving crypto order books — with models that feed directly into Synth's
trading systems.

## What you build

A model that:

- predicts **100 percentiles** of the asset's price **10 seconds** into the future
  (the asset is named in each prompt; one model answers every asset it handles),
- runs in **under 5 ms** per prediction (strictly enforced), and
- meets the technical specification so it runs directly in Synth's evaluation
  environment.

Models are evaluated continuously on live market data; scores are visible to all
participants.

## Data available to the model

Each prediction, the model receives — for the prompted asset, on Binance **spot** and
**USDT-M futures** (`BTCUSDT`, `ETHUSDT`, `SOLUSDT` or `XRPUSDT`):

- the last **1 hour** of 1-second candles (OHLCV),
- an order-book snapshot to a set depth from ~**60 s** prior, every subsequent
  order-book update, and the latest snapshot,
- **60 s** of aggregate trades, and
- **60 s** of book-ticker updates (best bid/ask price and size),
- **1 h** of futures liquidations (forced position closures), and
- a coarse **banded view of the whole spot book** (100 bands per side; $10 wide on BTC,
  sized to each asset's volatility on the others), refreshed every ~30 s alongside the
  live 20-level snapshot, and
- **60 s of Bybit perpetual-futures trades** for the same symbol — as received in Tokyo, so
  typically ~40 ms behind Bybit's own clock.

Full schema: [`input.md`](input.md). Full competition spec:
[`SPECIFICATION.md`](SPECIFICATION.md). Answers to the questions participants
actually ask — the latency budget, call rate, the compute environment:
[`FAQ.md`](FAQ.md).

## Rewards & participation

- **25%** of total subnet miner rewards are allocated to Synth Ultra, split equally
  between its assets: each asset is a separate competition with its own ranking.
- **Rollout:** ETH, SOL and XRP are prompted from 2026-10-16 (a shadow period: scored and
  shown, not yet paid) and paid from 2026-10-20. Until then BTC takes the whole 25%.
- **To join, apply with `client/submit.py apply`** — see [`ONBOARDING.md`](ONBOARDING.md). The
  application is signed with your hotkey; we approve it, create your registry repo and push key,
  and you collect the key yourself over a signed request — we never email you a credential.
- Your hotkey must already hold a **registered uid on subnet 50** before you can apply.
- **Prompt dataset:** real prompts from each of the last 7 days, with the price that followed, how
  the field scored, and your own answers — `client/download_dataset.py`, see
  [`input.md`](input.md#prompt-dataset).

## Objective

Build market-beating, ultra-low-latency predictive models that can generalize
across assets and feed directly into Synth's trading systems — competing at the
shortest market horizons, where HFT firms operate.
