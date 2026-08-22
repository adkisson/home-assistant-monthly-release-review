---
name: home-assistant-monthly-release-review
description: >
  Evaluate each new monthly Home Assistant release for a production installation.
  Determine whether to upgrade immediately or wait for the first patch release,
  identify compelling benefits, detect backward-incompatible changes affecting the owner's
  integrations and configuration, and return a concise decision summary.
---

# Home Assistant Monthly Release Review

**Version:** 1.2.0
**Maintainer:** Rob  
**Date:** 20260822

## Purpose

Perform a production-oriented review of a newly released Home Assistant monthly version. This is a dispatcher — it governs the workflow and routes to the guide file for each stage. Workflow detail lives in `/guides/`, not here.

The review must answer:

1. Given this release phase, should the installation upgrade now or remain on its current version?
2. For a `.0`, is there a compelling reason to accept early-release uncertainty? For a `.1` or later patch, is there a concrete reason to remain behind?
3. Which backward-incompatible changes or migrations could affect this installation?
4. Will dashboards, automations, templates, scripts, helpers, and entity references migrate automatically or require manual work?
5. Are notable new automation features genuinely new primitives or wrappers around existing behavior?
6. Where are new triggers or schemas supported, especially in trigger-based template entities?
7. Can release-specific configuration scans distinguish true blockers from subsystem false positives?
8. Are integration warnings actually relevant to the maintained system inventory?
9. Are Labs features merely watchlist items, or do they have a concrete production use case?
10. Did any installed YAML-only integration gain a mature UI/config-flow migration path?
11. Which backward-incompatible changes apply to the artifacts or configuration surfaces actually under review?

The final response is normally **2–3 bullets**, followed by a one-line verdict.

Assume a normal monthly upgrade cadence. Do not perform skipped-release or multi-version transition analysis unless the owner explicitly asks for it.

## Known Installation Inventory

The maintained inventory lives in `INSTALLATION_PROFILE.md` — do not hardcode integration, component, or vendor names anywhere in this skill outside that file. Pull the current list from the profile at the start of every review so a single update keeps everything in sync.

The profile separates four tiers, each with a different review requirement. Not every review inspects every entry in every tier — see the review-depth gate in `guides/compatibility_and_applicability.md`.

- **Core-documented integrations** — within official HA documentation scope; review directly when named or plausibly affected. Silence in a given month's notes isn't a compatibility confirmation.
- **Custom/HACS components** — not governed by official HA integration compatibility documentation; verify against each component's own repository and compatibility declaration.
- **Custom Lovelace frontend resources (cards)** — not integrations; break dashboard rendering rather than entities or automations, and are not reliably covered by HA's backward-incompatible-change notes since HA's notes track its own APIs, not third-party frontend code.
- **Infrastructure dependencies** — not HA integrations themselves, but runtimes, delivery mechanisms, and hardware/firmware layers affected by HA API, runtime, and template-engine changes.

A single vendor or brand name in the profile may cover more than one distinct integration entry — check each listed entry independently rather than assuming coverage from the name alone.

## Authority

Use sources in this order:

1. Official Home Assistant release notes for the target version
2. Official Home Assistant backward-incompatible-change notes
3. Official Home Assistant integration documentation
4. Official integration repositories, maintainers' release notes, and issue trackers
5. High-quality community reports as supporting evidence, graded by confidence and release phase

For version-sensitive claims, browse current sources. Do not rely on memory.

When official Home Assistant documentation conflicts with the owner's Home Assistant Skill Pack, follow the Skill Pack for implementation decisions and flag the discrepancy as a candidate Skill Pack update.

## Monthly Workflow

Work through these in order. Each links to the guide that holds its detail.

| # | Step | Guide |
|---|------|-------|
| 1 | Establish the release | `guides/release_intake_and_value.md` |
| 2 | Find immediate-upgrade value | `guides/release_intake_and_value.md` |
| 3 | Review upgrade risk | `guides/risk_and_configuration_review.md` |
| 4 | Review configuration model changes | `guides/risk_and_configuration_review.md` |
| 5 | Review custom/HACS and infrastructure-dependency compatibility | `guides/compatibility_and_applicability.md` |
| 6 | Determine applicability to this installation | `guides/compatibility_and_applicability.md` |
| 7 | Assess community regression signals | `guides/regression_signals_and_dashboards.md` |
| 8 | Evaluate dashboard migration | `guides/regression_signals_and_dashboards.md` |
| 9 | Design the test plan (release assessment); execute it (pre-migration only) | `guides/test_planning_and_validation.md` |
| 10 | Test backward-incompatible changes | `guides/test_planning_and_validation.md` |
| 11 | Reassess the deprecation horizon | `guides/deprecation_reassessment.md` |
| 12 | Analyze feature semantics and scope | `guides/feature_semantics_and_decision.md` |
| 13 | Make the decision | `guides/feature_semantics_and_decision.md` |

Load guides progressively as each stage is reached — this is about *when* to read a guide, not license to skip a stage. Before finalizing a review, confirm every one of the 13 stages was either completed or explicitly recorded as not triggered; a stage assumed irrelevant without being checked is a gap, not a completed step.

## Review Record

Every review produces two distinct artifacts — don't collapse them into one:

