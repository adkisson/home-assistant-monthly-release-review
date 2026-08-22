# Release Intake & Immediate-Upgrade Value

Covers Monthly Workflow steps 1–2.

## 1. Establish the release

If the owner names an exact version, use it. If not, determine the current monthly release as of today's date via search — do not assume a version from training data, from habit, or from a prior review earlier in this conversation. Home Assistant ships a new monthly release on a regular cadence, so "the current release" is a moving target that changes month to month; re-derive it every time rather than reusing what it was last time this skill ran.

Use the most current official material for the release phase:

- Before GA: review official beta or release-candidate notes when available.
- At GA: review the final official release notes and backward-incompatible changes.
- After GA: include patch notes and confirmed regressions relevant to the target version.

Do not substitute speculation for published beta or release-candidate documentation.

Confirm:

- Exact monthly release, such as `2026.8.0` — the version number itself is always the one just determined above, never hardcoded
- Actual release date
- Whether `.1` or later patches already exist
- Announced or customary timing of the first patch, only when officially documented
- Current known regressions or emergency patches
- Release phase: `.0`, `.1`, or later patch

Do not describe a release as "just released" without checking the date.

## 2. Evaluate value for the release phase

For a `.0`, identify only changes that materially justify day-zero adoption, such as:

- Security fixes
- Data-loss or reliability fixes
- Major performance improvements relevant to the installation
- Restart-state restoration
- Material improvements to installed integrations
- A feature the owner has previously needed
- Removal of an existing operational pain point

Do not treat cosmetic UI changes or broad feature lists as compelling by default.

For a `.1` or later patch, record whether the patch resolves an applicable regression or adds another owner-relevant benefit, but do not require one to recommend the upgrade. The decision for a later patch turns on whether the completed review identifies a concrete reason to remain behind.

## Standards for this stage

- Use official beta or release-candidate notes for prerelease reviews when available.
- Use exact dates and versions.
