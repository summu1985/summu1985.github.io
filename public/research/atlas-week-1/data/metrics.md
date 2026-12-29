# Reproducibility and metric definitions

Version 0.2 — exploratory, not preregistered. See `config.json` for exact parameters. Fictional transactions, integer INR, virtual minutes.

## Design
- Seeds 0–29, five scenarios (normal, incident, missed signal, risk service outage and review surge), four policies (static, reactive adaptive, blanket hold, scoped hold).
- For each scenario/seed the same generated transaction records, alerts, labels and independently generated review evidence are reused across all policies. Labels are retained by the evaluator, not the decision engine.
- 600 core runs. An additional 360 scoped dwell/capacity runs (four dwell values × three capacities × 30 seeds) and 240 lag runs (four lags × two policies × 30 seeds).
- Three dynamic policies use the same review evidence model; reactive has no precautionary dwell, blanket and scoped do. Blanket vs scoped isolates scope at the same dwell and review rules.
- Results are arithmetic means across per-run metrics, not pooled transaction rates. Paired effects use scoped minus named comparator within each seed/scenario. The 2,000-draw seeded percentile bootstrap resamples the 30 pair differences; intervals describe simulated variation only. Zero denominator is missing, never zero risk.
- All eight invariant tests check state safety or paired design. The implementation and test suite are intended for a subsequent technical publication.

## Measures

| Measure | Definition |
|---|---|
| Unauthorized attempt value | Sum of fictional amount for transactions labelled unauthorized, regardless of outcome |
| Unauthorized executed value | Sum of fictional unauthorized amounts that reach EXECUTED |
| Unauthorized execution rate | Unauthorized executed count / unauthorized attempts |
| Legitimate completion | Legitimate EXECUTED count / all legitimate requests |
| Legitimate hold rate | Legitimate requests ever held / legitimate requests |
| Legitimate delay | Final execution minute minus arrival minute, for completed legitimate requests; p95 uses nearest rank |
| Legitimate expired count | Legitimate requests at EXPIRED; not completion |
| Review count | Number of durable records whose review finished |
| Peak pending | Maximum concurrent pending population per engine |
| Active alert exposure | Executed unauthorized value in affected scope A during the primary active alert; undefined when absent |

Absolute effect = mean paired difference. Relative change = (comparator mean − scoped mean)/comparator mean, where comparator is nonzero. Rate differences expressed as percentage points. Per-run p95 values averaged across runs; they are not global p95. Only completed legitimate transactions enter delay statistics, so completion and expiry must also be reported.

## Default incident conclusion

Scoped vs reactive: average unauthorized value 119,500 vs 142,833.33 fictional INR (16.3% reduction); legitimate completion 97.44% vs 97.70%; holds 39.17% vs 8.58%; mean per-run p95 delay 6.17 vs 2.37 virtual minutes. Six lower-value runs, 24 ties, zero worse. Blanket gives 90,000 INR but completion 76.56%. Normal scoped hold rate 35.49% signals poor eligibility. Do not select a winner solely by unauthorized value.

## Next steps

Use correlated reviewer errors, repeated alerts, calibrated synthetic populations, queue failures and transaction interference; test alternative eligibility under fixed availability/latency budgets. Extend state machine to atomic persistence and concurrency with a mock rail; independent test of external policy and failure behavior. Time to containment and total economic impact were not measured in this prototype. Financial controls and acceptable delay limits are a domain/legal decision; no production recommendation follows from these metrics alone.

## Executive scorecard addition
Transaction Review Workload (TRW) is reported on the article as 100 × review_count / requests for each incident run, averaged across 30 seeds per policy. Only completed reviews are counted; pending or expired cases are not included. Results: static 0.00%, reactive 9.03%, blanket 22.12%, scoped 9.57%. Track backlog and queue age separately in actual systems.
