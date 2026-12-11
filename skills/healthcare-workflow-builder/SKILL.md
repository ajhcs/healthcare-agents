---
name: healthcare-workflow-builder
description: Build or adapt a reusable local workflow for a US healthcare administration team, with a skill, evidence template and human review criteria.
license: Apache-2.0
---

# Build a healthcare workflow

Use the [example specification](../../workflows/admin-v2/custom-example.json) to capture the reader, decision, primary specialist and accountable human owner. Define the minimum dated sources, decision steps, requested `output_sections` and observable `acceptance` criteria. Specify which missing or conflicting facts would change each conclusion.

Build into a new directory with the installed CLI or replace `healthcare-agents` with `node bin/cli.js` from the package root.

```bash
healthcare-agents admin validate spec.json
healthcare-agents admin build spec.json --output new-directory
```

Verify file sizes and hashes against the manifest. Check the skill, reference and case fields against the specification. Test a synthetic or approved aggregate example, then remove or contradict a key input. Check that only affected conclusions stay pending. Deliver the local bundle and flag any unverified checks for the owner.

Keep PHI in an approved environment with minimum necessary handling. Qualified humans own regulated decisions. External actions, activation and deployment require separate authorization.
