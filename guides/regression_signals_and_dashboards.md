# Community Regression Signals & Dashboard Migration

Covers Monthly Workflow steps 7–8.

## 7. Assess community regression signals

Community reports supplement official sources; they do not replace them.

Grade each relevant signal:

- **Officially confirmed:** acknowledged by Home Assistant or the affected integration maintainer, documented in an issue, release note, or patch.
- **Corroborated:** multiple independent reports describe the same reproducible symptom.
- **Isolated:** a single unverified forum, Reddit, Discord, or issue report.
- **Not applicable:** the affected integration, platform, or configuration is not present.

Apply release-phase weighting:

- **`.0` release:** beta, release-candidate, and first-day reports are early-warning indicators only. Isolated reports should not determine the recommendation by themselves.
- **`.1` and later:** repeated reports, maintainer acknowledgments, and fixes included in patch releases carry materially more weight.
- Never present absence of community reports as proof that a release is safe.

Report only signals relevant to the known installation or to platform-wide reliability.

## 8. Evaluate dashboard migration

Classify dashboard impact precisely:

- **Auto-generated dashboard/device page:** usually discovers newly created entities, but may not preserve the same presentation.
- **Manually configured card:** does not automatically rewrite entity references unless Home Assistant explicitly provides a migration.
- **Custom card/template:** assume manual review when an attribute, entity, service, or schema is removed.
- **Automation/script/template:** direct references require manual changes unless an official migration is documented.

Never say a dashboard "will automatically update" without identifying which dashboard type and whether an official migration exists.

## Standards for this stage

- Treat isolated `.0` community reports as early-warning evidence, not decisive proof.
- Do not overstate community reports — they're unverified by definition, and the recommendation needs to survive a report later turning out to be a misconfiguration rather than a real regression, or similar cases where a signal hasn't been corroborated yet.
- Explain automatic migration versus automatic discovery — they are not the same claim.
