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
- return a concise decision brief instead of a generic long-form market report

## Default Output

The default deliverable is a compact decision brief with:

- question being evaluated
- scope and competitors reviewed
- key evidence with dates
- convergence and table stakes
- notable divergence
- implications for Cisco
- open questions and confidence

See [`references/output-template.md`](./references/output-template.md).

## How To Use

Use the skill when you want help with prompts like:

- "Analyze how competitors handle AI-assisted meeting summaries for enterprise buyers."
- "Compare our idea to the market and tell me what looks table stakes versus differentiated."
- "Use $competitor-analysis-skill with these internal notes and competitor names to create a concise decision brief."

The skill works best when the prompt includes:

- the specific product problem or workflow
- target user, segment, or buyer when known
- named competitors, if you already have a set in mind
- any internal battlecards, notes, decks, or hypotheses you want considered

## Research Rules

The skill is intentionally opinionated about evidence quality:

- prefer primary sources first
- include concrete dates when recency matters
- separate facts from inference
- do not imply hidden internal access
- call out missing evidence instead of guessing

See:

- [`references/source-rules.md`](./references/source-rules.md)
- [`references/analysis-lens.md`](./references/analysis-lens.md)

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-lens.md
    ├── output-template.md
    └── source-rules.md
```

## Installation Notes

### Codex

Place this repository's contents in a skill folder named `competitor-analysis-skill` under your Codex skills directory so Codex can discover it.

### Claude

Use the repository as the source for a custom skill and keep the core logic from `SKILL.md` intact. The main workflow is assistant-neutral and does not depend on Codex-specific tooling.

## Design Intent

This skill is meant to sharpen product judgment, not replace it. A PM should still own the final synthesis and decision. The skill is most useful when it reduces one dimension of ambiguity cleanly, so the final product thinking is grounded rather than AI-polished but weak.
