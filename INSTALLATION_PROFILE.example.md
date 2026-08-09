# Installation Profile

Copy this file to `INSTALLATION_PROFILE.md` and customize that local copy for the Home Assistant installation being reviewed. `INSTALLATION_PROFILE.md` is intentionally excluded from Git so installation-specific details do not enter the public repository.

This file holds system facts only — what's installed and how it's configured. Review process, policy, and scope ownership belong in `SKILL.md` and `guides/`.

## Release-review inventory

### Core-documented

List official Home Assistant integrations that are actually installed and relevant to release review.

- `<core integration>`
- `<core integration>`

### Custom / HACS components

List installed custom integrations or HACS components. These generally require checking their own repositories or maintainer release notes in addition to Home Assistant release notes.

- `<custom component>`
- `<custom component>`

Downloaded but not confirmed active, if applicable:

- `<component to verify>`

### Custom Lovelace frontend resources

List custom cards or frontend resources whose compatibility matters to dashboards.

- `<frontend resource>`
- `<frontend resource>`

### Infrastructure dependencies

List non-integration dependencies that can be affected by Home Assistant API, runtime, protocol, server, firmware, or template-engine changes.

- `<dependency or add-on>`
- `<coordinator/server/firmware dependency>`

## Installed configuration surfaces

List only configuration surfaces that actually exist and may need release-specific validation.

Examples:

- Auto-generated dashboards
- Manually configured dashboards
- Custom cards and templates
- Trigger-based template entities
- Automations referencing integration attributes
- Entity registry

Remove examples that do not apply and add any important installation-specific surfaces.

## Platform / OS layer

Track the installation platform and independently versioned layers that can break separately from Home Assistant Core.

- Installation type: `<Home Assistant OS / Container / Core / other supported deployment>`
- Host/platform: `<generic hardware or environment description if useful>`
- Supervisor: `<present / not present>`
- Independently versioned add-ons or services: `<list>`
- Relevant firmware dependencies: `<list>`

Avoid secrets, credentials, tokens, internal hostnames, public IP addresses, or other values that are not necessary for release-impact analysis.

## Risk posture

Describe the installation's upgrade philosophy. Example:

- Production system
- Prefer waiting for `.1` unless a material benefit justifies day-zero adoption
- Stability and deterministic behavior outweigh early feature access

## Test tooling in development

Optional roadmap facts that affect how release reviews can be validated. Keep workflow policy in the skill and guides, not here.

- `<validation capability under development>`
