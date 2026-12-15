# Sample Report 2 | Free AI API Provider Research

> Based on providers actually registered and tested on 2026-12-13. Client reports use the same format for your category. Full Chinese version: [sample-2-provider-research-zh.md](sample-2-provider-research-zh.md)

## Bottom line

Of 6 candidates, 4 were opened and verified working (OpenRouter, Cloudflare Workers AI, Z.AI, Cohere), forming a free pool of **15 model endpoints + 2 failover routes**. Two were dropped at the registration gate (Groq rejected the signup; Kilo was blocked by a verification wall). **The value of a free tier is not the advertised number — it is the tested models, limits, and failure modes. An aggregator claiming "458 free routes" shrinks fast under audit.**

## Method (reproducible by the client)

| Item | Practice |
|---|---|
| Source screening | Aggregator audited first (89 providers / 458 claimed routes → 25 permanent-free, no-card, no-phone → 6-provider shortlist) |
| Official verification | Free-tier terms checked on each provider's official site; aggregator "verified" labels not trusted (all 89 carried the same verification date) |
| Live testing | Accounts actually registered, keys issued, models called; 200 / 429 / 403 and real limits recorded |
| Judgment | Advertised quota vs tested capacity vs failure mode kept separate; marketing sums never reported as one account's quota |

## Provider comparison (tested 2026-12-13)

| Provider | Result | Tested usable | Limits | Verdict |
|---|---|---|---|---|
| OpenRouter | ✅ Open | 10 free chat models pooled, 9/10 tested OK (one upstream 429) | Free models rate-limited; only 14 of 431 catalog models are zero-price | Primary: widest choice, but "free" is 3% of the catalog |
| Cloudflare Workers AI | ✅ Open | llama-3.3-70b, qwen2.5-coder-32b, mistral-small-3.1-24b all 200 | 10,000 neurons/day (official); one model 403, one deprecated | Stable backup; quota counted in neurons, not tokens |
| Z.AI | ✅ Open | glm-4.5-flash free, 200 | Two other "flash" models 429 (insufficient balance = paid; overload) | Use glm-4.5-flash only; other free claims do not hold |
| Cohere | ✅ Open | command-a-03-2025 chat 200 | Trial: 1,000 calls/month, 20 RPM, non-production terms | Validation-grade, not for production |
| Groq | ❌ Dropped | — | Signup rejected | Failure mode recorded, not retried |
| Kilo AI Gateway | ❌ Dropped | — | Verification wall | No bypassing; dropped |

## Three verdicts a listicle cannot give you

1. **Advertised sums ≠ usable quota.** "458 free routes" and "1.3B+ free tokens/month" are cross-provider marketing sums no single account receives. Tested reality: 15 endpoints + 2 failover routes.
2. **Failure modes are the real limits.** A 429 can mean upstream overload (wait), insufficient balance (that model is actually paid), or rate limiting (slow down). Confusing them puts paid models in a "free" pool and creates cost risk. This pool enforces unknown-model rejection with no paid fallback.
3. **The registration gate decides usability.** Two of six died before any model quality mattered. Research that compares models but not openability does not survive contact with reality.

## What you receive

Vetted shortlist, per-provider official-terms verification, live-test table, failure-mode analysis, and quantified usable capacity — in this format, with the verification date stated. Free-tier terms change; untested items are labeled untested, never claimed usable. Turnaround: 1 business day for a single category at this scale.
