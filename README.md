# Competitor-Analysis-Skill

`Competitor-Analysis-Skill` is a reusable PM craft skill for analyzing how comparable problems are solved in the market and what that implies for Cisco product decisions.

The skill is designed to work across both Codex and Claude:

- the shared skill logic lives in [`SKILL.md`](./SKILL.md)
- Codex-specific UI metadata lives in [`agents/openai.yaml`](./agents/openai.yaml)

## What It Does

This skill helps a PM:

- understand how competitors or adjacent products solve a specific problem
- identify convergence and likely table stakes
- spot meaningful divergence versus noisy differences
- combine PM-supplied internal notes with current public evidence
- start from maintained competitor profiles for recurring Webex battlegrounds
- surface grounded Cisco or Webex right-to-win themes without turning them into generic platform claims
- use a refresh playbook and evidence log when the market may have moved
- score vendors on a repeatable decision rubric when that adds clarity
- switch between decision brief, exec brief, battlecard, and gap-analysis outputs
- return a concise PM-ready output instead of a generic long-form market report

## Webex-Specific Mode

This repository now includes a Webex-aware workflow for Cisco comparisons.

When Cisco or Webex is in scope, the skill is designed to:

- establish the current Webex baseline first from official Webex sources
- route itself through a source map, a packaging-and-gating lens, and the correct workload file instead of one generic summary doc
- distinguish end-user workflow from admin enablement, SKU gating, and language or recording dependencies
- compare competitors against current Webex reality rather than a stale product impression
- separate durable Cisco leverage from narrow feature parity
- drill deeper into admin surfaces, devices, and contact-center subdomains when those are the real battleground
- translate findings into implications for Cisco and Webex specifically

Start with:

- [`references/source-map.md`](./references/source-map.md)
- [`references/webex-context.md`](./references/webex-context.md)
- [`references/webex-packaging-and-gating.md`](./references/webex-packaging-and-gating.md)

Then use the workload file that matches the battleground, [`references/webex-right-to-win.md`](./references/webex-right-to-win.md) when the question is about Cisco leverage rather than parity alone, and the admin, devices, or contact-center deep-dive files when the battleground is narrower than a generic workload comparison.

## Gartner And Analyst Context

The skill can also use supplied Gartner or other analyst material, but only as market framing.

That means the skill will:

- use analyst reports to understand category definitions, vendor sets, and buying criteria
- keep current product evidence anchored in official docs and product sources
- avoid reproducing proprietary analyst content beyond brief paraphrases
- call out the report date so the user can judge staleness risk

See:

- [`references/decision-rubric.md`](./references/decision-rubric.md)
- [`references/gartner-ccaas-notes.md`](./references/gartner-ccaas-notes.md)
- [`references/gartner-context.md`](./references/gartner-context.md)

## Default Output

The default deliverable is a compact decision brief with:

- question being evaluated
- scope and competitors reviewed
- current Webex baseline when relevant
- analyst framing used when relevant
- key evidence with dates
- convergence and table stakes
- notable divergence
- implications for Cisco or Webex
- Cisco right to win when relevant
- open questions and confidence

Alternate built-in formats now include exec brief, battlecard, and gap analysis templates.

See [`references/output-template.md`](./references/output-template.md).

## Scale And Repeatability

This repository now also includes support for:

- refreshing stale or fast-moving sources with [`references/source-refresh-playbook.md`](./references/source-refresh-playbook.md)
- keeping a lightweight working trail with [`references/evidence-log-template.md`](./references/evidence-log-template.md)
- using reusable directional patterns from [`references/webex-win-loss-patterns.md`](./references/webex-win-loss-patterns.md) after evidence is gathered
- going deeper on Webex admin surfaces, devices, agent assist, supervisor analytics, and self-service workflows
- covering additional recurring competitors such as RingCentral, Dialpad, and Salesforce

## How To Use

Use the skill when you want help with prompts like:

- "Analyze how competitors handle AI-assisted meeting summaries for enterprise buyers."
- "Compare our idea to the market and tell me what looks table stakes versus differentiated."
- "Use $competitor-analysis-skill with these internal notes and competitor names to create a concise decision brief."
- "Compare Webex Contact Center AI features to Genesys and NICE using the attached Gartner report."

The skill works best when the prompt includes:

