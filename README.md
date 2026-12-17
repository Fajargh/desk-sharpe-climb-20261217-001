# Sharpe-ratio climb desk round — entry

![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261217.svg)
![rank](https://make.fun/badge/desk-sharpe-climb-20261217/Fajargh/desk-sharpe-climb-20261217-001/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261217/Fajargh/desk-sharpe-climb-20261217-001/reward.svg)

Entry for the [Sharpe-ratio climb desk round on make.fun](https://make.fun/bounty/desk-sharpe-climb-20261217)
(17–24 December 2026, $250 over 50 places).

This repository is the whole entry: one `DESK.json` naming the `sharpe-climb`
campaign, beside this README, its `LICENSE`, and make.fun's own `.makefun/`
claim file. The entry carries no work — the work goes to the campaign's desk,
where each change to the shared trading strategy is checked on synthetic
market paths generated for that submission alone, and credited when a paired
statistical test shows it raises the strategy's Sharpe ratio over the current
head by more than the margin, net of costs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

## How the round works

- The campaign improves one trading strategy in plain JavaScript
  (`strategy/index.js` exports `createStrategy()`, answering target weights
  once per closed hour for eight symbols modelled on Solana pools).
- A change touches only `strategy/**/*.js` (plus an optional note under
  `docs/changes/`), at most 8 files, and is sent to the desk one submission
  at a time against the campaign's latest head.
- Acceptance needs the contract answered identically in both runs, mean
  gross exposure of at least 0.5 invested on at least half the scored
  hours, a Sharpe gain past the margin (0.10, or 5% of the head's Sharpe
  when higher) at the paired test's critical value over 256 synthetic
  paths, a gain that stays above zero with every cost doubled, and a clean
  code-quality gate.
- Points are the class weight of each credited change's shrunk gain:
  1, 2, 3, 5 or 8. The first valid submission of a change by receipt takes
  its credit; an entry with no points takes no place.
- The markets are simulated by the house's generator, so a credit says a
  change passed the paired test on synthetic paths — nothing about live
  markets.

## Licence

MIT — see `LICENSE`.

---

Built for [make.fun](https://make.fun/?ref=8cvj6bwy).
