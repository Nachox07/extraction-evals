# Who gets credit when a venue shares someone else's event?

**Three more correct credits on 120 cards.** In the follow-up,
the rule reportedly fixed six credits and broke three. The apparent gain fell
from 15.2 percentage points on the development sample to 2.5 on the second
sample. Four evaluation thresholds failed. The evidence does not establish
whether visitors saw different credits.

## The problem

Venue A shares Band X's tour stop at Venue B. The poster names Venue B,
so the card can show the right place and still credit the wrong host.
By default the card credits the posting account, Venue A.

How can the pipeline recognise a relay without taking credit away from
a venue that really did organise the show?

## The design

Two checks decide whether to change the credit line. The place stays the same.

1. **A cheap rule per account.** The home rate is the share of an account's
   posts with a named place that name the account's own venue. An account with
   a home rate of at least 0.6, over at least 5 such posts, is a "home" account.
   A post from a home account that names a different place is a candidate relay.
   This step needs no model call.
2. **A small model per candidate.** The model reads the post and judges
   whether the account hosts the event or relays someone else's announcement.
3. **Both must agree.** The credit can change to “via Venue A”
   only when the rule flags it and the model confirms it.
4. **A roster mark for institutions.** Some accounts, such as a town hall or a
   cultural centre, run events in many places that are all theirs. They can be
   marked in the roster so the rule leaves their credits alone.

```mermaid
flowchart LR
    P[Post names a place] --> H{Home account?<br/>home rate >= 0.6<br/>over >= 5 posts}
    H -->|no| K[Card unchanged]
    H -->|yes| D{Place is not<br/>the account's venue?}
    D -->|no| K
    D -->|yes| I{Institution<br/>in roster?}
    I -->|yes| K
    I -->|no| M{Small model:<br/>relay?}
    M -->|no| K
    M -->|yes| R[Propose credit<br/>'via' the account]
```

## The development sample

The original study reports that two model labellers, Claude and Codex,
agreed on 162 of 200 cards (81%). The study excluded the 38 disagreements.
Of the agreed cases, 99 named a place other than the posting account's own
venue. The table scores those 99 against the agreed labels.

| Variant | Right | Change | Wrong reassignments | Relay recall |
|---|---|---|---|---|
| Credit the posting account | 73.7% | — | 0 | 0/26 |
| Rule alone | 68.7% | −5.1 pts | 26 | — |
| Rule + model | 83.8% | +10.1 pts | 8 | 18/26 |
| Rule + model, institutions excluded | 88.9% | +15.2 pts | 3 | 18/26 |

"Relay recall" is how many of the 26 labelled relays the variant
caught. "Wrong reassignments" are cards that were right and became wrong.

The rule alone moved 26 correct credits. The model cut that to eight.
Excluding institutions brought it down to three. Even then, three of the
21 reassignments were wrong (14.3%).

A model review pointed out that I chose the institution exception after reading
errors on these cards. That makes the last row a development result.
Excluding disagreements also leaves the harder cases out of the score.

## What the follow-up reported

The study describes a 30-day sample of 148 cards from 286 eligible cases,
plus two test examples and 40 controls. It took all 24 cards from split posts,
all 28 from fixed venues and 96 of 234 from accounts with a low home rate.
That mix can affect the comparison with the first sample.

The two labellers reportedly agreed on 164 of 190 cards overall and 122 of
148 sampled cards. Two of the 122 agreements were “unsure”, leaving 120
scored cards. I could check the arithmetic from the summary. I could not
reconstruct the selection or labels from individual records.

| Method | Correct credits | 95% Wilson interval |
|---|---|---|
| Credit the posting account | 106/120 (88.3%) | 81.4–92.9% |
| Rule and model with institution exception | 109/120 (90.8%) | 84.3–94.8% |

The reported paired 95% interval for the difference spans −2.5 to +7.5
percentage points. That leaves room for harm as well as improvement.
Even taking the counts at face value, the result falls short on four checks.

| Check | Reported | Required |
|---|---|---|
| Wrong moves | 3/120 (2.5%) | At most 2% |
| Relays caught | 6/14 (42.9%) | At least 80% |
| Labeller agreement | 164/190 (86.3%) | At least 90% |
| Labelled relays | 14 | At least 20 |

## What a model call tells us

Evaluation and serving code share an input builder. Cards split from one
post can use the parent caption. The default limits are ten model attempts a
day and a 60-second build budget for these checks. A cached answer can still
apply after a limit is reached. Changed inputs or versions, expiry and
failures can lead to another attempt.

The usage log shows calls from 17 November. The same calls can happen when
the system only records proposed changes and when it changes the credit.
Calls alone cannot tell us which mode ran.

## Verified vs not verified

**Verified (12 December 2026).** The November design record supports the
baseline, rule-only and final scores on the 99 cards. Code review confirms
the credit checks, shared input path and evaluation thresholds. The reported
follow-up counts imply a net gain of three.

**Not verified.** No independent reproduction of the 120-card result,
including the exclusions, a freeze before scoring, the paired interval or
the costs. The available evidence also leaves the test examples, seven
days of observation without changing credits and visible rollout unconfirmed.
I would require a reproducible sample that meets the thresholds before
recommending automatic credit changes.
