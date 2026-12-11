# Perturbation Log

Three controlled experiments were conducted to evaluate validation,
error handling, and multi-source synthesis.

---

### System 1 — validated, routed pipeline

- **Change I made (file + what I changed):**

Created two versions of policy POL-2025-009.

The baseline included Schedule A with a Roadside Assistance endorsement
and a $100 limit.

The perturbed version omitted Schedule A, leaving endorsement
information unavailable.

Files:
01-policy-pipeline/perturbation/baseline-policy.txt
01-policy-pipeline/perturbation/missing-endorsements.txt

- **Command I ran:**

Executed extract_with_retry() using RecordedClient with controlled
tool-use responses corresponding to the two document scenarios.

- **What I predicted:**

The baseline would extract successfully.

The missing-source scenario would escalate immediately after one
client call instead of exhausting the retry allowance.

- **What actually happened (paste the key output line):**

Baseline:

RESULT TYPE: PolicyExtraction
CLIENT CALLS: 1

Perturbed:

RESULT TYPE: RetryFutileEscalation
CLIENT CALLS: 1
CATEGORY: missing_source
FIELD: endorsements
PATTERN: endorsements_absent

- **How this differs from the unperturbed run:**

The baseline produced a valid extraction.

The perturbed scenario escalated for human review rather than
fabricating missing endorsement information.

This was a controlled offline test using recorded responses,
not a fresh Claude extraction.

Evidence:
01-policy-pipeline/perturbation/retry-comparison.txt

---

### System 2 — schema-enforced two-pass extraction

- **Change I made (file + what I changed):**

Created a corrected baseline income document with stated monthly
earnings of $9,642.17.

Changed the stated monthly earnings to $11,000.00 in a separate
document while preserving the five income components.

Files:
02-mortgage-extraction/perturbation/baseline-income.txt
02-mortgage-extraction/perturbation/perturbed-income.txt

- **Command I ran:**

Executed mortgage_extractor.validator.validate() against
MortgageExtraction objects constructed from the documented
income components and stated totals.

- **What I predicted:**

The baseline would pass validation.

The perturbed document would produce a discrepancy of -$1,357.83.

- **What actually happened (paste the key output line):**

Baseline:

STATED TOTAL: 9642.17
"consistent": true
"discrepancies": []

Perturbed:

STATED TOTAL: 11000.00
"consistent": false
"field": "total_monthly_income"
"calculated": 9642.17
"stated": 11000.0
"delta": -1357.83

- **How this differs from the unperturbed run:**

The baseline had matching calculated and stated totals.

The modified document introduced an arithmetic inconsistency
detected by deterministic validation.

This experiment tested the validator directly. A fresh LLM
extraction of the modified document was not performed.

Evidence:
02-mortgage-extraction/perturbation/validation-comparison.txt

---

### System 3 — multi-source synthesis

- **Change I made (file + what I changed):**

Copied the Meridian dataset and changed nine late shipments
to on-time deliveries in the copied logistics.csv.

The logistics on-time delivery rate increased from 78% to 96%.

The supplier audit remained unchanged at 95%.

File:
03-supply-chain/perturbation/custom-data/meridian/logistics.csv

- **Command I ran:**

.venv/bin/supply-chain-investigate meridian --offline

Then:

.venv/bin/supply-chain-investigate meridian \
  --data-root "03-supply-chain/perturbation/custom-data" \
  --offline

The second command was executed from the supply-chain solution
directory using the absolute path to the custom data root.

- **What I predicted:**

The original 95% versus 78% conflict would remain Contested.

After modifying logistics to 96%, the metric would move
to Well-Established because the two values were sufficiently close.

- **What actually happened (paste the key output line):**

Original:

on_time_delivery_rate [2 sources, conflicting]
95.0 percent — supplier_audit
78.0 percent — logistics

Section: Contested

Modified:

on_time_delivery_rate [corroborated across 2 sources]
95.0 percent — supplier_audit
96.0 percent — logistics

Section: Well-Established

Late shipments decreased from 11 to 2.

- **How this differs from the unperturbed run:**

The original briefing preserved the significant disagreement.

The modified briefing recognized near-agreement and reclassified
the metric as corroborated.

The modified shipment records were experimental inputs,
not corrections to the original historical dataset.

Evidence:
03-supply-chain/perturbation/baseline-briefing.txt
03-supply-chain/perturbation/modified-briefing.txt
03-supply-chain/perturbation/briefing-diff.txt
