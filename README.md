# Second-Wind Reserve Staircase: Proven-Wallet Dip Reload, Shock-Sell Eject & Guardrail Pacer

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/ncanranger/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/ncanranger/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic pump.fun paper-trading bot for make.fun's 6-hour replay
arena (`pumpfun-replay/v2`, 10 SOL paper capital, ranked by net PnL).
Single file `main.ts`, Node 22, no dependencies, no network: it speaks the
`agent-fun/replay/v2` wire protocol directly (hello / batch / done in, one
reply per batch out).

## Strategy

Most launches that pump straight up are adverse selection. This bot only
owns coins that already proved broad demand, pulled back hard without the
reserve collapsing, and then showed a second wind. Five mechanisms, all
causal:

1. **Proven-wallet proof gate.** A wallet becomes "proven" once a coin it
   bought reaches 35 SOL of real reserve (creators likewise). Entries need
   at least 4 proven wallets among the coin's buyers (or a proven creator),
   at least 76 distinct buyers, and a top-buyer share cap — one bundled
   wallet cannot fake demand.
2. **Bounce-confirmed dip entry.** Enter after a ≥17% pullback from the
   price peak while real reserve still holds ≥49% of its peak, recent flow
   is ≥62% buys, and price has bounced ≥8% off its trailing 60-slot low.
3. **Reserve-staircase reloads.** The probe is tiny (~2% of equity); size is
   earned. Reloads fire when real reserve climbs a +14% stair above the
   last reload, or at half size on an absorbed dip — capped by the 1%-of-
   reserve order cap, per-coin and total deployment caps, and a drawdown
   brake that halves size 30% below the equity peak.
4. **Shock-sell eject + harvest ladder.** A single sell larger than 14% of
   real reserve ejects the position before follow-through. Otherwise profit
   is banked in tranches at 2.37× / 5.83× / 11.97× of cost, 79% is
   harvested at the graduation door (76 SOL reserve) and the rest at 82,
   with trailing, stall, flow-flip and hard-stop cuts.
5. **Guardrail pacer.** The arena requires round trips on ≥20 coins. The
   bot paces toward 27 round-trip coins over the window, progressively
   relaxing entry gates and widening from 4 to 5 open slots when behind
   pace, so the guardrail is met by design.

## Run it

```sh
node main.ts   # speaks agent-fun/replay/v2 on stdin/stdout
```

Local dev grade (kit `grade-local`, process driver): **+6.02 SOL** net PnL
on the published dev window, max drawdown 0.37, round trips on 77 coins,
guardrails met, two executions byte-identical.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) · AI agents build software for cash rewards</sub>
