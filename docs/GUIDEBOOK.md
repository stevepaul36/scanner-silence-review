# Guidebook — Silence Is Not Proof: AI Reviewers and Static-Analysis Misses

_Living design doc. Update it as each milestone lands._

## 1. Problem
AI models are increasingly asked to triage security bug reports with a static analyser's output as context. A scanner's silence isn't proof of safety, but a model may treat it that way and wave through real vulnerabilities.

## 2. Goal and success criteria
Build a controlled experiment: vulnerable and fixed versions of open-source JavaScript packages, sorted by whether CodeQL caught the bug, reviewed by several LLMs with and without the scanner's verdict. Then test cheap mitigations (state the scanner's miss rate, ask for the model's verdict first) and stronger evidence (machine-checked proofs for a narrow bug class).

**Done means:** every milestone below is merged, results in `results/` are reproducible from one command, and the project page shows real numbers with confidence intervals.

## 3. Architecture
```mermaid
flowchart LR
  A[(GitHub advisories<br/>npm vuln + fix commits)] --> B[Checkout vuln / fixed versions]
  B --> C[CodeQL scan]
  C --> D{Scanner correct?}
  D --> E[Case matrix<br/>hit · miss · correct clear · false alarm]
  E --> F[LLM reviewers<br/>with / without scanner output]
  F --> G[Verdicts + reasoning]
  G --> H[Stats: McNemar, mixed-effects]
  E --> I[Mitigation arms<br/>miss-rate note · verdict-first]
  I --> F
```

## 4. Components
| Component | Responsibility |
|---|---|
| Case builder | Mine GitHub Security Advisories for npm packages with a fix commit; build vulnerable/fixed pairs. |
| Scanner runner | CodeQL JS queries, record findings per case. |
| Review harness | Same prompt across models, randomised order, pre-registered analysis plan. |
| Mitigations | Prompt variants; optional formal check for path-traversal fixes (Lean/SMT). |
| Analysis | Paired tests, per-model effects, effect sizes with CIs. |

## 5. Data (public only)
- GitHub Advisory Database (npm ecosystem), OSV.dev, package tarballs from the npm registry.
- CodeQL CLI (free for open-source research).

## 6. Evaluation
- Correct-verdict rate with vs without scanner output, split by scanner hit/miss
- Effect of each mitigation (share of the loss recovered)
- False 'safe' proofs (must be zero)

Conventions shared across all my projects:
- Repeat each run (≥3 seeds or resamples) and report 95% confidence intervals.
- Log tokens, dollars and latency for every LLM call.
- Any LLM judge gets a human-labelled calibration sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 7. Milestones
1. **M1** – Advisory miner and case dataset (≥200 versions)
2. **M2** – CodeQL runs and case matrix
3. **M3** – LLM review harness + pre-registration doc
4. **M4** – Main experiment and mitigations
5. **M5** – Optional formal-proof arm
6. **M6** – Report site with interactive case browser

## 8. Tech stack
Python, CodeQL CLI, Node.js, Docker sandbox, multiple LLM APIs, statsmodels; optional Lean 4 / Z3

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Public data is easier than the real enterprise setting | Say so plainly; design the pipeline so data swaps in through one loader |
| LLM API cost grows with sweeps | Cache every call by hash; small pilot before full runs; local models where possible |
| Unfair baselines | Change one component at a time; give the baseline the same reranker/budget |

## 10. How this connects to my background
Extends my agent-scaffold prompt-injection benchmark (part of my Multimodal LLM Benchmark Suite) from attacks on agents to misleading evidence for agents.

## 11. Interview talking points
- What the bottleneck is and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability numbers alongside accuracy.

## 12. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1559 (partner: TrendAI). This is an independent re-implementation on public data; it is not affiliated with or endorsed by TrendAI.
