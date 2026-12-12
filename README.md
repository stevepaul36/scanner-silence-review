# Silence Is Not Proof: AI Reviewers and Static-Analysis Misses

> When a security scanner says "nothing found", do AI reviewers stop looking — and can we give them better evidence?

**Live page:** https://scanner-silence-review.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## Problem
AI models are increasingly asked to triage security bug reports with a static analyser's output as context. A scanner's silence isn't proof of safety, but a model may treat it that way and wave through real vulnerabilities.

## Goal
Build a controlled experiment: vulnerable and fixed versions of open-source JavaScript packages, sorted by whether CodeQL caught the bug, reviewed by several LLMs with and without the scanner's verdict. Then test cheap mitigations (state the scanner's miss rate, ask for the model's verdict first) and stronger evidence (machine-checked proofs for a narrow bug class).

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
Independent re-implementation by Allwin Steve Paul J, using public data only. Inspired by the public abstract of University of Toronto MScAC project 1559 (partner: TrendAI). Not affiliated with or endorsed by TrendAI or the original project team.
