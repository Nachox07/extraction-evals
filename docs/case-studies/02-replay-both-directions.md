# What a stricter date rule stopped doing

**One split disappeared, none appeared and three changed.** Looking only
at the new list of split posts would hide the lost case. Comparing the two
lists by post alone would still miss the three changes to the sessions.

## The replay

“Act Y, Sat 17:00 and Sun 12:00” describes two sessions. A single card
with one start time leaves one out. The rule tries to give each date its
own card when the text lists several dates for the same act.

From 19 October through 16 November 2026, the log held 8,284 analyses.
Only 1,595 had a nonempty caption. The replay took 3,128 event records
with model output, excluding recurring events and posts already split
into child cards. It used the caption and generated summary when available.
**27 of the final 30 splits had no caption.**

| Rule | Would split | New time slot, no warning | Suspicious | No new slot |
|---|---|---|---|---|
| Earlier | 31 | 26 | 4 | 1 |
| Revised | 30 | 29 | 0 | 1 |

The screen flags two times on one day or more weekdays than dates. For
the other cases it checks whether the proposed times add a slot at the
venue. A warning is a reason to look closer. Zero warnings cannot tell
us how many splits were right.

The November notes describe three cases where a time carried over to a
different day and one incomplete programme. For example, a rule might
invent Sunday at 17:00 by copying Saturday's time. Ticket sales and
copying one act onto another act's date are separate test scenarios.

## Compare the sessions too

The original replay script listed lost and gained splits. Comparing the
sessions themselves in a separate replay shows the third category.

| Change | Definition | Records |
|---|---|---|
| Lost | Only the earlier rule splits | 1 |
| Gained | Only the revised rule splits | 0 |
| Changed | Both split, but the session sets differ | 3 |

That leaves 27 unchanged splits. A repeated show can appear in several
records, so these counts do not measure distinct shows. Neither version
can catch a date missing from both text inputs.

## A separate test of session cards

On 24 November, two model labellers agreed on 32 of 35 candidate rows.
After collapsing repeats there were 33 events, 31 resolved. The replay
could evaluate 22 rows covering 20 events. It missed seven sessions,
all in rows reconstructed from date ranges. Twelve times remained unknown.

The four rows with sessions recorded directly in observation mode passed.
That small subset cannot establish a full week's performance. The overall
test required zero missing sessions and failed. This test used different
inputs from the 3,128-record replay above.

## Try it on toy data

This example uses two simplified rules on invented captions. The production
rules and inputs stay private.

```bash
npm run replay -- examples/replay/captions.json
```

If `npm run replay` fails in a sandbox, run the script directly:

```bash
node --import tsx scripts/replay.ts examples/replay/captions.json
```

Each toy rule splits five of the eight captions. The newer rule loses the
clock-emoji case and gains a “21h” time the older rule missed. No shared
split changes. Both rules still split the ticket-sale and two-act examples
incorrectly. A comparison between versions misses mistakes they share.

See [the replay code](../../src/replay.ts) and
[its tests](../../src/__tests__/replay.test.ts).

## Verified vs not verified

**Verified (12 December 2026).** Replaying the two rule versions on stored
text reproduced the 31 and 30 splits and the three types of change. Code
review found regression tests for clock symbols and ticket sales. The public
example demonstrates the comparison on eight invented captions.

**Not verified.** The screen supplies no independent correctness labels.
I cannot establish exhaustive human review, when a switch changed or what
visitors saw. I would inspect lost, gained and changed sessions against
their sources before relying on the revised rule.
