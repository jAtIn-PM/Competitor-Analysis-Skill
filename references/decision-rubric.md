# Decision Rubric

Use this file when the user wants a more explicit judgment framework than a narrative brief alone.

The goal is not to turn product strategy into fake precision. The goal is to make tradeoffs explicit, comparable, and repeatable across vendors.

## When to use this rubric

- When comparing two or more vendors on the same workflow.
- When the PM needs a clearer view of who is ahead, behind, or merely different.
- When the recommendation depends on more than one dimension, such as workflow depth, enterprise fit, packaging, and Cisco leverage.
- When you want to avoid a vague conclusion like "vendor A seems better overall."

## Scoring scale

Use a 1-5 scale for each dimension:

- `1` = weak, unclear, or materially behind
- `2` = partial or inconsistent
- `3` = credible and competitive
- `4` = strong
- `5` = standout or category-leading based on current evidence

If evidence is thin, score conservatively and say so.

## Recommended dimensions

These weights are defaults, not a law. Change them only when the buyer or battleground clearly demands it.

| Dimension | Weight | What to look for |
| --- | --- | --- |
| Workflow fit and completeness | 20 | Does the vendor solve the real job end-to-end or only one step? |
| Enterprise controls and governance | 15 | Admin controls, auditability, rollout scope, policy, trust, and deployment discipline |
| Deployment and adoption friction | 15 | Setup burden, dependencies, training cost, recording or transcript prerequisites, device constraints, services need |
| Packaging and commercial signal | 10 | Base product vs add-on, bundling strategy, monetization intent, and target-segment signal |
| Productization and AI maturity | 15 | How integrated, reliable, and operationalized the workflow appears today |
| Cisco or Webex right to win | 15 | Use `webex-right-to-win.md` to ground where Cisco has leverage because of Control Hub, devices, telephony, governance, suite integration, or CX depth |
| Evidence confidence | 10 | How well the score is supported by current primary evidence, ideally captured in `evidence-log-template.md` for larger comparisons |

Total default weight: `100`

## How to use the rubric

1. Score Webex first so the baseline is explicit.
2. Score each competitor against the same exact workflow, buyer, and deployment context.
3. Keep one short explanation per score. Do not leave naked numbers.
4. Separate observed evidence from inference when justifying a score.
5. Use `evidence-log-template.md` when the comparison spans several vendors or when the confidence dimension will be contested.
6. Use `webex-right-to-win.md` when scoring Cisco leverage so the judgment is tied to current product reality rather than generic platform language.
7. If the vendor is strong only because the scope is narrower, say that.
8. If the vendor is weaker on workflow but stronger on packaging or rollout, preserve that tradeoff instead of flattening it.

## Output format

Use this table when it adds clarity:

| Vendor | Workflow fit | Enterprise controls | Deployment friction | Packaging signal | AI maturity | Cisco right to win | Confidence | Takeaway |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Webex |  |  |  |  |  |  |  |  |
| Competitor A |  |  |  |  |  |  |  |  |
| Competitor B |  |  |  |  |  |  |  |  |

You can also summarize the weighted result in plain language instead of showing exact math if the numeric output risks false precision.

## Guardrails

- Do not use the rubric when the request is too underspecified to score fairly.
- Do not pretend all dimensions matter equally if the buyer context says otherwise.
- Do not let a weighted total override a decisive strategic fact.
- Do not hide uncertainty behind decimals. Whole numbers are enough.
