# Prateek Kumar Kumbar

**GenAI engineer. Forward deployed engineer. Senior Data Scientist.**

I build agent systems that can be graded, gated, and rolled back:
eval harnesses, contract-graded agent loops, and the deployment
tooling that decides whether a customer GenAI pilot survives
production. Five to six years across data science, machine learning,
AI, and GenAI. Senior Data Scientist working on production
ML at scale. MS in Applied Data Science, Syracuse University.

Most of what is here is new and still finding its audience, so the
READMEs state the limits plainly, synthetic benchmarks are labelled
synthetic, and negative results stay up.

## Flagship GenAI: agents, evals, deployment

- **[agent-loop-contracts](https://github.com/prateekkumbar4546/agent-loop-contracts)**
  (v0.18.0) - contract-graded agent loops. Every step is graded
  against preconditions, postconditions, invariants, trajectory
  rules, and a budget governor before it stands. A failing step rolls
  back to the last verified checkpoint, trajectory diffing makes agent
  changes reviewable like code diffs, and failure traces compile into
  regression evals. Version 0.18.0 adds budget reservation expiry and
  reclamation: a stalled child reservation returns its unspent units
  to the parent pool at expiry, committed spend is never reclaimed,
  and spend or renewal after expiry is refused by name. Version
  0.17.0 added circuit breaker contracts:
  a failing dependency stops getting called, and a probe after the
  cooldown decides recovery. Every admission must be settled with a
  recorded success or failure, so successes cannot be invented to
  close a breaker, a refused call never executes, one probe failure
  reopens the breaker with a grown cooldown, and a late outcome from
  a call admitted before the trip neither closes the breaker nor
  extends the cooldown. Version 0.16.0 added lease and fencing contracts:
  a paused worker that wakes up after a takeover is fenced out by
  token arithmetic, not timing luck. Every takeover mints a higher
  fencing token, and a write under a stale, expired, released, or
  wrong-holder token is refused before it runs. Version 0.15.0 added
  compensation contracts: an
  irreversible effect with no declared, idempotent undo is refused
  before it commits, rollback runs compensations in strict reverse
  order, and a failed compensation is reported by name and retried,
  never swallowed. Version 0.14.0 added approval contracts, consent
  bound to one exact action. Version 0.13.0 added termination certificates:
  finishing is a checked proof obligation, not a budget running out.
  A certificate names a ranking measure over numeric state keys, and
  every accepted step must strictly decrease it, apart from a bounded
  number of grace steps that may hold it equal and never grow it. A
  single integer key carries an exact step bound. Float and multi-key
  measures report no bound rather than an invented one. Version
  0.12.0 added fork-join branch contracts, so parallel branches merge
  against the fork point or the join refuses, naming the branches,
  key, and values in conflict. Version 0.11.0 added checkpoint and
  resume contracts, and 0.10.0 delegation contracts:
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
  misses. Fork-join seeded cases: 12 planted join faults caught, 0
  false positives on 12 clean near misses. Termination seeded cases:
  5 planted breaks caught, 0 false positives on 4 clean near misses.
  Compensation seeded cases: 8 of 8 planted breaks caught, 0 false
  positives on 8 clean near misses. Lease seeded cases: 9 of 9
  planted breaks caught, 0 false positives on 9 clean near misses.
  Circuit breaker seeded cases: 9 planted breaks caught, 0 false
  positives on 9 clean near misses. Benchmark: 22 of 22 faulty
  scenarios detected and prevented, 0 false positives on 16 clean
  scenarios. 722 tests.
- **[agent-eval-harness](https://github.com/prateekkumbar4546/agent-eval-harness)**
  (v0.13.0) - evals for agents that fail loudly. Grades the answer,
  tool calls, trajectory, and output contract, accounts for cost and
  latency, and gates regressions against a baseline run in CI. Version
  0.13.0 adds a paired sequential probability ratio test, so a
  comparison can stop early with valid error rates instead of
  peeking at a fixed-sample test. Version 0.12.0 added a quality, cost, and latency Pareto frontier across
  runs: a run dominates another when it is at least as good on every
  axis and strictly better somewhere, dominated runs are layered with
  their dominators named, identical twins both stay on the frontier,
  and selection under a cost or latency budget filters first and
  ranks second, with epsilon tolerances so a gap inside run to run
  noise is not read as a verdict. Version 0.11.0 added repeatability
  analysis: flip rate, Fleiss kappa across runs, a noise floor next
  to the observed spread, and a runs-needed estimate, so a gate
  threshold smaller than the noise is named a coin toss instead of
  passing quietly. Version
  0.10.0 added a suite hygiene audit: duplicate tasks, contradictory
  labels, near-duplicate prompts, leaked answers, and weight
  concentration, with effective task count, so the eval is audited
  before it audits the agent. Version 0.9.0 added a bundled demo
  suite and install path, so a first run needs no checkout. Version 0.8.0 added judge calibration against gold labels: Cohen's kappa, per
  class precision, recall, and F1, and expected calibration error when
  confidences are supplied, so an always-pass judge that is 90 percent
  accurate on a 90 percent passing gold set scores kappa 0 and cannot
  certify a release. Version 0.7.0 added run-over-run trend detection
  for slow drift no single step gate catches, and 0.6.0 per-tag slice
  comparison with Holm correction, naming
  masked regressions where the headline improves while one slice
  collapses. Version 0.5.0 added per task pass rate intervals next to
  pass@k and pass^k, and version 0.3.0 added pass@k and pass^k sampling, so capability and reliability
  are different numbers: on the synthetic smoke suite a sometimes
  right example scores pass@3 1.000 and pass^3 0.100, with the
  observed cost of all attempts attached. Version 0.2.0 added
  statistical comparison (Wilson intervals, a paired bootstrap over
  tasks, and an exact McNemar test) and repeated-run stability that
  names flaky tasks. Smoke suite: good example 15 of 15, bad example
  0 of 15, seeded faults caught 62 of 62. 452 tests.
- **[agent-loop-runtime](https://github.com/prateekkumbar4546/agent-loop-runtime)**
  (v0.8.0) - an agent loop runtime with planning, tool use,
  reflection, and hard budget limits. Version 0.8.0 adds prompt
  prefix cache planning: block aligned KV reuse, shared-block
  admission so unique suffixes cannot evict the shared prefix, and
  cache-aware ordering inside priority tiers. In the seeded eval,
  interleaved groups sharing 512 token prefixes reused 0 mean
  tokens in arrival order and 5,222 planned, while grouped, unique,
  and oversize prefixes gained nothing, stated plainly. Version
  0.7.0 added graceful
  degradation fallback chains: when a primary tool fails, ordered
  substitute tools are tried inside the same step instead of
  spending a model call on the pivot, and every fallback attempt
  goes through the full execution path, deadline slice, allowlist,
  circuit breaker, rate limiter, and budget charge included.
  Validation errors and allowlist denials never trigger a fallback,
  because degrading around a caller error would mask the bug. In
  the seeded eval, a primary outage succeeded in 1.00 of scenarios
  with the chain against 0.00 without, a healthy primary was
  untouched, and with both tools down success stayed 0.00 on both
  sides at higher token cost, stated plainly. Version 0.6.0 added deadline
  budget propagation: every tool call is granted a slice of the
  remaining wall-clock budget before it starts, ordinary tools cannot
  spend the cleanup reserve, and a call that cannot get the minimum
  slice is denied before it runs. In the seeded eval, cleanup and
  finish success was 1.00 with the policy against 0.00 without, at
  mean work successes of 0.00 against 2.00 because late output is
  discarded, stated plainly. Version 0.5.0 added per-tool
  rate limiting: a token bucket per tool, denied calls run no handler
  and charge nothing, and bucket state survives checkpoint and resume.
  In the seeded eval a burst ran 30 handler calls limited against 209
  unlimited, at the same step count, stated plainly. Version 0.4.0
  added circuit
  breaker cooldown backoff: each failed half-open probe grows the
  cooldown, so a tool that stays down is probed less often, with no
  random jitter, so checkpoints and replay stay exactly reproducible.
  In the seeded eval, long-outage probes fell from 200 with a fixed
  cooldown to 40 with backoff, while recovery was detected later,
  stated plainly. Version 0.3.0 added a per-tool circuit breaker,
  after near-duplicate loop detection in 0.2.0. On seeded mock tasks
  the loop scored 0.9819 against 0.6978 for a single-shot baseline, at
  about five times the tokens. Mock tasks with stated limits, not
  provider measurements. 242 tests.
- **[fde-toolkit](https://github.com/prateekkumbar4546/fde-toolkit)**
  (v0.7.0) - forward deployed engineer toolkit for GenAI deployments:
  RAG eval, prompt version eval pinned to runs, LLM observability
  grouped and priced, readiness gates, and discovery to handoff
  templates. Version 0.7.0 adds an inference budget gate for model
  swaps: cost per successful task with failures in the numerator,
  p95 latency, token budgets, a KV cache hit rate floor, and a
  success floor, each judged by confidence interval with no
  invented defaults. Version 0.6.0 added shadow mode comparison: paired
  baseline and candidate records judged by non-inferiority tests on
  the paired differences, so an interval straddling the margin
  holds for more shadow traffic instead of forcing a verdict, and
  join integrity failures fail closed to hold. In the seeded eval,
  clean candidates advance 40 of 40 and severe regressions reject
  40 of 40, on synthetic templates, stated plainly. Version 0.5.0
  added a canary rollout decision: baseline
  against canary guardrails with promote, hold, and rollback verdicts,
  failing closed to hold on missing or undersized evidence. Version
  0.4.0 added gate evidence bundles: the inputs,
  effective thresholds, and gate report packaged with SHA-256 digests,
  so a quoted verdict can be recomputed and audited later, with
  optional HMAC signing. Digests give integrity, not authenticity, and
  the docs state that limit plainly. In the seeded eval, eleven tamper
  families are each detected 40 of 40. Version 0.3.0 added a
  deployment gate that fails closed on missing evidence. Synthetic
  demo, labelled synthetic. 242 tests.

Writing on this work:
[prompt prefix cache planning](https://prateekkumbar4546.github.io/writing/prompt-prefix-cache-planning-kv-reuse-agent-loop-runtime.html),
[inference budget gate](https://prateekkumbar4546.github.io/writing/inference-budget-gate-cost-per-success-fde-toolkit.html),
[as-of join contracts](https://prateekkumbar4546.github.io/writing/as-of-join-contracts-future-price-priced-order-holds.html),
[budget reservation expiry](https://prateekkumbar4546.github.io/writing/budget-reservation-expiry-stalled-holder-agent-loop-contracts.html),
[Pareto frontier analysis](https://prateekkumbar4546.github.io/writing/pareto-frontier-quality-cost-latency-agent-eval-harness.html),
[lease and fencing contracts](https://prateekkumbar4546.github.io/writing/lease-fencing-contracts-stale-holder-overwrites-takeover-agent-loop-contracts.html),
[compensation contracts](https://prateekkumbar4546.github.io/writing/compensation-contracts-half-finished-saga-undoes-itself-agent-loop-contracts.html),
[termination certificates](https://prateekkumbar4546.github.io/writing/termination-certificates-loop-must-finish-agent-loop-contracts.html),
[checkpoint and resume contracts](https://prateekkumbar4546.github.io/writing/checkpoint-resume-equivalence-restart-balance-100-agent-loop-contracts.html),
[contract-graded agent loops](https://prateekkumbar4546.github.io/writing/contract-graded-agent-loops.html),
[pass@k and pass^k](https://prateekkumbar4546.github.io/writing/agent-eval-pass-at-k-pass-pow-k-capability-reliability.html),
[grading trajectories and cost](https://prateekkumbar4546.github.io/writing/agent-eval-harness-graders-trajectory-cost-gates.html),
[FDE eval gates](https://prateekkumbar4546.github.io/writing/fde-eval-gates-rag-prompt-observability.html),
and
[ordering contracts](https://prateekkumbar4546.github.io/writing/ordering-contracts-delivered-before-shipped.html).

## Contracts layer

**[holds](https://github.com/prateekkumbar4546/holds)** (v0.19.0) -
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
the hole), schema evolution (backward and forward compatibility
checked field by field, every breaking change named, a rename
reported as removal plus addition), and as-of joins (the joined
table checked row by row against the stated backward, forward, or
nearest match, with tolerance and ambiguity named). Current
results, with limits: 48 of 48 seeded faults caught, 460 tests, and a 20-task suite where reference
implementations pass 20/20 and 40/40 seeded faults are caught with counterexamples. No external
submissions to the suite yet.

## Applied ML evidence

- **[TableLift](https://github.com/prateekkumbar4546/tablelift)** -
  PDF tables to clean Excel, CSV, TSV, or JSON, ruled, borderless,
  and shaded-row tables included, from a CLI, service, and plugin
  package. Synthetic benchmark slices with known ground truth
  locate the failure modes: mixed ruled and borderless pages,
  stacked and side-by-side tables, prose around tables, rotated
  pages, multi-page continuations, wrapped cells, and shaded rows
  each return every table exact after their fix, with the limits
  stated next to the numbers. 151 end-to-end checks. Not deployed
  yet, and not on PyPI yet.
- **[delivery-time-quantiles](https://github.com/prateekkumbar4546/delivery-time-quantiles)**
  (v0.11.0) - calibrated quantile forecasts for delivery
  time, with split-conformal intervals, Mondrian per-city
  calibration, adaptive conformal calibration for drift, per-quantile
  calibration with weighted interval score, paired score comparison
  with a bootstrap interval on identical rows, a tail exceedance
  report that prices how far past a p90 promise the breaches land,
  not only how often, and cross-city
  holdouts, on public or synthetic data only. The demo shows coverage
  dropping on future and held-out-city data, which is the point of
  measuring it. 101 tests.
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

Author, "Prove the contract, not the code: evidence-graded
verification for Python data pipelines", Zenodo, 2026. Preprint,
not peer reviewed. DOI: 10.5281/zenodo.25696885.

Author, "Where PDF Table Extraction Fails: A Reproducible Tiered
Benchmark and a Shipped Borderless Fallback", Zenodo, 2026.
Preprint, not peer reviewed. DOI: 10.5281/zenodo.25845983.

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
- ORCID: https://orcid.org/0009-0004-3194-6672
