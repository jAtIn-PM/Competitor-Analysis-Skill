# Source Map

Use this file as the entry point for concrete sources.

The goal is to make the skill source-driven instead of memory-driven. Start here when the question is about Cisco or Webex, and then branch into the right workload reference file.

## How to use this file

- Treat this as a routing table, not the final analysis.
- Prefer the official Webex Help Center and Webex product pages listed here before searching more broadly.
- Record the date you checked each source when using it in a live analysis.
- When a source here conflicts with a newer official page, use the newer page and update this file later.

## Date checked

- This source map was refreshed on April 11, 2026.

## Official Webex anchors

| Workload | Source | Why it matters |
| --- | --- | --- |
| Cross-suite AI overview | [Webex AI overview](https://help.webex.com/en-us/webex-ai) | Best starting point for understanding how Cisco AI Assistant and Webex AI Agent are positioned across Suite, Customer Experience, and Devices. |
| Meetings | [AI-generated meeting summaries in Control Hub](https://help.webex.com/article/nyus067/AI-generated-meeting-summaries-in-Control-Hub) | Shows admin enablement, recording dependency, targeting controls, and important limitations for meeting summaries. |
| Messaging | [Webex App \| Rewrite your messages with AI Assistant](https://help.webex.com/en-us/article/7bgx73/Webex-App-%7C-Rewrite-your-messages-with-AI-Assistant) | Useful for understanding writing assistance rather than only summarization. |
| Messaging | [Webex App \| Conversational search with Cisco AI Assistant](https://help.webex.com/en-us/article/ny9d1j1/) | Important for citation-backed retrieval and how AI answers are scoped privately inside spaces. |
| Messaging admin controls | [Customize Cisco AI Assistant and AI features in Control Hub](https://help.webex.com/article/9dofjcb/Customize-Cisco-AI-Assistant-and-AI-features-in-Control-Hub) | Helpful for understanding organization-level messaging controls, search-source controls, and per-user or template rollout. |
| Calling | [Webex App \| AI-generated summaries for call recordings](https://help.webex.com/en-us/article/9leme/Webex-App-%7C-AI-generated-summaries-for-call-recordings) | Clarifies that calling summaries are tied to recordings and admin enablement. |
| Calling and devices | [Use AI Assistant summaries on 9800/8875 (Webex Calling)](https://help.webex.com/en-us/article/jebzsi) | Useful for device-surface differentiation versus vendors without Cisco endpoint reach. |
| Contact Center | [Enable AI Assistant features in Control Hub for Webex Contact Center](https://help.webex.com/en-us/article/ndezdu5/Enable-AI-Assistant-features-in-Control-Hub-for-Webex-Contact-Center) | Best current anchor for Contact Center AI features, gating, and Control Hub scope. |
| AI Agent | [Webex AI Agent](https://help.webex.com/webex-ai-agent) | Starting point for autonomous and scripted self-service agent workflows. |

## Gartner artifact in use

| Artifact | Type | Why it matters |
| --- | --- | --- |
| `Magic Quadrant for Contact Center as a Service` (G00826569, September 8, 2025) | User-supplied analyst report | Useful for category framing, vendor set, and strategic caution signals, but not for current feature truth. |

## Routing rules

- If the request depends on what is default-on, admin-enabled, recording-dependent, device-limited, or add-on tied, read `webex-packaging-and-gating.md` before the workload file.
- If the request is about meetings or recap workflows, read `webex-meetings.md`.
- If the request is about spaces, messages, writing assistance, or knowledge retrieval, read `webex-messaging.md`.
- If the request is about telephony, call recordings, or device surfaces, read `webex-calling.md`.
- If the request is about agents, supervisors, queues, routing, or post-call operations, read `webex-contact-center.md`.
- If the request is about digital or voice self-service agents, read `webex-ai-agent.md`.
- If the request asks where Cisco has leverage, differentiation room, or a durable right to win, read `webex-right-to-win.md` after the workload file.
- If Gartner is in scope, read `gartner-ccaas-notes.md` and `gartner-context.md` after the workload file, not before it.

## Maintained competitor profiles

- Microsoft Teams: `competitor-profiles/microsoft-teams.md`
- Zoom: `competitor-profiles/zoom.md`
- Genesys: `competitor-profiles/genesys.md`
- NICE: `competitor-profiles/nice.md`
- Five9: `competitor-profiles/five9.md`
