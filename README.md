# Prateek Kumar Kumbar

**GenAI engineer. Forward deployed engineer. Senior Data Scientist.**

I build agent systems that can be graded, gated, and rolled back:
eval harnesses, contract-graded agent loops, and the deployment
tooling that decides whether a customer GenAI pilot survives
production. Five to six years across data science, machine learning,
AI, and GenAI. Senior Data Scientist working on production ML at
scale. MS in Applied Data Science, Syracuse University.

Most of what is here is new and still finding its audience, so the
READMEs state the limits plainly, synthetic benchmarks are labelled
synthetic, and negative results stay up.

## Start here

| Project | What it does | Latest release |
| --- | --- | --- |
| [TableLift](https://github.com/prateekkumbar4546/tablelift) | PDF tables to clean Excel, CSV, TSV, or JSON, ruled, borderless, and shaded-row tables included. One command reproduces its benchmark slices. 249 end-to-end checks. | [v0.2.0](https://github.com/prateekkumbar4546/tablelift/releases) |
| [agent-eval-harness](https://github.com/prateekkumbar4546/agent-eval-harness) | Evals for agents that fail loudly. Grades the answer, tool calls, trajectory, and output contract, accounts for cost and latency, and gates regressions against a baseline in CI. | [v0.41.0](https://github.com/prateekkumbar4546/agent-eval-harness/releases) |
| [agent-loop-contracts](https://github.com/prateekkumbar4546/agent-loop-contracts) | Contract-graded agent loops. Every step is graded against preconditions, postconditions, invariants, trajectory rules, and a budget governor before it stands. A failing step rolls back to the last verified checkpoint. | [v0.38.0](https://github.com/prateekkumbar4546/agent-loop-contracts/releases) |
| [agent-loop-runtime](https://github.com/prateekkumbar4546/agent-loop-runtime) | Agent loop runtime with planning, tool use, reflection, hard budget limits, deadline budget propagation, fallback chains, and prompt prefix cache planning for KV reuse. | [v0.35.0](https://github.com/prateekkumbar4546/agent-loop-runtime/releases) |
| [fde-toolkit](https://github.com/prateekkumbar4546/fde-toolkit) | Forward deployed engineer toolkit for GenAI deployments: RAG eval, prompt version eval pinned to runs, LLM observability grouped and priced, readiness and canary gates, and discovery to handoff templates. | [v0.22.0](https://github.com/prateekkumbar4546/fde-toolkit/releases) |
| [holds](https://github.com/prateekkumbar4546/holds) | Contracts for Python data code. Prove a function within stated bounds, or get the counterexample. Verdicts are graded by how strong the evidence actually is, including VACUOUS when a contract proves nothing. | [v0.31.0](https://github.com/prateekkumbar4546/holds/releases) |

Each README opens with a 60-second install and demo path from source.
None of these is on PyPI yet, and the READMEs say so where a similar
package name exists.

## Writing

Selected articles, each from real project results with limits stated:

- [Contract-graded agent loops](https://prateekkumbar4546.github.io/writing/contract-graded-agent-loops.html)
- [Grading trajectories and cost](https://prateekkumbar4546.github.io/writing/agent-eval-harness-graders-trajectory-cost-gates.html)
- [pass@k and pass^k: capability is not reliability](https://prateekkumbar4546.github.io/writing/agent-eval-pass-at-k-pass-pow-k-capability-reliability.html)
- [Prompt prefix cache planning and KV reuse](https://prateekkumbar4546.github.io/writing/prompt-prefix-cache-planning-kv-reuse-agent-loop-runtime.html)
- [FDE eval gates for RAG, prompts, and observability](https://prateekkumbar4546.github.io/writing/fde-eval-gates-rag-prompt-observability.html)
- [Termination certificates: a loop must finish](https://prateekkumbar4546.github.io/writing/termination-certificates-loop-must-finish-agent-loop-contracts.html)

Full index: https://prateekkumbar4546.github.io/writing/

## Publications

- Co-author, "Unified Framework of Dimensionality Reduction and Text
  Categorization", International Journal of Engineering and
  Technology, 2018. DOI: 10.14419/ijet.v7i3.29.21397.
- Author, "Prove the contract, not the code: evidence-graded
  verification for Python data pipelines", Zenodo, 2026. Preprint,
  not peer reviewed. DOI: 10.5281/zenodo.25696885.
- Author, "Where PDF Table Extraction Fails: A Reproducible Tiered
  Benchmark and a Shipped Borderless Fallback", Zenodo, 2026.
  Preprint, not peer reviewed. DOI: 10.5281/zenodo.25845983.

## Also here

- [delivery-time-quantiles](https://github.com/prateekkumbar4546/delivery-time-quantiles):
  calibrated quantile forecasts with split-conformal intervals and
  drift adaptation, on public or synthetic data only.
- [rea-hunt](https://github.com/prateekkumbar4546/rea-hunt):
  evidence-gated vulnerability hunting. No finding is reported unless
  it cites the exact evidence behind it. Lawful, in-scope targets only.
- Smaller experiments: paper-only trading backtests with negative
  results published, and contract-first language components. Student-era
  ML notebooks stay public for transparency; they are history, not
  current work.

## How I work

- Evals first. Grade the answer, the trajectory, and the bill.
- Guardrails at runtime, not just dashboards after the damage.
- Ship a working version, with tests and a README, before talking
  about it.
- Publish the scoreboard, including negative results, and say what a
  result does not show, next to the result.

## Contributing

Issues and pull requests are welcome. Look for `good first issue` in
each repo, check the Discussions tab, and please read that repo's
CONTRIBUTING.md first. A counterexample that breaks a claim in a
README is a good issue too.

## Find me

- Portfolio and writing: https://prateekkumbar4546.github.io/
- LinkedIn: https://www.linkedin.com/in/prateekkk/
- ORCID: https://orcid.org/0009-0004-3194-6672
