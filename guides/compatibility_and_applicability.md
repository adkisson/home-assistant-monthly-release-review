# Compatibility Surfaces & Installation Applicability

Covers Monthly Workflow steps 5–6.

Pull the current tier contents from `INSTALLATION_PROFILE.md` at the start of every review. Nothing in this guide names a specific integration, component, or vendor — the profile is the single source of truth for what is actually installed.

## Review depth: always / targeted / full sweep

The profile has roughly 80 entries across four tiers. An independent repository/issue check on every entry, every month, turns a routine release check into a research project — most releases only touch a handful of them. Use this gate instead of inspecting everything unconditionally:

- **Always:** the target release's own official notes, backward-incompatible changes, and any profile entry the release notes name directly. This is the floor for every review, regardless of how quiet the release looks.
- **Targeted:** a tier or entry whose interface the release plausibly touches, even when not named directly — for example, a frontend/Lovelace bundle change warrants a targeted check of the card tier; a WebSocket/API or template-engine change warrants a targeted check of runtime dependencies; a stated Python-version or Supervisor/OS change warrants a targeted check of whatever in the infrastructure tier actually depends on that layer. Judge "plausibly touches" from what the release notes say, not from tier membership alone.
- **Full sweep:** every tier, every entry, independently checked against its own repository or compatibility declaration. Reserve this for: the owner explicitly requests it, a major platform or runtime change is underway (a Core architecture change, a Python major-version bump, an OS image change), or a high-risk upgrade the owner has flagged as such. This is not the default monthly behavior.

Record which depth level applied and what was in scope — see the Review Record in `SKILL.md`. An entry not checked this month should show as **not triggered** (no relevance gate activated, so it wasn't inspected), distinct from **checked — no finding** (it was actually inspected and nothing turned up). These represent different evidence strength; collapsing them loses that distinction.

**Stopping rule for a full sweep.** Per entry, a sufficient check is: current release notes or changelog, the component's stated compatibility declaration or version bounds, open issues mentioning the target HA version, and any maintainer acknowledgment found along the way. That's the ceiling, not a floor to exceed — a full sweep checks every entry to this depth, not each entry exhaustively. Without a stopping rule, "full sweep" can turn into open-ended research on whichever entry looks most interesting.

## 5. Review custom/HACS and infrastructure-dependency compatibility

Within whatever depth level applies, check by category:

- **Custom/HACS components:** check against the component's own repository — compatibility pins (for example, `homeassistant` version bounds in a manifest), open issues referencing the target release, and maintainer release notes. This tier isn't governed by official HA compatibility documentation, so absence from HA's release notes isn't evidence of safety by itself — the component's own compatibility declaration is the authority here, not HA's, even though HA's notes occasionally mention third-party ecosystem effects in passing.
- **Custom Lovelace frontend resources (cards):** when in scope, check the entry's repository for reported breakage against the target release's frontend bundle. Breakage here tends to surface in the browser console rather than HA logs, so a clean Core upgrade log on its own isn't evidence a card still works.
- **Runtime/automation-engine dependencies:** check whether the release changes the WebSocket or REST API surface, entity/attribute state serialization, or the bundled template-engine version — when the release notes actually state such a change, or on a full sweep. Don't assume a runtime is affected just because something in Core changed; confirm the runtime actually shares that dependency. A new stated Python minimum for Core, for instance, only matters to a given runtime if that runtime shares Core's Python environment — check how it's actually deployed before flagging it.
- **Hardware coordinator/server dependencies:** check for new minimum server or integration-version requirements, and whether coordinator or server firmware needs an update, when the release notes mention that integration family or on a full sweep.
- **Platform/OS layer:** Core version, Supervisor version, and the underlying OS image version are independent release trains. Flag one as needing attention only when the release notes state a dependency on it — a Core-only release note isn't grounds to infer a Supervisor or OS action item.

Classify each finding using the same Recommended now / Optional / Defer / Not applicable scale used for configuration model changes.

## 6. Determine applicability to this installation

Separate findings into:

- **Global impact:** affects Home Assistant Core, common platform behavior, or a broadly used subsystem.
- **Installed-system impact:** affects an integration, dashboard, automation pattern, custom component, or configuration model actually present.
- **Watchlist only:** experimental or future-facing capability with no current production consequence.
- **Not applicable:** reviewed and confirmed absent from the installation.

Apply the review-depth gate above per tier — this step doesn't re-open entries step 5 already ruled out of scope. For each entry actually in scope this review, state: what changes, what may stop working, what migrates automatically, what requires user action, and what should be verified before upgrading.

Do not broaden an integration warning beyond the authoritative source. A shared vendor, device class, or event model resembling another entry isn't evidence that entry is affected too — unless an official source explicitly cross-references them (as noted for the LG and Tesla pairs in the profile), which is authoritative evidence rather than inference from resemblance. When a single vendor or brand name in the profile covers more than one distinct integration entry, evaluate each entry independently.

When the owner removes an integration, update the maintained inventory and stop carrying it forward.

## Standards for this stage

- Don't broaden an integration impact beyond the authoritative source, or similar cases where a resemblance is mistaken for confirmed shared behavior.
- Absence of a custom/HACS component from official release notes is normal for that tier, not evidence it's unaffected — verify against the component's own compatibility declaration when it's in scope for this review's depth level.
- Check a runtime dependency's API/WebSocket surface and template-engine version only when the release notes indicate a change there, or on a full sweep — and only for runtimes that actually share the affected dependency, not every runtime in the tier by default.
- Treat Core, Supervisor, and OS image versions as independent surfaces — each ships on its own cadence with its own version numbering, so a clean Core changelog doesn't mean the other two are unaffected this month, but it also isn't grounds to inspect them absent a stated dependency.
- Remove integrations from the maintained inventory when the owner confirms they are no longer installed.
