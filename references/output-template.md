# Output Template

Use this as the default deliverable unless the user asks for a different format.

If the user wants a different shape, use one of these instead:

- `output-template-exec-brief.md`
- `output-template-battlecard.md`
- `output-template-gap-analysis.md`

If the analysis needs a working research appendix, use `evidence-log-template.md` as a support artifact rather than stuffing the final answer with citations.

## Decision brief

### Question being evaluated

State the product problem or workflow being compared in one or two sentences.

### Scope

- Target segment:
- Geography or market:
- Competitors reviewed:
- Internal artifacts used:

### Current Webex baseline

Use this section when Cisco or Webex is in scope.

- Workload in scope:
- Primary Webex reference file used:
- Packaging or gating signal:
- What Webex appears to support today:
- Important gating or limitations:
- Sources and dates used:

### Analyst framing used

Use this section only when the user supplied Gartner or other analyst material.

- Report or artifact:
- Relevant market framing:
- How it changed the analysis:

### Key evidence

Summarize the most decision-relevant observations with dates. Prefer 4-8 bullets.

### Primary sources checked

List only the most important sources the brief depends on.

### Rubric snapshot

Use this section only when a scored comparison genuinely helps.

- Dimensions used:
- Which vendor appears strongest overall:
- Where Webex is strongest:
- Where Webex appears behind:
- Confidence in the scoring:

### Convergence and table stakes

Explain what multiple competitors appear to do consistently and why that likely represents market expectation.

### Notable divergence

Explain where competitors differ and whether those differences seem strategic, segment-specific, or execution-related.

### Implications for Cisco or Webex

Translate the market pattern into concrete product implications:

- What Cisco likely needs to be credible
- What may be optional
- Where Cisco may have leverage or differentiation room

### Cisco right to win

Use this section when Cisco or Webex is in scope and the answer depends on more than feature parity.

- Most relevant leverage pillar:
- Why it matters in this buying motion:
- Why it looks credible today:

### Open questions and confidence

- Missing evidence:
- Confidence level:
- What would change the recommendation:

## Compact comparison table

Include only when it helps the reader scan quickly.

| Competitor | What is visible today | Signal for PM judgment |
| --- | --- | --- |
| Webex | Baseline workflow, constraints, or strengths | Baseline, gap, or leverage |
| Competitor A | Feature/workflow/packaging summary | Table stake, differentiator, or unclear |
| Competitor B | Feature/workflow/packaging summary | Table stake, differentiator, or unclear |

## Concise example

Question being evaluated: How enterprise collaboration vendors handle AI meeting recap workflows for IT-managed deployments.

Current Webex baseline:
- Workload in scope: Meetings
- Primary Webex reference file used: `references/webex-meetings.md`
- Packaging or gating signal: Baseline collaboration capability with admin and recording-transcript gating, rather than a clearly separate add-on in the public docs reviewed.
- What Webex appears to support today: AI-generated meeting summaries for recorded meetings on the Webex Suite meeting platform.
- Important gating or limitations: Admin enablement in Control Hub, recording dependency, transcript prerequisite, and English-language limitations.
- Sources and dates used: Webex Help Center pages checked April 11, 2026.

Convergence and table stakes: Multiple vendors now offer automated recap generation, action-item extraction, and sharable summaries directly in the post-meeting flow. This suggests recap creation itself is nearing table stakes for enterprise collaboration buyers rather than a durable differentiator.

Implications for Cisco or Webex: Cisco likely needs credible recap, action, and sharing workflows as a baseline. The differentiation space appears less about summary existence and more about trust, governance, downstream workflow integration, and admin control.

Cisco right to win: For IT-managed deployments, Cisco's most credible leverage is enterprise administration and governance through Control Hub rather than recap novelty alone.
