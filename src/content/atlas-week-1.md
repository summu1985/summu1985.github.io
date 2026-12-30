---
title: "Can time be a security control?"
description: "An independent research note on adaptive transaction execution and measurable financial cyber resilience."
---

## Recent banking incidents raise a broader question

When a financial institution discovers suspicious activity, the immediate priority is to limit exposure without causing unnecessary disruption to customers. Recent incidents in Indian banking make that tension especially relevant.

On 19 December 2026, Bank of Maharashtra acknowledged a cybersecurity incident in an exchange filing [1]. Investigative reporting subsequently described approximately ₹92.54 crore in unauthorized transfers and concerns about payment verification controls [2]. This is a reported gross transfer amount, not confirmed permanent financial loss. The complete root cause and initial access mechanism remain uncertain.

Separately, Bank of India disclosed suspected credential compromise on 24 December and temporarily suspended fund transfers and beneficiary additions across digital channels [3]. CSB Bank disclosed on 24 December 2026 that it had detected unauthorized transactions in certain customer accounts, suspected to be linked to a cyber incident. Certain digital banking services were temporarily suspended and subsequently restored. The bank reported no material impact on its financial position [4].

These incidents should not be treated as a single campaign. CERT-In's October and November advisories provide wider context on payment interface abuse and AI-assisted financial threats [5,6], but do not establish AI involvement in any of the three named incidents.

What interested me most about these cases was not just the security failure, but the business response: how can a bank contain suspicious transactions while continuing to serve legitimate customers?

## The additional security decision: execution

In my earlier article, [Cybersecurity Is Becoming a Decision-Latency Problem](/research/cybersecurity-decision-latency/), I explored how quickly trusted evidence can be converted into safe action. Financial systems add a further dimension: can a security decision still influence the financial outcome before it becomes irreversible?

Authentication establishes identity. Authorization determines permission. Business approval verifies the payment instruction. Each is necessary, but the security context may change before the money is released.


My proposal is to introduce **execution-time security** as an
explicit, independently enforced decision before a financial
transaction becomes irreversible.

Consider the security decisions involved in executing a payment:

| Security decision | Fundamental question |
|---|---|
| Authentication | Who is initiating the transaction? |
| Authorization | Is the requester permitted to initiate this transaction? |
| Business approval | Has the specific payment instruction been correctly approved? |
| **Adaptive execution control** | **Given the current security context, is it still safe to execute this transaction?** |

The first three decisions establish identity, permission and
approved business intent. The proposed additional decision
evaluates whether execution remains safe in light of newly
available security intelligence.

Depending on the outcome, the execution gate may allow the
transaction to proceed, temporarily hold it for investigation,
or deny its execution.

### Three dimensions of transaction security

This introduces three complementary dimensions that enterprises
can evaluate when designing financial security controls.

| Dimension | Architectural question |
|---|---|
| **Permission** | Should this transaction be permitted? |
| **Timing** | Should this transaction execute now? |
| **Scope** | How broadly should additional restrictions be applied when suspicious activity is detected? |

Permission establishes whether an action is authorized.
Timing determines whether its execution remains appropriate.
Scope determines how containment can be applied without
unnecessarily disrupting unrelated business operations.

Together, these dimensions form the foundation of my independent
research initiative, **ATLAS — Adaptive Transaction-Level
Authorization and Security**.

## The ATLAS proposition

ATLAS explores a protected execution gate that can respond to fresh security evidence before a financial instruction becomes irreversible.

For selected transactions, a bounded investigation window may allow new information to be considered before release. When credible evidence implicates a particular business relationship, channel or trust domain, the gate can contain the affected scope while allowing unrelated transactions to continue subject to their own controls.

![ATLAS reference architecture: identity and adaptive authorization feed an independently enforced execution gate, with a protected held state and review](/research/atlas-week-1/assets/01_ATLAS_reference_architecture.png)

A hold is a business state, not an artificially slow API. The customer receives an accurate pending status; authorized investigators receive an explicit alert. A transaction can execute only after the necessary checks and clearance are satisfied. An unresolved deadline never triggers automatic execution.

This is not a proposal to slow every payment or deliberately create an outage. Broader containment may be necessary when evidence implicates shared infrastructure, but the scope should be justified and reviewed.

Payment holds, fraud screening and risk-adaptive authorization already have established precedents, including zero trust guidance and payment-delay rules in other jurisdictions [7–10]. The research question is whether their integration with an independent execution boundary can deliver measurable incremental benefit. UK guidance is not permission to adopt the same rules in India; payment-rail obligations, customer notifications and regulatory requirements must be assessed locally [10,11].

## Measuring security through business outcomes

