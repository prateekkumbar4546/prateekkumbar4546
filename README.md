# Prateek Kumar Kumbar

**GenAI engineer. Forward deployed engineer. Senior Data Scientist.**

I build agent systems that can be graded, gated, and rolled back:
eval harnesses, contract-graded agent loops, and the deployment
tooling that decides whether a customer GenAI pilot survives
production. Five to six years across data science, machine learning,
AI, and GenAI. Senior Data Scientist working on last-mile
delivery ML. MS in Applied Data Science, Syracuse University.

Most of what is here is new and still finding its audience, so the
READMEs state the limits plainly, synthetic benchmarks are labelled
synthetic, and negative results stay up.

## Flagship GenAI: agents, evals, deployment

- **[agent-loop-contracts](https://github.com/prateekkumbar4546/agent-loop-contracts)**
  (v0.11.0) - contract-graded agent loops. Every step is graded
  against preconditions, postconditions, invariants, trajectory
  rules, and a budget governor before it stands. A failing step rolls
  back to the last verified checkpoint, trajectory diffing makes agent
  changes reviewable like code diffs, and failure traces compile into
  regression evals. Version 0.11.0 adds checkpoint and resume
  contracts: a resumed run is held to its checkpoint, so state,
  step, budget, and effect history carry across a restart and the
  split run grades equivalent to the uninterrupted run. The
  checkpoint fingerprint is tamper evidence, not a signature.
  Version 0.10.0 added delegation contracts:
  authority may only narrow as work is handed down, sibling grants
  reserve against the parent envelope, and scope is attributed per
  actor. Version 0.9.0 added provenance contracts for untrusted flow
  into privileged tools, and 0.8.0 contract composition:
  alternatives, quorums, exactly-one, and guarded rules that fail
  closed on unknown ground, after temporal deadline contracts,
  stall and cycle detection, contract gap fuzzing, exactly-once
  effect contracts, and counterexample minimisation. Seeded
  delegation cases: 10 of 10 planted authority faults caught, 0 false
  positives on 10 clean near misses. Provenance seeded cases: 8 of 8
  planted flows caught, 0 false positives on 8 clean near misses.
  Composition seeded cases: 8 planted failures caught, 0 false
  positives on 8 clean near misses. Resume seeded cases: 12 of 12
  planted resume faults caught, 0 false positives on 12 clean near
  misses. Benchmark: 17 of 17 faulty scenarios detected, 0 false
  positives on 11 clean scenarios. 482 tests.
- **[agent-eval-harness](https://github.com/prateekkumbar4546/agent-eval-harness)**
  (v0.6.0) - evals for agents that fail loudly. Grades the answer,
  tool calls, trajectory, and output contract, accounts for cost and
  latency, and gates regressions against a baseline run in CI. Version
  0.6.0 adds per-tag slice comparison with Holm correction, naming
  masked regressions where the headline improves while one slice
  collapses. Version 0.5.0 added per task pass rate intervals next to
  pass@k and pass^k, and version 0.3.0 added pass@k and pass^k sampling, so capability and reliability
  are different numbers: on the synthetic smoke suite a sometimes
  right example scores pass@3 1.000 and pass^3 0.100, with the
  observed cost of all attempts attached. Version 0.2.0 added
  statistical comparison (Wilson intervals, a paired bootstrap over
  tasks, and an exact McNemar test) and repeated-run stability that
  names flaky tasks. Smoke suite: good example 15 of 15, bad example
  0 of 15, seeded faults caught 42 of 42. 259 tests.
- **[agent-loop-runtime](https://github.com/prateekkumbar4546/agent-loop-runtime)**
  (v0.3.0) - an agent loop runtime with planning, tool use,
  reflection, and hard budget limits. Version 0.3.0 adds a per-tool
  circuit breaker, after near-duplicate loop detection in 0.2.0. On
  seeded mock tasks the loop scored 0.9819 against 0.6978 for a
  single-shot baseline, at about five times the tokens. Mock tasks
  with stated limits, not provider measurements. 104 tests.
- **[fde-toolkit](https://github.com/prateekkumbar4546/fde-toolkit)**
  (v0.3.0) - forward deployed engineer toolkit for GenAI deployments:
  RAG eval, prompt version eval pinned to runs, LLM observability
  grouped and priced, readiness gates, and discovery to handoff
  templates. Version 0.3.0 adds a deployment gate: one go or no-go
  verdict over readiness, trace, and RAG signals that fails closed on
  missing evidence. Synthetic demo, labelled synthetic. 107 tests.

Writing on this work:
[checkpoint and resume contracts](https://prateekkumbar4546.github.io/writing/checkpoint-resume-equivalence-restart-balance-100-agent-loop-contracts.html),
[contract-graded agent loops](https://prateekkumbar4546.github.io/writing/contract-graded-agent-loops.html),
[pass@k and pass^k](https://prateekkumbar4546.github.io/writing/agent-eval-pass-at-k-pass-pow-k-capability-reliability.html),
[grading trajectories and cost](https://prateekkumbar4546.github.io/writing/agent-eval-harness-graders-trajectory-cost-gates.html),
[FDE eval gates](https://prateekkumbar4546.github.io/writing/fde-eval-gates-rag-prompt-observability.html),
and
[ordering contracts](https://prateekkumbar4546.github.io/writing/ordering-contracts-delivered-before-shipped.html).

## Contracts layer

**[holds](https://github.com/prateekkumbar4546/holds)** (v0.17.0) -
contracts for Python data code, the layer under the agent work. Prove
a function within stated bounds, or get the counterexample. Verdicts
are graded by how strong the evidence actually is: `PROVED_BOUNDED`
(exhaustive over a stated domain, and only that domain), `TESTED`
(seeded random search, no counterexample in N cases), `FAILED` (a
concrete counterexample, shrunk to a small case), and `VACUOUS` (the
contract accepts wrong outputs too, so it proves nothing, and the
report says so instead of passing quietly).

The same idea covers dataframe invariants over plain dict rows:
leakage, schema and uniqueness, point in time joins, deduplication
and idempotency, aggregation conservation, distribution drift,
referential integrity, reconciliation, freshness, value
domains, ordering, cross-field implication (delivered implies a
delivery time, a refund no larger than the amount paid), and
interval overlap and coverage gaps (no double-booked room, no two
prices in force on one day), and monotonic sequences (a cumulative
counter reset or a quota refill fails naming both rows), and cadence
(successive events in each group at most a stated gap apart, so a
heartbeat feed that stalls and recovers fails naming the rows around
the hole). Current results, with limits: 42 of 42
seeded faults caught, 386 tests, and a 20-task suite where reference
implementations pass 20/20 and 40/40 seeded faults are caught with counterexamples. No external
submissions to the suite yet.

## Applied ML evidence

- **[TableLift](https://github.com/prateekkumbar4546/tablelift)** -
  PDF tables to clean Excel, CSV, or JSON, ruled and borderless
  tables included, from a CLI, service, and plugin package. Not
  deployed yet, and not on PyPI yet.
- **[delivery-time-quantiles](https://github.com/prateekkumbar4546/delivery-time-quantiles)**
  (v0.10.0) - calibrated quantile forecasts for last-mile delivery
  time, with split-conformal intervals, Mondrian per-city
  calibration, adaptive conformal calibration for drift, per-quantile
  calibration with weighted interval score, paired score comparison
  with a bootstrap interval on identical rows, and cross-city
  holdouts, on public or synthetic data only. The demo shows coverage
  dropping on future and held-out-city data, which is the point of
  measuring it. 94 tests.
- **[rea-hunt](https://github.com/prateekkumbar4546/rea-hunt)** -
  evidence-gated vulnerability hunting for JS/Electron and native
  binaries. No finding is reported unless it cites the exact evidence
  behind it. Lawful, in-scope targets only.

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

Co-author, "Unified Framework of Dimensionality Reduction and Text
Categorization", International Journal of Engineering and
Technology, 2018. DOI: 10.14419/ijet.v7i3.29.21397.

## How I work

- Evals first. Grade the answer, the trajectory, and the bill.
- Guardrails at runtime, not just dashboards after the damage.
- Ship a working version, with tests and a README, before talking
  about it.
- Publish the scoreboard, including negative results, and say what a
  result does not show, next to the result.
- Paper only for trading research. Security research is lawful and
  in-scope only.

## Contributing

Issues and pull requests are welcome. Look for `good first issue` in
each repo, and please read that repo's CONTRIBUTING.md first. A
counterexample that breaks a claim in a README is a good issue too.

## Find me

- Portfolio and writing: https://prateekkumbar4546.github.io/
- LinkedIn: https://www.linkedin.com/in/prateekkk/
