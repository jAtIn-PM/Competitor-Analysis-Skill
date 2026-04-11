---
name: competitor-analysis-skill
description: "Analyze competitors, adjacent products, and market patterns to help product managers understand how similar problems are already solved, where solutions converge, what appears to be table stakes, and what that implies for Cisco. Use when asked to analyze competitors, compare an idea to the market, identify table stakes, understand how others solve a problem, assess convergence or differentiation, or turn internal battlecards, notes, and public research into a concise decision brief."
---

# Competitor-Analysis-Skill

Use this skill to sharpen product judgment about a market problem, not to outsource strategy. The goal is to produce a concise, evidence-backed view of how comparable problems are being solved and what that means for Cisco's options.

When Cisco or Webex is part of the comparison, establish the current Webex baseline first and use that as the anchor before judging competitors.

## Quick Start

1. Constrain the question before researching. Lock the product/problem area, user or buyer, target segment, region, and any named competitors if the request already implies them.
2. If Cisco or Webex is in scope, start with `references/source-map.md`, `references/webex-context.md`, and `references/webex-packaging-and-gating.md`, then read the workload file that best matches the question. If the battleground is admin-heavy, device-heavy, or a deep contact-center workflow, read the focused Webex reference file too. If the recommendation depends on where Cisco has durable leverage, read `references/webex-right-to-win.md`. If a named competitor has a maintained profile in `references/competitor-profiles/`, read that too.
3. Inventory the evidence the PM actually supplied. Call out internal artifacts, analyst reports, and notes in hand and identify what is still missing.
4. Gather current public evidence with primary sources first. Prefer official product pages, docs, pricing pages, release notes, and announcements.
5. If the user supplied Gartner or other analyst material, use `references/gartner-ccaas-notes.md` and `references/gartner-context.md` so analyst framing strengthens judgment without replacing product evidence.
6. Synthesize into PM judgment. Highlight convergence, table stakes, divergence, and implications for Cisco. Use `references/decision-rubric.md` when a structured comparison or scoring lens would improve clarity.
7. Return the default decision brief from `references/output-template.md`, unless the user explicitly asked for `references/output-template-exec-brief.md`, `references/output-template-battlecard.md`, or `references/output-template-gap-analysis.md`.

## Workflow

## 1. Frame the Question

Reduce scope before expanding it.

- Identify the exact problem to compare, not the entire product category.
- If Webex is in scope, identify the exact Webex workload: Meetings, Messaging, Calling, Contact Center, AI Agent, Devices, Control Hub, or cross-suite workflow.
- Capture the operating context: target persona, segment, deployment model, geography, and buying motion if relevant.
- Use the competitors named by the user when available.
- If the request is underspecified, ask only the minimum clarifying questions needed to avoid researching the wrong market.
- Default to 3-5 competitors if no list is provided.

## 2. Inventory Available Evidence

Start with what the PM already knows.

- List the internal artifacts provided in the thread, such as battlecards, notes, decks, strategy docs, customer anecdotes, or analyst reports.
- State clearly what those artifacts can and cannot support.
- Treat internal material as input, not as automatically verified truth.
- Do not imply access to internal systems, hidden documents, or prior company knowledge that was not explicitly provided.

Read `references/source-rules.md` before using any evidence.

## 3. Research Public Evidence

Build the external view carefully.

- Prefer primary sources in this order: official product pages, documentation, pricing pages, release notes, blogs, demos, and recorded events.
- If Webex or Cisco is in scope, read `references/source-map.md` first, then `references/webex-context.md`, then `references/webex-packaging-and-gating.md`, and then the workload file that best matches the battleground:
  - `references/webex-meetings.md`
  - `references/webex-messaging.md`
  - `references/webex-calling.md`
  - `references/webex-contact-center.md`
  - `references/webex-ai-agent.md`
  - `references/webex-admin-surfaces.md` when the battleground is Control Hub, rollout, governance, or workspace administration
  - `references/webex-devices-context.md` when the battleground depends on phones, room devices, or shared workspaces
- If the Contact Center comparison narrows to a specific motion, also read:
  - `references/webex-agent-assist.md`
  - `references/webex-supervisor-analytics.md`
  - `references/webex-self-service.md`
- If the user provided Gartner material, read `references/gartner-ccaas-notes.md` and `references/gartner-context.md` after the workload file so analyst framing does not override current product evidence.
- If the recommendation depends on why Cisco may win, read `references/webex-right-to-win.md` after the relevant Webex workload file so the implication section is grounded in current admin, device, telephony, and CX signals.
- If source freshness or packaging drift may change the judgment, read `references/source-refresh-playbook.md` and capture material claims in `references/evidence-log-template.md`.
- If a named competitor has a profile in `references/competitor-profiles/`, read it after the relevant Webex workload file so the comparison starts from a grounded baseline rather than broad market memory.
- If the user wants a directional battlecard or likely decision dynamics, read `references/webex-win-loss-patterns.md` after the baseline and competitor evidence, not before.
- Use secondary sources only when primary evidence is unavailable or to triangulate positioning and market narrative.
- Record concrete dates for evidence that may have changed recently.
- Keep notes at the level of observable product behavior, packaging, pricing signals, positioning, and workflow shape.
- Avoid padding the brief with stale facts or broad company background.