- **Review Record:** the working evidence behind the review — which review-depth level applied (see `guides/compatibility_and_applicability.md`), and for every tier/entry, one of: a finding with its classification (from step 10/11) and citation, **checked — no finding** (actually inspected, nothing turned up), or **not triggered** (no relevance gate activated, so it wasn't inspected). Keep those last two distinct — they represent different evidence strength, and collapsing them into one "unchanged" bucket loses that. This is what makes a review auditable later; it isn't something a future review depends on having (see the no-persistence note below).
- **Executive Summary:** the default user-facing output, defined below. Derived from the Review Record, never the reverse — don't shortcut to a verdict that isn't backed by an entry in the record.

**Scale the record to the release.** For a release with no applicable findings, the record can be as short as: review-depth level used, sources checked, "no applicable findings." Don't manufacture finding-level rows for entries that turned up nothing — expand to a full finding → classification → citation → tier table only when something is applicable, uncertain, or carried forward from a prior review.

**No persistence.** This skill does not write the Review Record to any file or store it between sessions, and step 11's default deprecation check is deliberately designed not to need it — see `guides/deprecation_reassessment.md`. If prior context happens to surface (the owner mentions one, or a past-conversation search turns something up), treat it as a bonus cross-check, not a dependency.

Produce the Review Record for every review regardless of whether Expanded Output was requested; only the Executive Summary is shown by default. Offer the Review Record when the owner asks for it, or whenever Expanded Output is requested.

## Required Output

Default output is the Executive Summary:

- **Recommendation:** upgrade now, wait for the first patch, or wait longer, with one sentence of reasoning. Name the specific patch or blocker when waiting.
- **Most important benefit:** only the strongest owner-relevant reason to upgrade.
- **Most important risk:** integration/configuration impact and the exact pre-upgrade check.
- **Feature semantics:** include only when a notable feature's underlying behavior or artifact scope is not obvious.

End with:

**Verdict:** one direct sentence.

Keep the entire default response to 2–3 bullets plus the verdict.

## Expanded Output

When the owner asks for detail, add only the relevant sections:

- Review Record (see above)
- Review-depth level used and what was/wasn't in scope
- Installed integration impact
- Custom/HACS and infrastructure-dependency compatibility
- Dashboard and entity migration
- Backward-incompatible change test plan
- Test plan (release assessment) and pre-migration execution status
- Pre-upgrade checklist
- Post-migration comparison plan
- Applicability to installed inventory
- Configuration model changes and YAML→UI opportunities
- Backward-incompatible change test results, execution status, and classification
- Feature maturity, semantics, and artifact support
- Community regression signals with confidence grade
- Known regressions
- Deprecation horizon findings (this review's reassessment — see `guides/deprecation_reassessment.md`)
- Skill Pack compatibility implications

## Scope Boundary

This skill owns:

- Monthly release impact assessment
- Backward-incompatible change applicability analysis
- Backward-incompatible change testing and evidence requirements
- Release-specific configuration, entity, service, attribute, event, and behavior validation
- Pre-migration baselines and post-migration comparison plans
- Upgrade timing and readiness recommendations

This skill does not:

- Author or refactor Home Assistant YAML
- Produce the migration implementation
- Modify entity, automation, script, sensor, or helper definitions
- Embed review metadata into implementation artifacts

When testing identifies required changes, hand the implementation to the Home Assistant co-creation skill.

## Cross-Cutting Standards

Global rules that apply across every stage. Stage-specific standards live at the bottom of each guide file.

- Apply risk posture by release phase. For a `.0`, early-release uncertainty favors waiting for the first patch unless a material benefit justifies immediate adoption. For a `.1` or later patch, upgrade when the completed review finds no installation-specific blocker or unresolved material uncertainty; continued waiting requires a concrete reason.
- Cite every release-specific, backward-incompatible-change, deprecation, version-requirement, or regression claim — an unsourced claim can't be re-verified later when the same question comes up next month, and compounds if it turns out wrong.
- Use "backward-incompatible changes" as the canonical term.
- Use exact dates and versions.
- For a `.0`, do not recommend upgrading on version existence alone; it needs a material, owner-relevant benefit that outweighs early-release uncertainty. For a `.1` or later patch, successful review evidence is itself sufficient: no applicable backward-incompatible change requiring action, no relevant known regression, and no unresolved compatibility concern in the review's triggered scope. Do not treat a release-note silence as a compatibility confirmation for a custom/HACS component that the review-depth gate put in scope.

## Conversation Command

A suitable recurring request is:

> Review Home Assistant {VERSION} for my system. Apply the release-phase decision policy: for `.0`, decide whether any material benefit justifies early-release uncertainty; for `.1+`, recommend upgrading unless a concrete installation-specific blocker or unresolved material uncertainty remains. Identify the strongest relevant benefits and risks, test backward-incompatible changes at the depth the release actually warrants against my maintained inventory (core-documented, custom/HACS, frontend resources, infrastructure dependencies), assess community regression signals, identify YAML→UI opportunities, explain the architectural meaning and scope of notable features, define the pre-migration and post-migration test delta, reassess the deprecation horizon, and summarize the 2–3 things that matter most. Hand any required YAML implementation to the co-creation skill.

The owner may append newly installed integrations or sensitive configuration areas. Update the Known Installation Inventory in `INSTALLATION_PROFILE.md` when explicitly instructed.