- the specific product problem or workflow
- target user, segment, or buyer when known
- named competitors, if you already have a set in mind
- any internal battlecards, notes, decks, Gartner studies, or hypotheses you want considered

## Research Rules

The skill is intentionally opinionated about evidence quality:

- prefer primary sources first
- include concrete dates when recency matters
- separate facts from inference
- do not imply hidden internal access
- call out missing evidence instead of guessing
- anchor Cisco comparisons in current Webex evidence when relevant

See:

- [`references/source-rules.md`](./references/source-rules.md)
- [`references/source-map.md`](./references/source-map.md)
- [`references/analysis-lens.md`](./references/analysis-lens.md)
- [`references/decision-rubric.md`](./references/decision-rubric.md)
- [`references/source-refresh-playbook.md`](./references/source-refresh-playbook.md)
- [`references/evidence-log-template.md`](./references/evidence-log-template.md)
- [`references/webex-context.md`](./references/webex-context.md)
- [`references/webex-packaging-and-gating.md`](./references/webex-packaging-and-gating.md)
- [`references/webex-right-to-win.md`](./references/webex-right-to-win.md)
- [`references/webex-win-loss-patterns.md`](./references/webex-win-loss-patterns.md)
- [`references/webex-meetings.md`](./references/webex-meetings.md)
- [`references/webex-messaging.md`](./references/webex-messaging.md)
- [`references/webex-calling.md`](./references/webex-calling.md)
- [`references/webex-contact-center.md`](./references/webex-contact-center.md)
- [`references/webex-admin-surfaces.md`](./references/webex-admin-surfaces.md)
- [`references/webex-devices-context.md`](./references/webex-devices-context.md)
- [`references/webex-agent-assist.md`](./references/webex-agent-assist.md)
- [`references/webex-supervisor-analytics.md`](./references/webex-supervisor-analytics.md)
- [`references/webex-self-service.md`](./references/webex-self-service.md)
- [`references/webex-ai-agent.md`](./references/webex-ai-agent.md)
- [`references/output-template-exec-brief.md`](./references/output-template-exec-brief.md)
- [`references/output-template-battlecard.md`](./references/output-template-battlecard.md)
- [`references/output-template-gap-analysis.md`](./references/output-template-gap-analysis.md)
- [`references/competitor-profiles/README.md`](./references/competitor-profiles/README.md)
- [`references/gartner-ccaas-notes.md`](./references/gartner-ccaas-notes.md)
- [`references/gartner-context.md`](./references/gartner-context.md)

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── competitor-profiles/
    │   ├── README.md
    │   ├── dialpad.md
    │   ├── five9.md
    │   ├── genesys.md
    │   ├── microsoft-teams.md
    │   ├── nice.md
    │   ├── ringcentral.md
    │   ├── salesforce.md
    │   └── zoom.md
    ├── analysis-lens.md
    ├── decision-rubric.md
    ├── evidence-log-template.md
    ├── gartner-ccaas-notes.md
    ├── gartner-context.md
    ├── output-template.md
    ├── output-template-battlecard.md
    ├── output-template-exec-brief.md
    ├── output-template-gap-analysis.md
    ├── source-map.md
    ├── source-refresh-playbook.md
    ├── source-rules.md
    ├── webex-admin-surfaces.md
    ├── webex-agent-assist.md
    ├── webex-ai-agent.md
    ├── webex-calling.md
    ├── webex-contact-center.md
    ├── webex-context.md
    ├── webex-devices-context.md
    ├── webex-meetings.md
    ├── webex-messaging.md
    ├── webex-packaging-and-gating.md
    ├── webex-right-to-win.md
    ├── webex-self-service.md
    ├── webex-supervisor-analytics.md
    └── webex-win-loss-patterns.md
```

## Installation Notes

### Codex

Place this repository's contents in a skill folder named `competitor-analysis-skill` under your Codex skills directory so Codex can discover it.

### Claude

Use the repository as the source for a custom skill and keep the core logic from `SKILL.md` intact. The main workflow is assistant-neutral and does not depend on Codex-specific tooling.

## Design Intent

This skill is meant to sharpen product judgment, not replace it. A PM should still own the final synthesis and decision. The skill is most useful when it reduces one dimension of ambiguity cleanly, so the final product thinking is grounded rather than AI-polished but weak.
