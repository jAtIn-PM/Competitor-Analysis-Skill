# Source Rules

Use this file to keep the analysis evidence-led and honest about what is known.

## Evidence hierarchy

Prefer sources in this order:

1. Official product pages, product documentation, pricing pages, release notes, and company announcements.
2. Official demos, recorded events, and first-party videos that show product behavior.
3. Reputable analyst research used to frame the market, vendor set, or buying criteria.
4. User reviews, forum discussions, or sales anecdotes used only as weak signals unless corroborated elsewhere.

## Cisco and Webex anchor

- If Cisco or Webex is part of the question, establish the current Webex baseline with official Webex sources before comparing competitors.
- Start with `source-map.md` so the analysis uses concrete URLs rather than only summarized context.
- Use `webex-packaging-and-gating.md` when the decision depends on whether a feature is default-on, admin-enabled, recording-dependent, device-limited, or tied to an add-on.
- Prefer `help.webex.com` for workflow details, admin behavior, dependencies, and limitations.
- Prefer `webex.com` for packaging, product family, positioning, and solution-level claims.
- Prefer Webex trust and transparency materials for AI governance, privacy, and safety claims.
- Separate "available today," "admin-enabled," "SKU-gated," and "coming soon." These are materially different signals.

## Internal material

- Treat battlecards, notes, decks, and internal writeups as high-value context, but not as automatically current.
- Use internal material to sharpen what to look for and to surface hypotheses.
- If internal material conflicts with current public evidence, say so explicitly.
- Never imply access to internal systems or hidden repositories that were not provided in the thread.

## Recency rules

- Competitive information changes quickly. Include concrete dates for any public claim that depends on current packaging, pricing, feature availability, or positioning.
- Prefer the most current source available.
- When using an older source because nothing newer exists, say that directly.
- Read `source-refresh-playbook.md` when pricing, packaging, AI availability, or a fast-moving battleground could materially change the recommendation.
- When a source map entry becomes stale, update it after the live analysis rather than silently relying on it.

## Analyst material

- Gartner and similar analyst reports are useful for market definitions, vendor sets, buying criteria, and strategic caution signals.
- Treat analyst reports as interpretive input, not as proof of current product behavior.
- If the user supplied a Gartner artifact, name the report and date it, then summarize the relevant implication in your own words.
- Do not reproduce long proprietary passages, tables, or quadrant contents.
- When analyst framing conflicts with current product documentation, say so explicitly and prioritize current first-party evidence for feature truth.

## Sourcing discipline

- Keep a clear line between observed facts and inferred conclusions.
- Use multiple sources only when they materially improve confidence.
- Use `evidence-log-template.md` when the analysis spans several vendors or when pricing and gating create many high-impact claims.
- Do not overload the output with citations. Surface the most decision-relevant evidence.
- When evidence is weak, say "evidence is limited" instead of filling gaps with generic market assumptions.

## What good evidence looks like

- A product page that shows how the workflow is framed.
- A pricing page that reveals packaging and segmentation.
- A release note or announcement that dates feature availability.
- A demo or screenshot that confirms actual UX shape.
- A help center article that clarifies what is self-serve versus admin-configured.
- A maintained source map that points to the exact pages the model should recheck.
- An analyst report that explains category boundaries or evaluation criteria, as long as product behavior is still validated elsewhere.

## What weak evidence looks like

- Generic SEO listicles.
- Undated summaries with no links to primary sources.
- Old screenshots without provenance.
- Unsupported claims copied from internal notes into the final answer as if verified.
