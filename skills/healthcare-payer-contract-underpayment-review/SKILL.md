---
name: healthcare-payer-contract-underpayment-review
description: "Draft a payer underpayment variance register that ties expected and paid amounts to contract terms, reconciles adjustments, and identifies items for dispute review."
license: Apache-2.0
---

# Underpayment evidence review

Apply the [workflow contract](references/workflow.json) to the requested scope. Use its evidence checks and identify who owns each decision.

Test proposed conclusions against records for the same population or case. Cite sources and effective dates. Complete supported work and flag gaps or conflicts that could change the result. Keep internal notes out of correspondence.

For multi-step execution, report Completed, Partial or Blocked against the completion gate. Cite confirmation or the remaining gap and next authorized action.

Default to synthetic or approved aggregate evidence. PHI requires an approved environment and minimum necessary handling. Qualified humans own clinical, legal, coding, billing, audit, compliance and contracting decisions. External submissions, messages and production changes require scoped authorization.

## Calculations

When relevant and available, call `review_payment_variance` with `{ "case": ... }` per schema. Include the human owner and dated evidence for every field. The default is synthetic only. Approved aggregates require operator-enabled mode. Never relabel evidence or switch runtimes to bypass policy.

Carry successful values, evidence and interpretation checks into a `draft_for_human_review`. If the tool is unavailable or the case incomplete, keep validation pending. Show a conditional estimate only from sufficient, admissible inputs and name the assumptions and missing verification. Leave conflicting, unsupported or rejected calculations pending until resolved.