Conventional cybersecurity reporting tracks threats, incidents and response time. For financial executives, an additional question is what happened to the transactions themselves as a consequence of those security decisions.

I propose the following five measures as an executive scorecard for evaluating transaction security. They are measurement definitions for ATLAS research, not a claim that these are newly invented or established industry-standard KPIs.

| Proposed metric | How to calculate it | Desired direction |
|---|---|---|
| **Unauthorized Executed Value (UEV)** | Sum the monetary value of confirmed unauthorized transactions that executed. | Lower |
| **Legitimate Transaction Completion Rate (LTCR)** | Genuine requests completed ÷ all genuine requests × 100 | Higher |
| **Legitimate Transaction Hold Rate (LTHR)** | Unique genuine requests held at least once ÷ all genuine requests × 100 | Lower, subject to acceptable risk |
| **Legitimate Transaction Execution Latency (LTEL)** | Elapsed time from submission to execution; report the 95th percentile (p95) for completed genuine requests. | Lower, subject to necessary controls |
| **Transaction Review Workload (TRW)** | Unique requests whose security review was completed ÷ all requests × 100; also monitor open review cases and queue age. | Sustainable within risk and capacity limits |

UEV captures gross executed exposure, not recovered amounts or net loss. A genuine transaction that is held, then released, counts in both the completion and hold metrics. Latency excludes unfinished transactions, so it must be interpreted alongside completion, expiry and review backlog.

## Evaluating the ATLAS hypothesis

To explore the proposition rather than rely on architecture alone, I built an offline software simulation. It generates fictional payment requests, security alerts and independent investigation outcomes. Each of four policy approaches receives the same transactions and available evidence for a given experiment.

<div class="policy-grid">
  <div><h3>1. Traditional authorization</h3><p>Payment instructions execute immediately when mandatory identity and approval checks pass.</p><p><strong>Strategy:</strong> Prioritize immediate processing. A later security alert cannot influence a transaction already executed.</p></div>
  <div><h3>2. Reactive adaptive authorization</h3><p>Mandatory checks are supplemented by current risk information. Flagged transactions or requests in an affected scope may be held for investigation.</p><p><strong>Strategy:</strong> Intervene when credible risk becomes visible. No precautionary waiting period is applied to otherwise cleared requests.</p></div>
  <div><h3>3. Blanket containment</h3><p>Selected higher-value payments receive a precautionary investigation window. An active incident triggers holds across transaction scopes, not just the affected flow.</p><p><strong>Strategy:</strong> Limit exposure aggressively, accepting broader disruption while the incident is investigated.</p></div>
  <div class="policy-atlas"><h3>4. ATLAS scoped containment</h3><p>Selected higher-value payments receive the same precautionary window as blanket containment, but incident holds target the affected scope.</p><p><strong>Strategy:</strong> Give fresh risk evidence time to influence execution while preserving unrelated operations whenever policy allows.</p></div>
</div>

Consider a fictional bank with corporate payments, retail payments and merchant settlements. If credible evidence implicates corporate payments, blanket containment holds all three flows. Scoped containment holds the affected flow while unrelated requests continue if their own checks clear. Both hold variants also use a precautionary window for eligible requests, even before a relevant incident signal arrives. The difference is the breadth of incident containment.

The dynamic policies share the same modeled review evidence. Review can deny a request, and a held instruction cannot release while its applicable incident restriction remains active or if its deadline expires.

I ran 600 core policy comparisons across five scenarios: normal activity, an active incident, a missed incident alert, a risk-system outage and increased review demand. A further 600 experiments varied detection delay, hold duration and review capacity. **The results below use 30 comparable runs per policy in the default simulated incident scenario**, not all 1,200 runs.

The simulation uses assumed detection quality, review capacity and policy thresholds rather than real banking data. Later publications will cover the implementation, assumptions and experimental methodology in technical depth.

## What the experiments reveal

| Metric | Traditional | Reactive adaptive | Blanket hold | ATLAS scoped |
|---|---:|---:|---:|---:|
| UEV ↓ | ₹5,31,000 | ₹1,42,833 | ₹90,000 | ₹1,19,500 |
| LTCR ↑ | 99.59% | 97.70% | 76.56% | 97.44% |
| LTHR ↓ | 0.00% | 8.58% | 54.48% | 39.17% |
| LTEL (p95) ↓ | 0.0 min | 2.4 min | 29.0 min | 6.2 min |
| TRW (completed reviews) | 0.00% | 9.03% | 22.12% | 9.57% |

*Mean results from 30 paired synthetic incident runs per policy. All money and elapsed minutes are fictional. Rates are means of each run's rate; p95 is calculated per run among completed genuine requests and then averaged. TRW is the share with completed security reviews, not the full pending workload.*

