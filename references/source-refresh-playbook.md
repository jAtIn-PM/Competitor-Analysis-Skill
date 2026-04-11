# Source Refresh Playbook

Use this file when the question depends on current packaging, current feature availability, or a market area that may have moved since the maintained references were last refreshed.

The goal is to keep the skill source-driven over time, not just rich on day one.

## When to read this file

- When the user asks for the latest, current, or most recent view.
- When pricing, packaging, AI availability, add-ons, or admin gating could have changed.
- When a maintained profile or source map entry feels older than the battleground warrants.
- When two official sources appear to conflict.
- When the analysis spans three or more vendors and confidence could drift without a refresh workflow.

## Refresh order

1. Lock the battleground first: workload, buyer, region, and named competitors.
2. Refresh the Webex baseline from `source-map.md` and the relevant Webex workload file.
3. Refresh Webex packaging, gating, admin, device, or deep-dive files if those details affect the outcome.
4. Refresh each named competitor with current official product, documentation, and pricing sources.
5. Use analyst framing after product evidence, not before it.
6. Capture the changed or high-impact claims in `evidence-log-template.md`.

## What to refresh by battleground

| Battleground | Refresh first |
| --- | --- |
| Meetings | Summary availability, recording or transcript dependencies, admin controls, packaging signals |
| Messaging | AI writing, search or retrieval scope, privacy or admin controls, rollout scope |
| Calling | Recording dependencies, device support, PSTN or telephony claims, pricing or add-ons |
| Devices | Supported device families, workspace model, license implications, remote management claims |
| Contact Center | AI add-on scope, queue or role-level controls, self-service depth, analytics scope, pricing |
| AI agents | Voice and digital channel coverage, orchestration depth, handoff model, governance or usage limits |

## Working method

- Start with first-party pages that describe the workflow today.
- Add one pricing, packaging, or commercial source when monetization matters.
- Add one help or admin source when enablement or deployment friction matters.
- Prefer replacing stale assumptions over piling on extra links.
- Record exact check dates for claims that could move quickly.

## What to capture in the evidence log

- The exact claim being refreshed.
- The source URL or local reference file used.
- The date checked.
- Whether the refreshed evidence confirms, weakens, or overturns the maintained assumption.
- Whether the change affects the recommendation, competitor ranking, or Cisco implication.

## Good stop conditions

You have enough refreshed evidence when:

- the Webex baseline is current for the battleground,
- each major competitor has at least one current official source for the relevant workflow,
- the most decision-relevant pricing or packaging question is grounded,
- and the remaining uncertainty is explicitly called out rather than silently guessed.

## After the analysis

- If a maintained file drifted on a material recurring claim, update that reference file.
- If a source-map entry is no longer the best anchor, replace it.
- If the drift was only one-off or minor, keep it in the evidence log without over-editing the skill.

## Guardrail

Do not refresh everything by default. Refresh only the claims that could materially change the recommendation.
