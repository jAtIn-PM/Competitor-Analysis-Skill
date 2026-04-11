# Webex Context

Use this file whenever Cisco or Webex is one of the focal products in the analysis.

The purpose is not to sell Webex. The purpose is to anchor the comparison in current Webex reality before drawing conclusions about competitors.

## Core rule

- Establish the current Webex baseline first.
- Name the exact workload in scope before comparing vendors.
- Separate end-user capability from admin enablement, packaging, language support, and operational dependencies.
- Start with `source-map.md`, then `webex-packaging-and-gating.md`, then choose the workload file that matches the battleground.
- If the recommendation depends on Cisco leverage, read `webex-right-to-win.md` after the workload file instead of inferring a right to win from brand familiarity.

## Workload router

Read the file that best matches the question:

- `webex-meetings.md` for meeting recap, chapters, action items, and recorded-meeting workflows.
- `webex-messaging.md` for spaces, rewriting, summaries, conversational retrieval, and messaging controls.
- `webex-calling.md` for telephony, recordings, summaries, and device-level AI surfaces.
- `webex-admin-surfaces.md` for Control Hub, governance, service assignment, troubleshooting, and rollout discipline.
- `webex-devices-context.md` for room systems, desk phones, shared workspaces, and endpoint-led differentiation.
- `webex-contact-center.md` for agent, supervisor, analyst, queue, routing, transcription, and post-call operations.
- `webex-ai-agent.md` for autonomous or scripted self-service voice and digital agents.

## Cross-suite reminder

The Webex AI overview page groups Cisco AI Assistant and Webex AI Agent across Webex Suite, Customer Experience, and Devices. That is a useful reminder that the competitor set changes by workload rather than by brand alone.

## What to pay attention to in Webex docs

- Whether a capability is generally available, admin-enabled, limited to a platform variant, or marked coming soon.
- Whether the workflow is live, post-event, or tied to recordings and transcripts.
- Whether the feature lives in the user app, Contact Center desktop, device UI, or Control Hub.
- Whether the capability depends on queue scope, agent profile, custom layouts, call recording, transcripts, or supported languages.
- Whether the value is in the standalone feature or in the cross-suite handoff between meetings, messaging, calling, contact center, and devices.

## Good Webex-specific comparison prompts

- Does the competitor match Webex at the same workload boundary, or are we comparing a suite claim to a deeper point solution?
- Is the competitor stronger in user delight while Webex is stronger in admin control, or vice versa?
- Does the competitor rely on services and workflow design where Webex appears productized, or the reverse?
- Does Cisco have leverage because of Control Hub, telephony, device estate, enterprise governance, or cross-workload continuity?
- Are we evaluating customer experience operations, collaboration, or AI self-service? The answer changes the competitor set materially.

## Contact Center deep-dive router

If the battleground is narrower than general CCaaS, also read:

- `webex-agent-assist.md`
- `webex-supervisor-analytics.md`
- `webex-self-service.md`

## Cisco leverage router

If the user is asking where Cisco has durable leverage, read:

- `webex-right-to-win.md`

## Research hygiene router

If source freshness or multi-vendor traceability matters, read:

- `source-refresh-playbook.md`
- `evidence-log-template.md`

If the user wants a directional battlecard after evidence is grounded, read:

- `webex-win-loss-patterns.md`

## Competitor profile router

If the user names one of these competitors, read the maintained profile after the workload file:

- `competitor-profiles/microsoft-teams.md`
- `competitor-profiles/zoom.md`
- `competitor-profiles/genesys.md`
- `competitor-profiles/nice.md`
- `competitor-profiles/five9.md`
- `competitor-profiles/ringcentral.md`
- `competitor-profiles/dialpad.md`
- `competitor-profiles/salesforce.md`

## Guardrail

Do not assume "Webex" is one product. If the request does not identify the workload, narrow it before researching the market.
