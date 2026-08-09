# Upgrade Risk & Configuration Model Review

Covers Monthly Workflow steps 3–4.

## 3. Review upgrade risk

Review:

- Backward-incompatible changes
- Removed or renamed entities, attributes, services, events, and device classes
- Minimum supported firmware, application, library, or server versions
- Integration removals
- Entity-registry migrations and device splitting/merging
- Changes to template, automation, script, helper, recorder, database, frontend, or dashboard behavior
- Startup, restore-state, availability, and race-condition implications
- Known early-release regressions

Distinguish confirmed backward-incompatible changes from speculative risk. This survey is what step 10 tests against — it doesn't need to be re-derived there.

## 4. Review configuration model changes

Identify changes that alter how integrations or features are configured and maintained:

- Existing YAML-only integrations that now support config flow or UI setup
- New config flows for integrations already present in the installation
- YAML import or migration paths
- YAML deprecations and planned removals
- UI-managed options that replace static YAML
- Changes that reduce or increase long-term maintenance burden

Classify each opportunity:

- **Recommended now:** mature migration path, clear maintenance benefit, low operational risk
- **Optional:** supported and useful, but no urgency
- **Defer:** experimental, incomplete, lossy, difficult to roll back, or offers no concrete benefit
- **Not applicable:** integration or configuration model not present

Do not assume that a newly listed integration means an existing YAML integration gained UI support. Verify the actual config-entry or migration behavior in official documentation or source.

For an advanced YAML-driven installation, explicitly state whether the change:

- Reduces upgrade churn
- Improves secret handling or credential rotation
- Preserves deterministic configuration
- Weakens reviewability or version-control visibility
- Requires re-creation of devices, entities, options, or unique IDs
- Is reversible

## Standards for this stage

- Verify YAML→UI migrations explicitly; do not infer them from integration listings.
