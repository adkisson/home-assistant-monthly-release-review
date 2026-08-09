# Pre-Migration Test Planning & Backward-Incompatible Change Testing

Covers Monthly Workflow steps 9–10.

## 9. Design the test plan (release assessment), execute it (pre-migration)

These are two different moments, not one step. Conflating them either produces stale evidence — a baseline captured during a decision-only review, weeks before the owner actually upgrades, doesn't reflect the system's state on upgrade day — or skips design work entirely while the owner is still deciding whether to upgrade at all.

### Release assessment — every review, regardless of whether the owner ends up upgrading

Design the plan; this phase doesn't touch the live installation:

- **Changed-surface tests:** identify what needs testing — every installed integration, entity, attribute, service, event, dashboard, template, automation, or script touched by a backward-incompatible change.
- **Critical-path tests to include:** identify which of the owner's critical systems (safety, security, access, presence, lighting, climate, notifications, cameras, vacuums, and similar) this specific release actually touches, rather than defaulting to re-testing all of them for every release regardless of relevance.
- **Expected outcomes:** state what success looks like before and after migration for each identified test; do not rely on "seems to work."
- **Rollback triggers:** define which failed tests would require rollback rather than continued troubleshooting.
- **Test limitations:** identify behaviors that cannot be safely exercised in advance, such as destructive actions or rarely occurring events.

The output of this phase is the **release-specific delta** to the standing test suite — a plan, not evidence. It should not redesign the permanent test architecture every month.

### Pre-migration execution — only immediately before the upgrade actually happens

Capture baseline evidence right before performing the upgrade, not during an earlier decision-only review:

- **Baseline capture:** record the current Core version, integration health, Repairs items, unavailable entities, disabled entities, and relevant log warnings. Distinguish an integration-level setup failure from individual unresponsive devices under an otherwise-functional integration; only the former is a pre-existing condition worth excluding from the release's blame.
- **Evidence:** capture entity states, attributes, event payloads, screenshots, traces, or log excerpts for each test identified during release assessment.
- Run the critical-path and changed-surface tests identified during release assessment against this fresh baseline.

Entity-registry inspection and configuration validation are upstream capabilities. Reuse their existing outputs when available rather than duplicating their full workflows. Add only release-specific validation such as:

- Removed or renamed entities, attributes, services, events, or configuration keys
- Newly disabled replacement entities
- Entity/device count changes for affected integrations
- Target-release schema checks where supported
- Before/after reference checks for affected automations, scripts, templates, and dashboards

Separate these stages:

1. **Pre-migration baseline test** — prove the existing system is healthy and record expected behavior, captured immediately before migration, not earlier.
2. **Migration execution** — perform backup, upgrade, and any required entity or configuration changes.
3. **Post-migration comparison** — rerun the same tests and compare results against the baseline.
4. **Release-specific validation** — test new migrations, renamed entities, removed attributes, or changed integration behavior.

## 10. Test backward-incompatible changes

For every backward-incompatible change relevant to the installation, define and execute or specify the minimum validation needed to determine impact.

Testing must cover whatever step 3's risk survey actually surfaced for this release — reuse that survey rather than re-deriving scope from scratch. The recurring surfaces, when they apply: configuration schema, services and actions, state attributes, events and triggers, runtime behavior, entity and device registry behavior, dashboard/template/automation/script references, and integration version or firmware prerequisites.

Label each test's **execution status** — this is separate from the result classification below, and matters because a defined-but-unexecuted test should never read like a completed validation:

- **Executed:** run directly against the live installation (Developer Tools, template probes, or similar) with observed results recorded.
- **Owner-executed with supplied result:** the owner ran the check and reported the outcome back.
- **Specified but pending:** the test is fully defined — what to check and how — but hasn't been run yet.
- **Not safely testable:** can't be exercised without risk (destructive actions, rarely occurring events); documented as a test limitation instead of a result.

Classify each result:

- **Upgrade blocker:** confirmed use of behavior or configuration removed by the target release
- **Migration required:** applicable change that must be remediated before or during upgrade
- **False positive:** a similar token or pattern belongs to another subsystem or semantic context
- **Valid current state:** reviewed and unaffected
- **Inventory-only:** useful for understanding scope but not evidence of failure
- **Verification gap:** available evidence is insufficient to determine applicability

A result classification only carries weight alongside its execution status — "valid current state" from a "specified but pending" test is really just a prediction, and the Review Record should show it as one.

Respect subsystem boundaries. Home Assistant Core YAML, device-firmware platforms, add-on configuration, generated files, custom components, and frontend resources must not be interpreted under one shared schema.

This skill is responsible for:

- Selecting the correct test for each backward-incompatible change
- Defining the files, entities, attributes, services, events, and behaviors in scope
- Excluding known false positives
- Interpreting the results
- Determining whether the result blocks the upgrade
- Producing the migration requirements for handoff

This skill may provide safe, read-only validation commands, template checks, entity-registry comparisons, and test procedures. It must not author the replacement YAML or perform the implementation refactor.

Absence of a match proves only that the selected test did not find that condition. It does not prove the entire installation is compliant.

## Standards for this stage

- Design the test plan during release assessment; capture baseline evidence only during pre-migration execution, immediately before the upgrade — not earlier.
- Treat restarts, unavailable entities, entity-registry changes, and manual overrides as normal operating conditions — the baseline needs to separate this release's actual failures from ordinary background noise, or every review drowns in false positives that were true before the upgrade too.
- Reuse the same observable tests before and after migration so results are comparable.
- Reuse existing entity-registry and configuration-validation outputs; add only release-specific deltas.
- Always pair a result classification with its execution status — an unexecuted test is a plan, not a finding.
