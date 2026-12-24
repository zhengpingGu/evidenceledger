# EvidenceLedger | Trustworthy Decision Lab

An independent, English interactive prototype built from a synthetic 24-record benchmark. Open index.html directly in a modern browser; no installation, credentials, network access, or server required. The data and output are fictional; this is not production performance or a model evaluation.

## Reproduce
As-of date December 20, 2026. Cross product of promised dates Dec 1/8/15, reported delivery on or next day, quantity 0 or 1, and report visibility on actual date or Dec 22. Baseline uses timing evidence by the cutoff; evidence-aware rule additionally requires positive quantity. Results: baseline 12 direct decisions (6 unsupported), 12 review; evidence-aware 6 direct (0 unsupported), 18 review. Among on-time decisions, baseline 6 (3 unsupported), evidence-aware 3. This measures rule support, not real accuracy. Edit values, compare outputs, apply filter and export CSV.

## Future Grok evaluation (not yet implemented)
Export CSV and paste selected fictional rows into Grok Chat using the following instructions. Keep personal/company data out; verify the model's response against the deterministic labels. No results have been obtained. A future API integration should retain the rule engine as source of truth.

Prompt: "Treat the as-of date as 2026-12-20. Given each supplied synthetic row, explain the deterministic evidence-aware label using only the recorded fields. If the actual or visibility date is missing or later than the cutoff, or delivered quantity is not a positive integer, output Review. Otherwise compare the actual date with promised date and output On-time or Late. Return JSON for each order with order, evidence_aware, cited_fields, rationale; do not invent evidence. Do not change the original rows." Evaluate exact label match, whether cited fields exist, whether rationales are faithful, and whether changing only quantity or visibility leads to the correct counterfactual response.

## Sharing
The HTML contains synthetic data only and makes no external calls. No API integration exists. Review your copy before sharing or publishing; never upload real employer data or credentials. The provided source bundle excludes hosting configuration and repository credentials.
