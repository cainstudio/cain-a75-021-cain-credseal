# CAIN-A75-021 — CAIN CredSeal

Task-scoped, short-lived agent credentials

**What this repository is:** a real sample delivery produced by the deterministic
engine for this Agentic 75 SKU, plus the evidence transcript and the integrity
manifest. **Engine source is withheld** (IP rule); the sample is the evidence.

- Deliverable: `A bounded engine run on the buyer's sample: findings, a written report, and a SHA-256 artifact manifest. The manifest is unsigned: it is not a signature and not an attestation.`
- Price (proposal, not a validated rate): $2500–$7500
- Exclusion stated by the product: ['No vendor integration or partnership is included or implied.', 'No legal, tax, clinical, insurance or safety certification advice.', 'No third-party audit, SOC 2 report, ISO certification or patent filing.', 'No production write access; work runs on samples the buyer supplies.', 'No 24/7 response unless a separate retainer is signed.']

## Reproduce

```bash
python3 -m cain_agentic_products.cli deliver CAIN-A75-021
```

`sample/manifest.json` is an **unsigned** SHA-256 integrity record: it detects a
changed file, it does not prove who produced it. A clean sample run is **not** a
production assessment and is **not** a security audit.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** Team: Vincent Noriega (founder) and his two co-founders.