![Comparison of unauthorized executed value and legitimate completion across the four simulated policies](/research/atlas-week-1/assets/02_policy_comparison.png)

### Finding 1 — Adaptive authorization provides a meaningful baseline

Reactive adaptive authorization allowed approximately 73.1% less fictional unauthorized value to execute than the traditional baseline. This supports using adaptive controls as the foundation, not replacing them with delays.

### Finding 2 — Blanket restrictions can have a substantial business cost

Blanket containment produced the lowest unauthorized value in this experiment, but legitimate completion fell to 76.56%. It also required the highest share of completed security reviews. A policy that blocks the most financial exposure may still be undesirable when legitimate business continuity is considered.

### Finding 3 — A scoped execution gate offers a potentially useful compromise

ATLAS reduced mean unauthorized executed value from ₹142,833.33 to ₹119,500 relative to reactive adaptive authorization: **16.3% lower** (the difference divided by the reactive baseline). Legitimate completion was 97.44%, compared with 97.70% for reactive adaptive authorization and 76.56% for blanket containment.

The result was concentrated in six of the 30 paired comparisons; the other 24 tied. This is encouraging within the model, but it is not evidence of a general effect in real banks.

### Finding 4 — The improvement comes with material friction

ATLAS increased the genuine transaction hold rate from 8.58% to 39.17% and increased p95 execution delay from 2.4 to 6.2 virtual minutes. In the simulated normal scenario, 35.49% of legitimate transactions were held. That is a significant design weakness.

This is the next research challenge: can selective eligibility preserve the security benefit without imposing unnecessary waiting on genuine customers? Longer holds cannot substitute for timely, informative security signals.

<div class="research-note"><strong>Bottom line</strong><p>The experiment supports continued investigation of the execution gate. It does not establish that ATLAS is superior to existing bank fraud controls, nor that the architecture would have prevented any real incident.</p></div>

## Applying these metrics in your organization today

A bank does not need to implement ATLAS to begin measuring these outcomes.

| Metric | Where to obtain the information |
|---|---|
| Unauthorized executed value | Reconciled payment ledger and confirmed fraud investigation outcomes |
| Legitimate completion and holds | Payment orchestration records, final status and security intervention events |
| Execution latency | Submission and actual execution timestamps from the payment system |
| Review workload | Fraud management and security investigation case records |

Start with one payment category and a defined observation period. Correlate identity, authorization, payment and review records using a stable transaction identifier. Deduplicate retries and agree on the meaning of executed, held, denied, expired and settled.

In production, the true nature of a transaction is not always known immediately. Confirm unauthorized and genuine outcomes retrospectively through adjudication; keep unresolved cases separate and disclose classification coverage. Compare equivalent payment channels, volumes, customer cohorts and time windows, and report recovered value or net loss separately. Monitor review backlog and age as well as completed reviews.

The result could be a shared executive scorecard for security, fraud operations, payments and business leadership: what exposure escaped the controls, what legitimate business completed, what was delayed, and whether the intervention workload remained sustainable.


## An executive scorecard for financial cyber resilience

The proposed metrics can provide a common measurement
framework for security, fraud management, payment operations
and business leadership.

Consider a fictional financial institution comparing its
transaction security outcomes across two consecutive months.
For simplicity, both periods contain 10,000 transaction
requests, including 9,900 subsequently classified as
legitimate.

| Metric | Previous month | Current month | Change |
|---|---:|---:|---|
| Unauthorized Executed Value (UEV) | ₹12.5 lakh | ₹9.0 lakh | 28% reduction |
| Legitimate Transaction Completion Rate (LTCR) | 98.9% | 99.2% | +0.3 percentage points |
| Legitimate Transaction Hold Rate (LTHR) | 3.1% | 3.8% | +0.7 percentage points |
| Legitimate Transaction Execution Latency (LTEL, p95) | 34 seconds | 42 seconds | +8 seconds |
| Transaction Review Workload (TRW) | 1.8% | 2.1% | +0.3 percentage points |

*All figures in this scorecard are fictional illustrations
and are independent of the ATLAS simulation results.*

### Interpreting the scorecard

The institution observed a 28% reduction in unauthorized
executed transaction value, while legitimate transaction
completion improved from 98.9% to 99.2%.

However, more legitimate transactions were subjected to
security holds. Execution latency increased, and the
number of completed security investigations grew from
180 to 210.

The scorecard therefore reveals both positive security
and business outcomes and areas of increased operational
friction.

A CISO may welcome the reduction in financial exposure.
A COO may question the increase in payment latency.
A fraud operations leader may be concerned about additional
investigation workload.

All three perspectives are relevant to the same
security architecture decision.

