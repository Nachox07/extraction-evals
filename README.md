# extraction-evals

**Did not replicate.** A prompt edit cut false alarms from 8 to 5 on the
400 images I used to develop it. On 331 later observations the two prompts
tied 1–1. Removing exact repeats and development matches left 325 images
and the same tie. [The report](REPORT.md) explains why reviewing just 15
flagged items also changed the shipped prompt's publish misses from 8 to 2.

[Tardeo](https://tardeo.ai) helps people find plans in Málaga, Sevilla,
Fuengirola and Marbella. A vision model reads posts and code checks whether
the events have already ended. From 28 November to 11 December 2026 the logs
show 4,752 Sonnet analyses and 1,445 catalogue IDs first seen by UTC date.
IDs can repeat the same event. Estimated API spend was $27.10. Subscription
usage had a separate $17.11 list-price equivalent.

## Case studies: after the extraction step

The [three studies](docs/case-studies/index.md) follow a plan from host
credit to date splitting and duplicate detection. A reported net gain of
three correct credits in 120 still missed four thresholds. Replaying 3,128
eligible analyses found one lost split, none gained and three changed.
For duplicates, 1,865 labelled pairs supported weighted estimates, with
cards shared across the two diagnostic partitions.

## When a prompt change is proposed

My [written rule](docs/hit-rule.md) compares both prompts on the same
items. Pool the results and require no increase in publish misses, plus
fewer false alarms or a lower cost with no more false alarms. I make the
decision. The October edit shipped on 13 October, before the first dated
record of that rule on 15 October. I can't establish when I settled on it.
The workflow now calls for a held-out check. Even a change to an unrelated
schema description coincided with two changed answers in a replay.

## How an image is scored (October study)

```mermaid
flowchart LR
    I[Image] --> R1[Run 1]
    I --> R2[Run 2]
    R1 --> P1[Publish policy:<br/>drop events already over]
    R2 --> P2[Publish policy]
    P1 --> V{Strict majority<br/>tie = not an event<br/>all errored = error}
    P2 --> V
    V --> K{Compare with the key}
    K --> F[found]
    K --> M[miss / publish miss]
    K --> FA[false alarm]
    K --> PC[caught by policy]
    K --> E[error, stays in<br/>the denominator]
```

A flip means runs disagree on whether an item is an event. The public
scorer counts flips **before expiry**. The private tables originally counted
them **after expiry**. In November Sonnet flipped on 10/250 before and 9/250
after. Across five runs it missed 10–12 events and raised 3–8 false alarms.

The scorer separates misses from false alarms and shows what the expiry
check caught. Failed items count toward the total but can hide misses.
Items without a key drop out entirely. The paired exact McNemar test skips
pairs with an error on either side. Before comparing, check that every item
has a key and every expected run is present, and set a limit on errors.

## Run it

```bash
npm install
npm test                                   # scorer tests
npm run score -- examples/synthetic        # scores every answers-*.json there;
                                           # with 2+ files also prints ranges and paired p
```

`prompts/extract-v1.md` is a short stand-in written for this repo. It asks for
the same decision production makes (event or not, start, end, weekdays) but it
is not the production prompt, which also writes the post text and is not
published. The prompt comparisons in `REPORT.md` used private runs.

`examples/synthetic/answers-fixture.json` is written by hand to show every
outcome. It is not a model's output. To run a paid comparison, set
`ANTHROPIC_API_KEY` in your environment and choose a new label each time.
Reusing a label overwrites its answers file.

```bash
npm run run-model -- examples/synthetic claude-sonnet-5-5 --runs 2 --label trial-1
npm run score -- examples/synthetic
```

`npm run posters` renders 20 posters from `examples/synthetic/posters.json`.
The stored Sonnet answers date from 16 October 2026, before the poster
labels and layout changed. The item IDs and key stayed the same. Those
answers score zero misses and zero false alarms. No new model run tested
the revised artwork.

## What the tests lock

The scorer tests in `src/__tests__/score.test.ts` cover failed items,
strict majorities, ties, expiry before voting and raw flips. They also
cover date-only ends, time zones, weekday formats and the distinction
between a read miss and a publish miss. Paired tests check exact McNemar
values, per-run ranges and how many pairs drop out due to errors.

The scoring rules live in `src/score.ts`. The command-line interface
in `src/cli.ts` reads files and prints results. `scripts/run-model.ts`
runs a Claude model with `prompts/extract-v1.md`.

## Author

Nacho González-Garilleti. MIT licence.

## Verified vs not verified

**Verified (12 December 2026).** A model-assisted review of stored results
reproduced the October tie and the November per-run ranges. The owner
reviewed flagged October items. November used model labels and excluded
ten disputed items. I kept Sonnet.

**Not verified.** This does not establish a general prompt improvement or
a production error rate. The public files let you rerun synthetic scoring.
The production prompt, real posts and private labels stay private.
