# What happens after a model reads a poster?

[The extraction report](../../REPORT.md) covers the model's first decision.
These October and November 2026 studies follow an event through three later decisions.
The examples use invented names. The counts come from private records and
study summaries. Each page explains what could be checked on 12 December
and what remains uncertain.

| Question | Finding |
|---|---|
| [Who gets the credit?](01-host-attribution.md) | The reported gain fell from 15.2 percentage points on development cards to three net correct credits in 120 cards (+2.5 points). Four thresholds failed. Independent reproduction and visible rollout remain unverified. |
| [Which dates get a card?](02-replay-both-directions.md) | Of 8,284 analyses, 3,128 qualified. Replaying captions and summaries found one lost split, none gained and three changed. The screen flagged no suspicious splits after the change. |
| [Which cards describe the same plan?](03-duplicate-detection.md) | We labelled 1,865 pairs and weighted the remainder sample. Both partitions share cards. Of 40 sampled exclusions, 27 had different place keys. Fixing a list limit added $0.006 to the benchmark cost. |

The pipeline has switches for these changes. An offline score alone cannot
establish when a switch changed or what visitors saw.

[Proposed study](whats-next.md) — replay past coding mistakes to see whether
a fix changes agent behaviour.
