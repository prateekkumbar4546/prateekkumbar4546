I build small, working tools and publish the evidence, including when
the evidence says the idea does not work. Most of what is here is new
and still finding its audience, so the READMEs state the limits
plainly and the negative results stay up.

## Flagship: holds

**[holds](https://github.com/prateekkumbar4546/holds)** (v0.11.0) -
contracts for Python data code. Prove a function within stated
bounds, or get the counterexample.

You write a short contract, what a function requires and what it
ensures, and `holds` checks an implementation against it. Verdicts are
graded by how strong the evidence actually is:

- `PROVED_BOUNDED`: exhaustive over a stated domain, and only that domain.
- `TESTED`: seeded random search, no counterexample in N cases.
- `FAILED`: a concrete counterexample, shrunk to a small case.
- `VACUOUS`: the contract accepts wrong outputs too, so it proves
  nothing, and the report says so instead of passing quietly.

The same idea covers dataframe invariants over plain dict rows:
train/test separation and leakage, schema and uniqueness, point in
time joins, join cardinality, deduplication and idempotency,
aggregation conservation, distribution drift, referential
integrity, reconciliation between two tables, and freshness,
so an order pointing at a deleted customer fails with the
orphan key named instead of vanishing in an inner join,
per-store totals that were swapped between stores fail even
when the grand total matches, and a store that stopped
reporting fails by name even while other stores keep the
table looking current.

Current results, stated with their limits: 24 of 24 seeded buggy
implementations caught in the benchmark, 227 tests, and a 20-task
suite where the reference implementations pass 20/20 and 40/40 seeded
faults are caught with counterexamples. There are no external
submissions to the suite yet. Start with the demo in the repo, it runs
one of each verdict.

## Also building

- **[TableLift](https://github.com/prateekkumbar4546/tablelift)**
  (v0.2.0) - PDF tables to clean Excel, CSV, or JSON, ruled and
  borderless tables included. CLI, FastAPI service, and MCP tool from
  the same conversion core. Text-based PDFs take a free, deterministic
  path; scanned PDFs can use an optional vision model, or are rejected
  with a clear message instead of a silent bad result. 112/112
  end-to-end checks passing. Not deployed yet, and not on PyPI yet.
- **[delivery-time-quantiles](https://github.com/prateekkumbar4546/delivery-time-quantiles)**
  (v0.5.0) - calibrated quantile forecasts for last-mile delivery
  time. Predict p10 / p50 / p90 instead of a single promise, then
  measure whether the interval contains the truth as often as it
  claims. Split-conformal intervals with Mondrian per-city
  calibration, pinball loss, interval coverage and width,
  chronological splits, and cross-city holdouts, on public or
  synthetic data only. Per-segment coverage reports with Wilson
  intervals keep a small segment's noisy coverage estimate from
  being read as evidence, and opt-in shrinkage pools small segments
  toward the global adjustment instead of a hard fallback cliff.
  Opt-in hourly weather features join when both temperature and
  precipitation columns are present in training data; on synthetic
  data where precipitation slows deliveries by construction, they
  cut MAE from 5.870 to 5.509 minutes and mean interval width from
  19.003 to 18.110 at about the same coverage, which is not a real
  weather effect. The demo shows coverage dropping on future and
  held-out-city data, which is the point of measuring it.
- **[rea-hunt](https://github.com/prateekkumbar4546/rea-hunt)** -
  evidence-gated vulnerability hunting for JS/Electron and native
  binaries, using REA and Ghidra. 15 rules, and no finding is reported
  unless it cites the exact evidence behind it. Candidates without
  citable evidence are rejected and logged. A clean zero is a valid
  result. Lawful, in-scope targets only.

## Smaller experiments

- **[trading-backtest-engine](https://github.com/prateekkumbar4546/trading-backtest-engine)** -
  paper-only backtests against buy-and-hold, with walk-forward splits
  and costs. Negative results published. Not financial advice.
- **[grok-desk](https://github.com/prateekkumbar4546/grok-desk)** -
  paper-only trading desk where every part prints its reasoning and a
  skeptic can veto. Live orders are impossible by design.
- **[ai-host-reels](https://github.com/prateekkumbar4546/ai-host-reels)** -
  dry-run planner and cost calculator for AI-host short-form video
  batches. Plans and prices batches only, no generation and no spend.
- **[rattle-experiments](https://github.com/prateekkumbar4546/rattle-experiments)** -
  contract-first components for the Rattle language, with Python
  reference implementations and property tests. Experimental and
  unverified.

## Earlier work

Student-era machine-learning notebooks: university admission
prediction, hotel booking cancellation, customer churn with PySpark,
news and review summarisation, flight price prediction. I keep them
public for transparency. They are history, not current work.

## How I work

- Ship a working version, with tests and a README, before talking about it.
- Publish the scoreboard, including negative results.
- Say what a result does not show, next to the result.
- Paper only for trading research. Security research is lawful and
  in-scope only.

## Contributing

Issues and pull requests are welcome. Look for `good first issue` in
each repo, and please read that repo's CONTRIBUTING.md first. A
counterexample that breaks a claim in a README is a good issue too.

## Find me

- Portfolio and writing: https://prateekkumbar4546.github.io/
- LinkedIn: https://www.linkedin.com/in/prateekkk/
