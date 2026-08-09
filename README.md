# Home Assistant Monthly Release Review Skill

Reviews each new monthly Home Assistant release against a specific production installation, identifies relevant new features, backward-incompatible changes, deprecations, integration impacts, and validation requirements, and produces an evidence-based upgrade recommendation.

The review is conservative by design and is biased against recommending a `.0` release unless there is a compelling reason to upgrade immediately.

## Package structure

- **`SKILL.md`** — lean dispatcher. Purpose, the four-tier inventory model, source authority, the ordered workflow index (step → guide file), the Review Record / Executive Summary output contract, and scope boundary. Contains no step-by-step procedure and no hardcoded integration, component, or vendor names.
- **`guides/`** — one file per workflow-stage cluster, read only when that stage is in progress. Each file's own content is authoritative for its stage; `SKILL.md` doesn't restate it.
- **`INSTALLATION_PROFILE.example.md`** — generic template for the installation-specific inventory.
- **`INSTALLATION_PROFILE.md`** local single source of truth for what's actually installed, split into the four inventory tiers plus the actual configuration surfaces that exist (dashboards, entity registry, etc.). _This file is not included in the repository; users must create it locally from INSTALLATION_PROFILE.example.md._ It deliberately excludes review process/policy, which belongs only in guides/.

## Usage

Invoke the skill with a specific Home Assistant release to review that version.

If no release is specified, the skill defaults to the **most recent Home Assistant release**.

## Related skill

This skill identifies release-specific risks, required changes, and potential opportunities. Use a Home Assistant audit, configuration, or development skill to validate findings against the actual system and implement any required changes.

For a development skill example, see [Home Assistant Development Skillpack](https://github.com/adkisson/ha-development-skillpack).
