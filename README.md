# Silence Is Not Proof: AI Reviewers and Static-Analysis Misses

> When a security scanner says "nothing found", do AI reviewers stop looking — and can we give them better evidence?

**Live page:** https://scanner-silence-review.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## What this project is
Security teams increasingly ask an LLM to judge whether code is vulnerable, often pasting in the output of an automatic scanner. When the scanner says 'nothing found', a model may treat that as proof of safety, even though scanners miss real bugs. This project measures that effect: it shows LLM reviewers real vulnerable and fixed code with and without the scanner's verdict, especially in cases where the scanner was wrong, and tests cheap prompt changes that reduce the damage.

## How my version differs from the original
The original studied JavaScript packages with CodeQL. Mine studies Python packages with two open-source scanners (Bandit and Semgrep), so I can also ask whether two silent scanners mislead more than one.

## Plan
Aim for ~150 cases × 4 conditions × 3 models. The headline chart is correct-verdict rate by scanner outcome × condition.

**First deliverable (MVP):** Case dataset, pre-registered plan, main experiment with 2 models, and a results page with an interactive case browser.

## Repository layout
```
docs/GUIDEBOOK.md   architecture, data, evaluation plan, milestones
site/index.html     project page served on Render (static)
src/                implementation (added milestone by milestone)
experiments/        configs and run scripts
results/            outputs, tables and figures
render.yaml         Render static-site blueprint
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

## Attribution
Independent project by Allwin Steve Paul J on different open data. Inspired by the public abstract of University of Toronto MScAC project 1559 (partner: TrendAI). Not affiliated with or endorsed by TrendAI or the original project team.
