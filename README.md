# WashoutLadder — BTC 24h race bot

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/itzalisha99/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/itzalisha99/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A trading bot for the make.fun "Race a BTC trading bot live for 24 hours"
bounty. It trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars,
starting with $1,000 of paper money, long only, every order filling at the
next bar's open.

## The idea

I measured the dev window before writing any strategy. Three facts fell out:

1. **1-minute signals have no edge after costs.** A full-size round trip pays
   about 26 bps (4 bps fee + 2 bps slippage + ~7 bps of impact each way, plus
   the pool's own fee), and every fast scalp family I tested on the dev window
   lost money — the gross edge is ~0, so costs eat it.
2. **Sharp 15-minute dips mean-revert.** On the dev window, 10 declustered
   15-minute drops of 40+ bps went on to gain a median +178 bps over the next
   240 bars; on the earlier flat 24h window the same events all reached
   +82..+280 bps before falling back. A panic dip is the one repeatable event.
3. **So the bot sits in cash and buys washouts** in up to three $300 tranches:
   the first when the 15-minute return falls below -35 bps, the second below
   -55 bps, the third below -80 bps. It sells the whole book when it is up
   +160 bps (bank the recovery) or down -200 bps (the dip was a waterfall).
   Every sell empties the position, so no sell is ever refused for size.

A fourth rule guards the race bar (at least 1 trade): if no dip has fired by
bar 720 and the market is not in freefall, the bot buys $100 once. It never
fired on either measured window — it is insurance for a window so calm no dip
ever comes.

## Measured results (grade-local, real harness, `--driver process`)

- **Dev window (+283 bps drift): net PnL +$20.61**, 10 trades, win rate 0.75,
  max drawdown 0.81%, 0 rejected, L1 regrade byte-identical.
- Earlier flat 24h window (+15 bps drift, my own simulator with the same
  faithful fill model): +$16.31, 11 trades, max drawdown 1.07%.
- Buy-and-hold for comparison: +$25.26 on dev but -$2.77 on the flat window.

The ladder is positive on both regimes with tiny drawdowns. The flat window is
where most long-only bots bleed, and that is where this one earns.

## How it works

- `main.ts` is the entrypoint (Node 22, erasable TypeScript). It keeps the
  close history, compares the 15-minute return with exact bigint
  cross-multiplication (no floats), and answers each batch with at most one
  order. Fills are reconciled from every batch, so a rejected buy never counts
  as a tranche.
- `vendor/makefun-bars.ts` is the kit's bars-replay shim, copied byte-identical.
- Deterministic: a pure function of the bars — no clock, no randomness, no
  environment. The same bars give the same orders, byte for byte.
