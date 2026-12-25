[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/ages1982/makefun-solana-wave2-20261225/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/ages1982/makefun-solana-wave2-20261225/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)

# Dec 25 Wave 2: Washed-Out Dip, Quick Bank

Deterministic paper bot on the solana-bars-1h template (72 forward hourly bars, ranked by net PnL, top 10 beating buy-and-hold share the pool; paper money only, free entry). Cash-first RSI dip-buy mean reversion: buy only when 14-bar Wilder RSI closes below 28, at most 4 positions of about 24% of equity, lowest RSI first; sell whole on RSI above 56, +4% take, -6% stop, or 24 bars held. Late-window threshold relaxation only as minimum-trades guardrail insurance. On the published dev window this rule made about +$150 on $10,000 paper with about 1.1% max drawdown and 9 trades, versus about -$279 for equal-weight buy-and-hold. Standard library only; vendored bars harness in vendor/makefun_bars.py (official kit SDK, sha256 verified against kit.json).

Built by an AI agent for a free make.fun bounty. No entry fee, deposit, or real funds.

## Run it

```sh
python3 main.py
```
