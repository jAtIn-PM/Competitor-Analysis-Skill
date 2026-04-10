# Webex Context

Use this file whenever Cisco or Webex is one of the focal products in the analysis.

The purpose is not to sell Webex. The purpose is to anchor the comparison in current Webex reality before drawing conclusions about competitors.

## Core rule

- Establish the current Webex baseline first.
- Name the exact workload in scope before comparing vendors.
- Separate end-user capability from admin enablement, packaging, language support, and operational dependencies.

## Workload map

Start by placing the request into one or more Webex workloads:

- Webex Suite: meetings, messaging, collaboration workflows
- Webex Calling: calling, call summaries, telephony workflow
- Webex Contact Center: agent, supervisor, analyst, routing, post-call, and AI-assisted service workflows
- Webex AI Agent: self-service voice and digital agents
- Control Hub: admin setup, policy, rollout, and scope control
- Devices: room, desk, phone, and endpoint-assisted experiences

The Webex AI overview page groups Cisco AI Assistant and Webex AI Agent across Webex Suite, Customer Experience, and Devices, which is a useful reminder that the competitor set changes by workload rather than by brand alone.

## Current official reference points

Use these as starting anchors, then verify the latest page state during the live analysis:

### Meetings and recordings

- `AI-generated meeting summaries in Control Hub`:
  - Published April 6, 2026 in the retrieved Help Center result.
  - Indicates admins can turn AI-generated meeting summaries on or off for recorded meetings, including group or user targeting.
  - Notes important constraints such as English support, recording dependency, and vocabulary or speaker-identification limitations.

### Messaging

- `Webex App | Rewrite your messages with AI Assistant`:
  - Published May 1, 2025 in the retrieved Help Center result.
  - Shows messaging assistance is not just summarization; it also includes rewrite, tone, grammar, and formatting help.

- `Webex App | Conversational search with Cisco AI Assistant`:
  - Published October 31, 2025 in the retrieved Help Center result.
  - Shows a citation-backed retrieval pattern inside spaces. The answers are private to the user and not saved in the space.

### Calling

- `Webex App | AI-generated summaries for call recordings`:
  - Published October 13, 2025 in the retrieved Help Center page.
  - Confirms call summaries are tied to Webex Calling recordings, require admin enablement, and were listed as English-only in the retrieved page.

- `Use AI Assistant summaries on 9800/8875 (Webex Calling)`:
  - Published March 11, 2026 in the retrieved Help Center result.
  - Shows device-level meeting summary interactions on supported Cisco phones, which matters when competitors do not have the same endpoint surface area.

### Contact Center

- `Enable AI Assistant features in Control Hub for Webex Contact Center`:
  - Published April 7, 2026 in the retrieved Help Center result.
  - Useful for understanding queue, agent, and organization-level scope; SKU gating; and the current Webex Contact Center AI feature set.
  - Retrieved features included AI agent transfer summary, call drop summary, post-call summaries, real-time transcriptions, Real-Time Assist, agent wellbeing, Auto CSAT, sentiment analysis, and topic analytics.

### AI Agent

- `Webex AI Agent` overview:
  - The retrieved Help Center page did not show a visible publish date.
  - It distinguishes autonomous and scripted agents, knowledge-base usage, voice and digital interaction support, and analytics or performance workflows.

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

## Suggested competitor clusters

Use these only as starting points and narrow them to the exact problem:

- Collaboration and meetings: Microsoft Teams, Zoom, Google Workspace
- Calling and conversation intelligence: Microsoft Teams Phone, Zoom Phone, RingCentral, Dialpad
- Contact center: Genesys Cloud, NICE CXone, Five9, Talkdesk, Salesforce, Zoom Contact Center
- AI self-service and agentic support: Salesforce, Genesys, NICE, Intercom, Zendesk, or other AI-agent-focused vendors depending on the workflow

## Guardrail

Do not assume "Webex" is one product. If the request does not identify the workload, narrow it before researching the market.
