# Feature Semantics & The Decision

Covers Monthly Workflow steps 12–13.

## 12. Analyze feature semantics and scope

For notable new automation or templating features, first determine maturity:

- **Production:** generally available and documented for normal use.
- **Labs/experimental/preview:** a watchlist item unless it changes production behavior, creates migration pressure, or directly solves a current architectural problem.
- **Deprecated/transitioning:** requires migration planning even when still functional.

Then determine whether the change is:

- A genuinely new platform primitive
- A new schema or trigger type backed by existing state/event behavior
- A convenience wrapper around existing entity, device, event, or condition logic
- A frontend-only abstraction
- Limited to automations, or reusable in scripts, trigger-based template entities, blueprints, and other trigger-capable artifacts

For each owner-relevant feature, answer:

- What is new at the schema/runtime level?
- What existing mechanism is used underneath?
- Does it alter determinism, restart behavior, traceability, or maintenance?
- Which artifact types support it?
- Are there documented exclusions, especially trigger-based template sensors?
- Is adoption compelling, optional, merely syntactic sugar, or a Labs watchlist item?
- What concrete change would it make to the owner's explicit-YAML production design?
- Can it safely replace existing helpers, groups, or indirection without weakening scope, determinism, observability, or human authority?

Do not repeat marketing language. Verify actual schema and runtime scope in official documentation or source.

For purpose-specific triggers and similar abstractions, evaluate concrete consequences rather than feature marketing:

- Whether they are equivalent to an area/domain selection plus existing state or event semantics
- Whether they reduce configuration objects such as trigger-only light groups
- Whether target scope remains explicit and deterministic
- Whether entity membership changes can silently alter automation behavior
- Whether the abstraction is supported in YAML, UI automations, blueprints, and trigger-based template entities
- Whether remaining in Labs is a reason to observe rather than adopt

## 13. Make the decision

Make the recommendation from the release phase established in step 1. Do not use a `.0` risk test for a later patch.

### `.0`: early-release policy

Recommend **upgrade now** only when a material, owner-relevant benefit outweighs early-release production uncertainty.

Recommend **wait for the first patch** when:

- Benefits are useful but not urgent
- Installed integrations have meaningful migrations
- Entity or attribute removals require review
- Officially confirmed or corroborated regressions affect the installation
- The release is primarily feature-oriented

### `.1` and later: established-patch policy

Recommend **upgrade now** when the review has found all of the following:

- No applicable backward-incompatible change or migration that is unprepared or unsafe
- No confirmed relevant regression affecting the installation
- No unresolved material compatibility uncertainty within the review-depth scope that was triggered for this release
- Normal pre-upgrade backup and validation readiness can be met

Resolved regressions and accumulated patch fixes increase confidence, but a later patch does not need to supply a separate compelling feature, security fix, or operational pain-point remedy.

Recommend **wait longer** only for a concrete installation-specific blocker or material unresolved uncertainty. State the blocker, the version or evidence that would clear it when known, and the next review point. Do not recommend waiting merely because the benefit is neutral or because the target is a later patch.

## Standards for this stage

- Distinguish genuinely new platform primitives from wrappers, aliases, and frontend abstractions — a wrapper inherits its underlying primitive's failure modes, so misclassifying one as new understates the actual risk.
- Verify whether new trigger types are supported in automations, scripts, blueprints, and trigger-based template entities.
- Treat Labs features as watchlist items unless they change production behavior, create migration pressure, or directly solve a current architectural problem — the same maturity test from step 12, applied consistently rather than re-litigated per feature.
- Translate new abstractions into specific effects on helpers, groups, YAML scope, maintenance, and failure behavior.
- For a `.1` or later patch, distinguish a completed applicable check with no finding from an unperformed check. A relevant unperformed compatibility check can be material uncertainty; neutral findings after a completed review are not a reason to defer.
