# Synth Ultra — model input

> **Synth Ultra is retired** — subnet 50 has moved to a new form at
> [synth.arbos.life](https://synth.arbos.life/) (see <https://synth.arbos.life/llm.txt>).
> This document is kept as a record of the competition as it ran.

What your model receives on each prediction: a snapshot of Binance market data
for the prompted asset, plus Bybit's perpetual-futures trades, as a plain dict of NumPy arrays. Read this alongside
[`SPECIFICATION.md`](SPECIFICATION.md) (the task and how the output is scored).

## Payload shape

```
{
  "schema_version": 6,
  "prompt": {
    "asset": "BTC" | "ETH" | "SOL" | "XRP",
    "horizon_seconds": 10,
    "num_percentiles": 100,
    "quantile_grid": "centered-100",     # q_i = (2i-1)/200
    "current_time_ms": int,              # the "now" the forecast is anchored to (ms)
    "trigger": {"kind": "time"|"event"|"event_delayed", "venue": str|None}
  },
  "venues": { "spot": VenueData, "futures": VenueData },
  "other_venues": { "bybit_futures": TradesOnly }
}

VenueData = {
  "symbol": "BTCUSDT",
  "candles_1s":   {"open_time_ms": i64 (n,), "ohlcv": f64 (n,5), "complete_history": bool},
  "trades":       {"ts_ms","event_ts_ms","recv_ts_ms": i64 (m,), "price","qty": f64 (m,), "buyer_is_maker": bool_ (m,)},
  "book_ticker":  {"recv_ts_ms": i64 (k,), "bid_price","bid_qty","ask_price","ask_qty": f64 (k,),
                   "event_ts_ms","transaction_ts_ms": i64 (k,)},   # futures only — keys absent on spot
  "depth_start":   {"recv_ts_ms": i64, "update_id": int, "bids","asks": f64 (levels,2),
                    "event_ts_ms","transaction_ts_ms": int|None},   # futures only; None on spot
  "depth_updates": [{"recv_ts_ms","event_ts_ms","transaction_ts_ms": i64, "first_id","final_id","prev_final_id": int,
                     "bids","asks": f64 (·,2)}, ...],   # transaction_ts_ms futures only
  "depth_latest":  same shape as depth_start,
  "liquidations": {"ts_ms","recv_ts_ms": i64 (j,), "price","qty": f64 (j,), "is_buy": bool_ (j,)},
                  # 1 hour; futures only — present but always EMPTY on spot
  "depth_bands":  {"anchor_price","bucket_usd": f64, "bids","asks": f64 (bands,), "recv_ts_ms": int},
                  # spot only — present but empty on futures; refreshed every ~30 s
  "last_event_times": {stream_name: recv_ts_ms}
}

TradesOnly = {                           # another exchange: its trades and nothing else
  "symbol": "BTCUSDT",
  "trades": {"ts_ms","event_ts_ms","recv_ts_ms": i64 (m,), "price","qty": f64 (m,), "buyer_is_maker": bool_ (m,)},
  "last_event_times": {"trade": recv_ts_ms}   # {} before the first trade
}
```

## Assets

| `prompt.asset` | symbol (spot and futures) | tick size | `depth_bands.bucket_usd` |
|---|---|---|---|
| `BTC` | `BTCUSDT` | 0.01 | 10 |
| `ETH` | `ETHUSDT` | 0.01 | 0.50 |
| `SOL` | `SOLUSDT` | 0.01 | 0.03 |
| `XRP` | `XRPUSDT` | 0.0001 | 0.0003 |

The payload is the same for every asset; only the prices and their scale differ. XRP
trades around $1 and BTC around $80,000, so a model with an absolute dollar constant in
it — a fixed spread, a fixed price step — will not carry over. `venues.*.symbol` names
the symbol as well.

Both `spot` and `futures` are present with the identical shape — `liquidations` and
`depth_bands` appear on both, but each is only populated on the venue it applies to, so
you never have to check whether a key exists. Arrays are ordered oldest-first. Depth
snapshots carry a set number of levels per side (20 in the initial competition).

## Schema versions

`schema_version` identifies the payload contract. It is currently **6**.

**Treat it as a minimum, not an exact match.** Every bump so far added keys alongside the
existing ones — nothing was removed or renamed:

| version | added | date |
|---|---|---|
| 6 | `other_venues.bybit_futures` (Bybit perp trades) | 2026-10-23 |
| 5 | `venues.*.depth_bands` | 2026-09-25 |
| 4 | `venues.*.liquidations` | 2026-09-25 |
| 3 | the baseline documented here | — |

A model that ignores keys it does not recognise rides these out. One that asserts
`schema_version == 5` stops answering the moment the number moves — and because the container
stays up and healthy, that failure looks like a scoring problem rather than a rejected prompt.
If you check the version at all, prefer:

```python
if payload["schema_version"] < 6:        # the version you were built against
    raise ValueError("payload older than this model supports")
```

**The version number is not the only thing that can move.** In August 2026 `prompt.trigger.kind`
gained the values `time`, `event` and `event_delayed`, replacing an earlier set — and
`schema_version` did **not** change, because no field was added or removed. So also avoid
exhaustive matches on string values you read out of the payload:

```python
kind = payload["prompt"]["trigger"]["kind"]
if kind == "time":
    ...
else:                                     # event, event_delayed, or anything added later
    ...
```

A change that **removes or renames a field, or changes its type or meaning**, is breaking and
will be announced before the deploy. Additive changes ship without notice, and the samples in
[`samples/`](samples/) are regenerated alongside them — re-pull them if your local tests and
production disagree.

## Field reference

- **`prompt.trigger`** — why this call fired. `kind` is one of:
  - **`time`** — the clock, on the asset's **20-second slot**: BTC at `:00`, `:20`,
    `:40`, ETH 5 s later, SOL 10 s later, XRP 15 s later. `current_time_ms` is that
    slot; `venue` is `None`.
  - **`event`** — a trade more than one tick from the price of the last move, fired at
    the instant of the move. `current_time_ms` is that trade's local receive time.
  - **`event_delayed`** — the same move, but asked after `uniform(0, 500 ms)`.
    `current_time_ms` is still the move's own receive time, so only the staleness
    of your inputs changes — not the question or the horizon it is scored over.

  **At most one event prompt per asset per 20 seconds**, and only from a 4-second
  window opening 10.25 s after the asset's slot. Each qualifying move in the window
  is taken with a **50% chance**, else skipped for the next, until one is taken; if
  none is, the window is abandoned and only the `time` prompt fires for that
  interval. This is why qualifying moves vastly outnumber event prompts — see
  [the FAQ](FAQ.md#how-often-am-i-called-and-why).

  Of the move-triggered prompts, a coin flip sends about half down each branch,
  so **half arrive with zero delay** (`event`) and half delayed
  (`event_delayed`).

- **`candles_1s`** — 1-second OHLCV over the trailing hour. `open_time_ms[j]` is
  the candle's open time; `ohlcv[j] = [open, high, low, close, volume]`.
  `complete_history` — see [candle completeness](#candle-completeness).
- **`trades`** — aggregate trades in the trailing **60 s**. `ts_ms` is the
  exchange **trade/execution time** (Binance `T`), `event_ts_ms` the exchange
  **event/push time** (`E`), and `recv_ts_ms` the local receive time; `price`,
  `qty`, and `buyer_is_maker` (`True` ⇒ the aggressor was a seller).
- **`book_ticker`** — best bid/ask stream in the trailing **60 s**: `bid_price`,
  `bid_qty`, `ask_price`, `ask_qty`, each stamped with `recv_ts_ms`. Futures
  book-ticker also carries `event_ts_ms` (`E`) and `transaction_ts_ms` (`T`);
  **spot book-ticker carries neither**, so those keys are absent on the `spot`
  venue.
- **`depth_start` / `depth_latest`** — order-book snapshots. `bids`/`asks` are
  `(levels, 2)` arrays of `[price, qty]`, sorted best-first. `depth_start` is a
  snapshot ~60 s before `current_time_ms`; `depth_latest` is the most recent.
  `event_ts_ms`/`transaction_ts_ms` are the exchange `E`/`T` on futures, `None` on
  spot.
- **`depth_updates`** — the incremental diff messages between `depth_start` and
  now. `first_id`/`final_id`/`prev_final_id` are the exchange update-id chain for
  gap-free application. `event_ts_ms` (`E`) is present on both venues;
  `transaction_ts_ms` (`T`) on futures only. You can replay `depth_start` +
  `depth_updates` to reconstruct the book to full depth, or use `depth_latest`
  directly.
- **`liquidations`** — forced closures of leveraged futures positions, over the trailing
  **1 hour**. When a leveraged position moves far enough against its holder, the exchange
  force-closes it; that trade hits the market regardless of anyone's intent, which is why
  liquidations often arrive in clusters just before or during a fast move.

  `ts_ms` is the exchange trade time, `recv_ts_ms` the local receive time, `price` the
  **average fill price** (what it actually traded at, not the order's limit), `qty` the
  size in base units.

  **`is_buy` is the liquidation ORDER's side, not the trapped position's.** `True` means
  the engine is *buying* to close someone's short, which pushes price **up**; `False`
  closes a long and pushes price **down**. Read it the other way round and any signal you
  build from it points backwards.

  The window is an hour rather than the 60 s the other streams use because these are far
  sparser: roughly 0.7 per minute, with about 80% of any given 60 s window empty. Over an
  hour it reads as a volatility-regime signal instead of a field that is usually blank.
  **Futures only** — spot has no liquidations, so `spot.liquidations` is always empty.

- **`depth_bands`** — a coarse, wide view of the spot order book: resting size folded into
  fixed-width price bands. `bids[i]` is the size resting in
  `[anchor_price - (i+1)*bucket_usd, anchor_price - i*bucket_usd)`, and `asks[i]` mirrors
  it above. Currently 100 bands per side; on BTC they are $10 wide, so about $1,000 of
  reach, and on the other assets each band is about the same share of a typical
  10-second move (see [Assets](#assets)).

  This complements `depth_start`/`depth_latest` rather than replacing them. Those 20
  levels are precise and live but span only around $20 in total on BTC, while most 10-second
  moves travel further than that — so the snapshot tells you the terrain underfoot and
  the bands tell you what is further out.

  Two things to know before using it:

  **It is anchored to an absolute price, not to the current mid.** `anchor_price` is the
  mid at the moment the snapshot was taken. Re-anchor the bands against the live top of
  book you already have from `book_ticker`; do not assume band 0 is adjacent to the
  current price.

  **It is seconds old, unlike everything else in the payload.** `recv_ts_ms` says when it
  was taken — read it. A `recv_ts_ms` of `0` with zero-length arrays means no snapshot has
  landed yet, which you should handle the same way you handle
  `futures.candles_1s.complete_history == False`.

  The staleness is affordable precisely because of the absolute anchoring: resting size
  measured essentially unchanged over 30 seconds on a fixed price frame, while a
  mid-relative view of the same book degrades within seconds as the price moves.
  **Spot only** — the realized price and the scoring target are both spot, so
  `futures.depth_bands` is always empty.

- **`last_event_times`** — the most recent `recv_ts_ms` per stream (staleness
  check).

- **`other_venues.bybit_futures`** — Bybit's USDT perpetual trades for the same symbol,
  over the same **60 s** as `venues.*.trades`, with the **same columns and meaning**:
  `ts_ms` = Bybit's trade time, `event_ts_ms` = when Bybit sent it, `recv_ts_ms` = when we
  received it, `buyer_is_maker` = the taker sold. Bybit sends every trade rather than
  aggregating them like Binance's `aggTrade`, so expect more rows per second.
  - It is **not under `venues`**: it has no order book, depth or candles. Read it by name;
    code that loops over `venues` is unaffected.
  - It is **always present, possibly empty** — zero-length arrays, and `last_event_times`
    `{}` or old, if Bybit's feed is down or has just reconnected. Never assume rows.
  - **These are the trades our Tokyo server had received at trigger time.** Bybit's matching
    engine is far from Tokyo: trades typically arrive **~40 ms** after their `ts_ms`, and
    Bybit sends in bursts, so about 1 in 100 arrives **0.3–0.5 s** late (measured
    2026-10-22). The newest Bybit trades may therefore be missing at trigger time. If you
    train on Bybit's own trade history, allow for this; `recv_ts_ms − ts_ms` shows it per
    trade.

## Timestamps

The canonical clock is **`recv_ts_ms`** — the local wall-clock time (ms) each
message was received. It orders both venues on one timeline and is what
`current_time_ms`, the 60 s windows, and scoring use. It has to be the local
clock because it is the only timestamp present on **every** stream — spot
book-ticker carries no exchange time at all.

**Exchange timestamps ride along where the stream provides them** — useful for
aligning to Binance's public/historical data, not for cross-stream ordering:

- **trades**: `ts_ms` = `T` (trade/execution time), `event_ts_ms` = `E` (event/push time).
- **depth diffs**: `event_ts_ms` = `E` (both venues), `transaction_ts_ms` = `T` (futures).
- **futures book-ticker / depth snapshots**: `event_ts_ms` = `E`, `transaction_ts_ms` = `T`; **spot book-ticker has neither**.
- **Bybit trades**: `ts_ms` = Bybit's `T`, `event_ts_ms` = the message's `ts`. Our `recv_ts_ms`
  orders them with the Binance streams.

How far `recv_ts_ms` trails the exchange's own time, typically (and for 1 trade in 100), measured
on 2026-10-22: Binance spot **4–22 ms** (75–306 ms); Binance futures **11–24 ms** on BTC/ETH and
**~150 ms** on SOL/XRP, because Binance itself holds futures trades up to 150 ms (158–172 ms);
Bybit perps **~40 ms** (0.2–0.3 s).

## Candle completeness

`candles_1s.complete_history` indicates whether the full 1-hour window is
populated:

- **Spot** candles come from Binance's 1-second kline feed and span a full hour,
  so `spot.candles_1s.complete_history` is `True`.
- **Futures** has no 1-second kline feed, so `futures.candles_1s` is built from the
  aggregate-trade stream and may still be filling; while it is,
  `futures.candles_1s.complete_history` is `False` and the array holds only the
  seconds available so far.

**Your model must handle `futures.candles_1s.complete_history == False`** — e.g.
fall back to spot candles or a trade-derived volatility estimate for the futures
venue while its candle history is short. Spot candles are always complete.

## Sample payloads

Real captures, all produced by the same code path that builds live prompts — so none
can drift from the contract the way a hand-written fixture would. All five are schema 6,
rebuilt from the 2026-10-23 recordings with the Bybit trades in `other_venues.bybit_futures`.

| file | size | what it is for |
|---|---|---|
| [`samples/sample_payload.json`](samples/sample_payload.json) | 160 KB | shape. Every field present, long arrays truncated, readable by eye. |
| [`samples/real_payload.json.gz`](samples/real_payload.json.gz) | 0.4 MB gz | statistics. Full production sizes — 3,600 candles, thousands of book-ticker rows. BTC. |
| [`samples/real_payload_ETH.json.gz`](samples/real_payload_ETH.json.gz) | 0.5 MB gz | the same for ETH. |
| [`samples/real_payload_SOL.json.gz`](samples/real_payload_SOL.json.gz) | 0.2 MB gz | the same for SOL. |
| [`samples/real_payload_XRP.json.gz`](samples/real_payload_XRP.json.gz) | 0.2 MB gz | the same for XRP. |

Start with the small one, then run against the real one before you submit: that is where a
model that looks fast on the sample discovers it scales with row count. Run the ETH, SOL
and XRP captures too if you compete on those assets: their prices are on a different
scale, which is where a hard-coded dollar constant shows up.

**Validate your model against them** with
[`client/validate.py`](client/validate.py) — it calls your entrypoint the way the
evaluation runtime does, checks the response contract (100 finite, positive,
non-decreasing values), and times it:

```bash
uv run --no-project --with numpy python client/validate.py \
    --entrypoint my_model.model --payload samples/real_payload.json.gz
```

It checks the contract, not your accuracy — passing means the runtime will accept your
output, nothing more.

Note both captures were taken in a live market, so they show one moment rather than a
typical one. `futures.candles_1s.complete_history` is `False` in them, which is realistic:
futures candles build from the trade stream and take an hour to fill.

## Prompt dataset

Real prompts with their outcomes, for studying where your model wins and loses. Every UTC day,
500 prompts per asset are picked at random from that day's prompts, so `time`, `event` and
`event_delayed` keep their natural proportions. The last **7 days** are available.

**Download** with [`client/download_dataset.py`](client/download_dataset.py), signed with your
hotkey. You must be an active participant. Each request counts as one of your **2 per UTC day** and
returns links valid for **15 minutes**; the script downloads everything at once. Running it again
for a day you already have in full uses no download and transfers nothing, and after an interrupted
run it fetches only the missing files.

```bash
uv run --no-project --with "bittensor>=11,<12" python client/download_dataset.py --list
uv run --no-project --with "bittensor>=11,<12" python client/download_dataset.py \
  --wallet my_coldkey --hotkey my_hotkey --day 2026-10-29 --assets BTC,ETH
```

**Files**, per day:

Files land in `<out>/<day>/<build>/`. A day can be rebuilt, and each build keeps its own folder, so
files from two builds never mix.

| file | who sees it | what it holds |
|---|---|---|
| `<ASSET>/prompts.jsonl.gz` | every participant | one line per prompt: what happened and how the field did |
| `<ASSET>/payloads.jsonl.gz` | every participant | `{"prompt_id", "payload"}`: the payload of each prompt, in the format above |
| `own/<hotkey>/<ASSET>.jsonl.gz` | **only you** | your answer to each of those prompts |

No participant is named in the shared files, and nobody can download another participant's
answers. Several of your hotkeys can share one output folder: shared files are kept once per build,
answers under each hotkey.

**`prompts.jsonl.gz`**, one line per prompt:

```json
{
  "prompt_id": "SOL-1793214140780",
  "asset": "SOL",
  "kind": "event_delayed",
  "current_time_ms": 1793214140780,
  "target_time_ms": 1793214150780,
  "realized_price": 102.1171,
  "miners_asked": 29,
  "miners_answered": 28,
  "crps_best": 0.0193,
  "crps_median": 0.0272,
  "crps_p95": 0.0369,
  "pool": {"percentiles": [101.928, 101.998, ...], "crps": 0.0277}
}
```

- `realized_price` is the spot microprice at `target_time_ms`: what every answer to the prompt is
  scored against.
- `miners_answered` counts valid answers near the price; a forecast for another asset's price counts
  as a miss.
- `crps_best`, `crps_median`, `crps_p95`: the field's scores on this prompt, lower is better.
  `crps_p95` is what a missed prompt is charged.
- `pool`: every valid answer combined with equal weights, and its score. A baseline to beat.

**`own/<hotkey>/<ASSET>.jsonl.gz`**, one line per prompt you were asked:

```json
{"prompt_id": "SOL-1793214140780", "status": "CORRECT", "elapsed_ms": 0.97, "within_budget": true,
 "percentiles": [102.003, 102.038, ...], "crps": 0.0251, "counted_as_miss": false, "charged": null}
```

A timeout or other miss reads `"crps": null, "counted_as_miss": true` and `"charged"`, the
prompt's `crps_p95`.

**How the payloads are made.** They are rebuilt from our recorded market feeds, holding exactly what
we had received at `current_time_ms` and nothing later. A live payload's Binance data can include a
few milliseconds received just after `current_time_ms`, so the two can differ by those messages.
`event` and `event_delayed` prompts share one payload, as live: the delay holds back the question,
not the data. The trigger is rebuilt as `{"kind", "venue"}` only; a live trigger's `delay_ms` is not
included. Prompts before 2026-10-28 12:19 UTC read `event` for both kinds, because the delay was not
recorded until then.
