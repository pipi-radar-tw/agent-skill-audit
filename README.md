# AI Agent Skill Audit & Provider Research

Evidence-backed reports for people shipping AI agents — not listicles, not scanner output pasted into a PDF.

## 1. AI Agent Skill Security Audit

- **Input:** your skill directory or a public repo link. No credentials needed.
- **Method:** NVIDIA SkillSpector static scan (audited code is never executed; nothing is sent to external models), then manual review of every high-scoring item, separating real risk / known risk surface / false positives.
- **Output:** score table, per-item verdicts, prioritized fix list, baseline recommendations.
- **Pricing:** Starter **US$49** (≤5 skills, 1 business day) · Standard **US$99** (≤15 skills, 1–2 business days)
- Samples: [English](sample-1-skill-audit.md) · [中文](sample-1-skill-audit-zh.md)

## 2. Free AI API / Tool Provider Research

- **Input:** a category plus your constraints (no card / no phone / commercial-use terms).
- **Method:** aggregator lists audited first, free-tier terms verified on official sites, accounts actually registered and APIs tested — 200 / 429 / 403 recorded, failure modes classified.
- **Output:** vetted shortlist, tested comparison table, failure-mode analysis, quantified usable capacity.
- **Pricing:** **US$79** (single category, ≤6 providers, 1 business day)
- Samples: [English](sample-2-provider-research.md) · [中文](sample-2-provider-research-zh.md)

## How to order

1. Send the repo link (audit) or the category + constraints (research).
2. You get a fixed quote and delivery date before any payment.
3. Payment in USDT (TRC20) or BTC; the receiving address is provided on the invoice for your order.
4. Report delivered as Markdown; one round of clarifying questions included.

## Boundaries, stated plainly

Static audit is not penetration testing; a low score does not guarantee absence of malice. Free-tier terms change — every report states its verification date. No verification bypassing, and no registering accounts against provider terms.

## Contact

Email: [pipi.radar.tw@proton.me](mailto:pipi.radar.tw@proton.me) — or open a GitHub Issue in this repo.
