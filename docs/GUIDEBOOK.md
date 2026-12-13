# Guidebook — Silence Is Not Proof: AI Reviewers and Static-Analysis Misses

_Living design doc. Update it as each milestone lands._

## 1. The project in plain words
Security teams increasingly ask an LLM to judge whether code is vulnerable, often pasting in the output of an automatic scanner. When the scanner says 'nothing found', a model may treat that as proof of safety, even though scanners miss real bugs. This project measures that effect: it shows LLM reviewers real vulnerable and fixed code with and without the scanner's verdict, especially in cases where the scanner was wrong, and tests cheap prompt changes that reduce the damage.

## 2. What I'm building
Build a controlled experiment: vulnerable and fixed versions of open-source Python packages, sorted by whether Bandit/Semgrep caught the bug, reviewed by several LLMs with and without the scanner's verdict. Then test cheap mitigations (state the scanner's miss rate, ask for the model's verdict first).

## 3. How my version differs from the original
The original studied JavaScript packages with CodeQL. Mine studies Python packages with two open-source scanners (Bandit and Semgrep), so I can also ask whether two silent scanners mislead more than one.

The original project (University of Toronto MScAC, partner TrendAI) is the inspiration only. **Datasets, domain and implementation here are my own choices**, and no results from the original are reused or claimed.

## 4. Approach options
| Option | What it is |
|---|---|
| **Case builder** | For each advisory, get the vulnerable and the fixed version of the changed function; run Bandit and Semgrep on both; label each case as scanner hit, miss, correct clear or false alarm. |
| **Review experiment (recommended core)** | 2-3 LLM reviewers (local Qwen3-4B / Gemini free tier / one OpenRouter free model). Conditions: no scanner output; scanner output; scanner output plus a stated miss rate; model gives its verdict first, then sees the scanner. |
| **Analysis** | Paired McNemar tests per model; effect = drop in correct verdicts when a silent scanner missed a real bug. |
| **Pre-registration** | Commit the hypotheses and analysis plan to the repo before running. This is cheap and makes a strong impression. |

**Recommended path:** Aim for ~150 cases × 4 conditions × 3 models. The headline chart is correct-verdict rate by scanner outcome × condition.

## 5. Architecture
```mermaid
flowchart LR
  A[(PyPA advisories / OSV<br/>vuln + fix commits)] --> B[Checkout vuln / fixed function]
  B --> C[Bandit + Semgrep scans]
  C --> D{Scanner correct?}
  D --> E[Case matrix<br/>hit · miss · correct clear · false alarm]
  E --> F[LLM reviewers<br/>4 prompt conditions]
  F --> G[Verdicts]
  G --> H[Stats: McNemar, effect sizes]
```

| Component | Responsibility |
|---|---|
| Case builder | Mine PyPA/OSV advisories with a fix commit; extract the vulnerable and fixed versions of the changed function. |
| Scanner runner | Bandit and Semgrep (open rulesets), with findings recorded per case. |
| Review harness | Same prompt across models, randomised order, pre-registered analysis plan. |
| Mitigations | Miss-rate disclosure; verdict-first; two-scanner agreement. |
| Analysis | Paired tests, per-model effects, effect sizes with CIs. |

## 6. Open data
- PyPA Advisory Database / OSV.dev: public Python vulnerability advisories that link to the fixing commit.
- Vulnerable and fixed versions of each affected file, checked out from the public repos (start with path traversal, command injection, unsafe deserialisation and SSRF).

Check each dataset's licence before redistributing anything. Keep raw data out of git (`data/raw/` is ignored) and commit only download scripts.

## 7. Zero-cost plan
Free: Bandit and Semgrep are open-source; advisories are public; reviewers run on local or free-tier models. Keep each prompt to the changed function plus context so it stays small.

Shared rules across my projects:
- **Local first.** Ollama with Qwen3-4B / Llama-3.2-3B (Q4) fits the 6 GB RTX 3060. Install the CUDA build of torch for GPU work.
- **Free tiers second.** Gemini API free tier or OpenRouter `:free` models, with a hard cap on calls in code. Check current free-tier limits before a run.
- **Cache every LLM call** (hash of model + prompt → response on disk), so reruns cost nothing.
- **Pilot first**: 20 questions end to end before any full run.

## 8. How it's measured
- Correct-verdict rate with vs without scanner output, split by scanner hit/miss
- Effect of each mitigation (share of the loss recovered)
- False 'safe' proofs (must be zero)

Conventions:
- Repeat runs (≥3 seeds or bootstrap resamples) and report 95% confidence intervals.
- Log tokens and latency for every model call.
- Any LLM judge gets a human-checked sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 9. Scope and timeline (about 6 working days)
**MVP, the version I show companies:** Case dataset, pre-registered plan, main experiment with 2 models, and a results page with an interactive case browser.

**Stretch, only if time remains:** A formal-proof arm for path-traversal fixes; a third model.

Full milestone list:
1. **M1** – Advisory miner and case dataset (~150 cases)
2. **M2** – Scanner runs and case matrix
3. **M3** – Review harness + pre-registration
4. **M4** – Main experiment
5. **M5** – Mitigations
6. **M6** – Results page with case browser

## 10. Tech stack
Python, Bandit, Semgrep, GitPython, Ollama / free-tier LLM APIs, statsmodels

## 11. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Open data is easier than a real enterprise setting | Say so plainly; one loader interface so other data swaps in |
| Free-tier limits or rate limits | Cache, pilot small, local model as fallback |
| Unfair baselines | Change one component at a time; give baselines the same reranker/budget |
| Running out of time | Ship the MVP first; stretch goals are optional |

## 12. How this connects to my background
Extends my agent-scaffold prompt-injection benchmark (part of my Multimodal LLM Benchmark Suite) from attacks on agents to misleading evidence for agents.

## 13. Interview talking points
- What the bottleneck was and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability alongside accuracy.
- What I'd do with the company's real data, and why my open-data result is still informative.

## 14. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1559 (partner: TrendAI). This is an independent implementation on different open data; it is not affiliated with or endorsed by TrendAI.
