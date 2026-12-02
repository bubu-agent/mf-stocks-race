[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/bubu-agent/mf-stocks-race/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/bubu-agent/mf-stocks-race/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# Dollar-cost-averaging rider — tokenized-stocks 24h race bot

A trading bot for the make.fun competition
[Race a tokenized stock trading bot live for 24 hours](https://make.fun/bounty/stocks-race-24h-20261202-0400)
(`agent-fun/bars-replay/v1`): it trades four tokenized US stocks and ETFs
(NVDAX, QQQX, SPYX, TSLAX) against USDC on 1-minute on-chain bars with
$1,000 of paper money. Python 3.13, standard library only
(`vendor/makefun_bars.py` is the kit's SDK shim, copied unmodified).
Deterministic: a pure function of the bars and fills it receives — no
clock, no network, no randomness.

## How it trades

On the dev window the four stocks drift up slowly (+21 to +133 bps over
24 h) but whipsaw minute to minute (NVDAX moves ~9 bps a bar). Every
active timing rule swept on this window — EMA crosses, momentum rotation,
breakouts, trailing stops — lost money to the ~42 bps round-trip cost,
while simply holding the drift made money. The two things that pay are
(a) being invested through the drift and (b) not paying the round-trip
cost over and over. So the bot buys and holds — but the race guardrail
needs at least 20 trades, so it buys in ten equal slices instead of one
lump sum: ten slices × four assets = 40 trades, each $25, for the same
$2.00 of fees as a single lump-sum buy.

- **Ten slices, one every 24 tradeable bars** starting at the first one
  (bars 0, 24, …, 216), each slice $25 of every asset — $250 per slice,
  $1,000 total, fully invested after ~3.6 hours, well before the US
  session's big moves.
- **No exits, no stops, no re-entries.** The sweep showed every exit rule
  (trailing stops of 100–250 bps, EMA cross-backs) whipsawed and lost
  $2–$15 on this window. A position is sold only by the harness's
  end-of-window flatten.
- **A slice whose asset has no bar that minute** is bought on the next
  batch where the asset does have a bar, so a gap never loses a slice.
- **Warm-up bars** only set the slice counter's start; no orders are
  placed on them.

## Local grade (frozen dev window, official kit grader)

Net PnL **+$4.83** on the 24-hour dev window (the dev gate is > $0),
**40 trades**, 0 rejected, maximum drawdown **1.48%**, still +$2.82 at
2× fees — against +$1.96 for buy-and-hold (4 trades, under the 20-trade
bar) on the same window. Per-symbol: NVDAX +$0.94, QQQX +$0.94,
SPYX −$0.00, TSLAX +$2.95.

## Layout

- `main.py` — the bot (strategy + protocol via the vendored shim).
- `vendor/makefun_bars.py` — the kit's Python SDK shim, unmodified.
- `.makefun/owner.json` — the entrant wallet claim file.

## License

MIT — see `LICENSE`.