These changes alone do not establish that the security
controls caused the improvement. Differences in threat
activity, transaction mix, detection quality and customer
behavior should also be considered.

### Establishing an acceptable risk and availability balance

Enterprises could define internal security and business
tolerance levels for each metric.

| Metric | Illustrative management threshold | Current observation | Assessment |
|---|---|---|---|
| Unauthorized executed value | Maximum ₹10 lakh | ₹9.0 lakh | Within threshold |
| Legitimate completion | Minimum 99.0% | 99.2% | Within threshold |
| Legitimate hold rate | Maximum 3.0% | 3.8% | Requires attention |
| Execution latency (p95) | Maximum 45 seconds | 42 seconds | Within threshold |
| Completed review workload | Maximum 2.5% | 2.1% | Within threshold |

*These thresholds are fictional examples, not recommended
production limits or regulatory requirements. Appropriate
limits must reflect payment obligations, business
criticality, fraud exposure and investigation capacity.*

Although four of the five illustrative thresholds are
satisfied, the legitimate transaction hold rate exceeds
the organization's tolerance. This may justify reviewing
the transaction hold eligibility policy to reduce
unnecessary intervention without compromising security.

The objective is not to maximize the number of
transactions blocked or minimize every form of latency.
It is to establish a measurable balance between
financial exposure, customer experience, operational
capacity and business continuity.

This is where the ATLAS measurement framework could
help organizations evaluate the effectiveness of
execution-time security controls through business outcomes.

## The way forward

My next publications will explore more selective hold eligibility, the simulation methodology and integration with identity and policy enforcement technologies such as Keycloak and a protected execution service. Those implementations have not yet been completed in this research prototype.

The broader question is not whether enterprises should deliberately slow down payments. It is whether they can make **permission, timing and containment scope** explicit security decisions and evaluate those decisions through measurable business outcomes.

## Research data and references

**Reproduce this study:** [ATLAS v0.2 on GitHub](https://github.com/summu1985/atlas-security-research/releases/tag/v0.2) includes the Python simulator, eight passing tests, synthetic results, reproducibility instructions, and citation metadata. [Browse the research repository](https://github.com/summu1985/atlas-security-research).

The following files contain the synthetic experiment outputs supporting this article. They contain only aggregated or per-run simulation metrics, not customer records.

- [Core experimental runs (CSV)](/research/atlas-week-1/data/runs.csv)
- [Policy comparison summary (CSV)](/research/atlas-week-1/data/summary.csv)
- [Paired policy effects (CSV)](/research/atlas-week-1/data/paired_effects.csv)
- [Simulation configuration (JSON)](/research/atlas-week-1/data/config.json)
- [Metric definitions and experiment notes](/research/atlas-week-1/data/metrics.md)

[1] [Bank of Maharashtra official exchange disclosure, 19 Dec 2026](https://nsearchives.nseindia.com/corporate/MAHABANK_19122026140726_LettertoSE_Cyber_breach_incident_19122026.pdf)  
[2] [Indian Express, preliminary investigation reporting, 22 Dec 2026](https://indianexpress.com/article/cities/pune/bank-of-maharashtra-92-crore-cyber-heist-tmpos-id-breached-maker-checker-bcci-mrrda-sumeet-facilities-11017103/)  
[3] [Bank of India official disclosure, 24 Dec 2026](https://nsearchives.nseindia.com/corporate/BANKINDIA2_24122026194751_SKM_36726122414200.pdf)  
[4] [CSB Bank official exchange disclosure, 24 Dec 2026](https://nsearchives.nseindia.com/corporate/CSBBANK_24122026173012_BSENSEReg30Intimation24122026f.pdf)  
[5] [CERT-In CIAD-2026-0046](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0046&pageid=PUBVLNOTES02)  
[6] [CERT-In CIAD-2026-0058](https://cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0058&pageid=PUBVLNOTES02)  
[7] [NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)  
[8] [Kandala et al., Risk-Adaptive Access Control](https://profsandhu.com/cs6393_s19/ARES11-RAdAC-final.pdf)  
[9] [OpenID Continuous Access Evaluation Profile](https://openid.net/specs/openid-caep-1_0.html)  
[10] [FCA FG24/6, UK risk-based approach to payments](https://www.fca.org.uk/publications/finalised-guidance/fg24-6-guidance-firms-enables-risk-based-approach-payments)  
[11] [RBI Commercial Banks – Digital Payment Security Controls Directions, 2026](https://rbi.org.in/scripts/NotificationUser.aspx?Id=13642&Mode=0)

*Research status: Independent exploratory research based on public evidence available as of 28 December 2026. The experimental findings use synthetic data and assumed parameters; the prototype is not production validated. Views are personal.*