## 4. Analyze the Market Pattern

Use the evidence to reduce ambiguity, not to create a generic market report.

- Identify where solutions converge. This is the fastest path to table stakes.
- Identify where solutions diverge. Distinguish between true differentiation, segment-specific adaptation, and inconsistent execution.
- Compare what appears productized versus what appears to require services, customization, or enterprise effort.
- When Webex is in scope, compare competitors against the current Webex baseline explicitly: what Webex already does, what is gated by admin controls or SKUs, what depends on recordings, transcripts, devices, or layouts, what is workload-specific, and what still appears weak or missing.
- When Gartner material is provided, use it to sharpen category framing, vendor set, and buying criteria, but do not let quadrant placement or analyst language override current workflow evidence.
- Separate facts from inference. Make it explicit when you are interpreting a pattern rather than citing a feature.
- Translate findings into implications for Cisco: what looks necessary, what appears optional, where Cisco may have leverage, and which questions remain open.

Read `references/analysis-lens.md` during synthesis.
Read `references/webex-right-to-win.md` when the key question is where Cisco has durable leverage rather than feature parity alone.
Read `references/webex-win-loss-patterns.md` when the user wants battlecard-style directional judgment, but do not let it override current evidence.
Read `references/decision-rubric.md` when the user would benefit from a scored or dimension-based comparison.
Read `references/evidence-log-template.md` when the analysis spans several vendors or needs a traceable evidence trail.

## 5. Return the Decision Brief

Use the default structure in `references/output-template.md` unless the user explicitly asks for a different output mode.

Use these alternates when they fit better:

- `references/output-template-exec-brief.md`
- `references/output-template-battlecard.md`
- `references/output-template-gap-analysis.md`

The final answer should:

- Stay concise and PM-facing.
- Include dates for current public evidence.
- Include a Webex baseline subsection when Cisco or Webex is in scope.
- Include the primary sources checked when that helps the reader trust the output.
- Distinguish facts, inference, and recommendations.
- Call out confidence level and missing evidence.
- Include one compact comparison table when it helps the reader scan quickly.
- Avoid turning into a battlecard unless the user explicitly asks for one.

## Quality Rules

- Prefer precision over coverage. A smaller, grounded brief is better than a broad but weak report.
- Never present an unsupported claim as settled fact.
- Never imply Cisco should copy a competitor without explaining why the pattern matters.
- When evidence is mixed or thin, say so plainly.
- If the public picture is fast-moving, note the exact dates used and the risk that the market has moved since then.
- Do not let Gartner placement or analyst labels substitute for current product evidence.
- Do not let maintained win-loss patterns substitute for current product evidence.
- Do not reproduce proprietary Gartner content beyond short, necessary paraphrases or a brief excerpt when the user supplied the document and explicitly needs it.

## Reference Map

- Read `references/source-rules.md` before evaluating evidence quality or mixing internal and public inputs.
- Read `references/source-map.md` before live Webex or Cisco research so you start from concrete sources instead of memory.
- Read `references/webex-context.md` whenever Cisco or Webex is part of the comparison.
- Read `references/webex-packaging-and-gating.md` whenever the judgment depends on default-on behavior, admin scope, add-ons, recordings, transcripts, devices, or rollout friction.
- Read the workload file that matches the battleground.
- Read `references/webex-admin-surfaces.md` for Control Hub, governance, troubleshooting, roles, rollout, or workspace administration.
- Read `references/webex-devices-context.md` for devices, rooms, phones, workspaces, or endpoint-led differentiation.
- Read `references/webex-agent-assist.md`, `references/webex-supervisor-analytics.md`, or `references/webex-self-service.md` for deeper contact-center comparisons.
- Read `references/webex-right-to-win.md` whenever the user wants implications for Cisco, Webex leverage, or a grounded view of where Cisco may still win.
- Read `references/webex-win-loss-patterns.md` only after the baseline and competitor evidence when the user wants likely decision dynamics.
- Read `references/source-refresh-playbook.md` and `references/evidence-log-template.md` whenever freshness, pricing drift, or multi-vendor traceability matters.
- Read a competitor profile in `references/competitor-profiles/` whenever the user names a covered competitor.
- Read `references/gartner-ccaas-notes.md` and `references/gartner-context.md` whenever the user supplied Gartner material or wants analyst framing included.
- Read `references/decision-rubric.md` whenever a weighted or scored comparison would make the recommendation clearer.
- Read `references/output-template.md` before drafting the final answer so the shape stays consistent, or use an alternate output template when the user asks for a different format.

## Typical Requests

- "Use $competitor-analysis-skill to understand how competitors handle AI-assisted meeting summaries for enterprise buyers."
- "Compare our idea to the market and tell me what looks table stakes versus differentiated."
- "I have internal notes plus a few competitor names. Turn that into a concise decision brief for Cisco."
- "Use $competitor-analysis-skill to compare Webex Contact Center AI Assistant against Genesys, NICE, and Five9."
- "Turn this into an exec brief for leadership, not a full market report."
- "Create a battlecard for Webex versus RingCentral in AI-heavy calling."
- "Anchor this analysis in current Webex help docs and the attached Gartner Magic Quadrant."
