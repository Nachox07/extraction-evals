# Report: measuring a prompt change on a production extraction pipeline

**Did not replicate.** I wrote a narrower prompt after inspecting errors on
400 development images. False alarms fell from 8 to 5. The entire gain came
from the hard slice. On 331 later observations, the two prompts tied 1–1. The tie held
on the 325 distinct images left after excluding exact development matches.

## Summary

- **Decision.** I shipped `narrower` on 13 October 2026. It had one publish
  miss against the baseline's two. I rejected `broader` with five misses.
  These choices fit the [written rule](docs/hit-rule.md). Its earliest
  record dates to 15 October. I can't establish that I fixed the rule
  before scoring.
- **Voting.** Two runs per item. A tie counts as "not an event".
- **Key review.** On the later sample the owner changed nine of 15 flagged
  verdicts. That moved the shipped prompt's publish misses from eight to two.
  The comparison prompt missed three.
- **Galleries.** On 121 reused posts, adding slides cut publish misses
  from four to zero with one false alarm in each arm.
- **November.** Two external models challenged the method. I revised the
  labels and scoring. [The later comparison](#november-model-comparison)
  reports run-to-run variation and why I kept Sonnet.

```mermaid
flowchart TD
    A[795 images, 3-12 Oct] --> B[300 random + 100 hard]
    B --> C[Answer key: reference model x2,<br/>26 flagged items to the owner,<br/>second vendor, blind audit of 20]
    B --> D[Production model x2<br/>with 3 prompts]
    C --> E{Pooled counts:<br/>misses and false alarms}
    D --> E
    E --> F[Final scores on development data]
    S[narrower ships, 13 Oct] --> G[331 later observations, 14-15 Oct]
    G --> H[Key: reference model x2,<br/>owner reviews 15 flags,<br/>no blind audit]
    G --> I[Production model x2,<br/>narrower and without-narrower]
    H --> J[False alarms 1 vs 1:<br/>gain does not replicate]
    I --> J
```

## The system (October study)

[Tardeo](https://tardeo.ai) uses a vision model to read public venue posts
for its agenda and city Telegram channels. For each image the model decides
whether it announces a plan and extracts the dates. Code checks for expired
events. The study measures those decisions before delivery.

## The data (October study)

The private runs used public venue posts, not in this repo.

- 400 images seen between 3 and 12 October 2026, from 70 source accounts in four cities.
- 300 drawn at random from the 795 usable images of that window: a sample of
  what the pipeline saw in those ten days and nothing wider.
  Then 100 "hard" items from the rest: quotas for hard categories chosen from
  earlier errors, filled up with items where models disagreed.
- 91 of the 400 are events under the key. That is the denominator for misses. Images are scored independently, and a venue often posts
  the same plan more than once, so the number of distinct events is somewhat lower and
  was not counted.

The random and hard sets are reported together below. They are also scored
apart, and the hard set is never used to make claims about production rates.

## The answer key

I used Claude Opus 5.5 at high effort as the reference model. It answered
every item twice and went through the same expiry check as the production
model. Both models come from the same vendor and can make the same mistake.

The owner completed review of 26 flags on 16 October, after the edit shipped. Triggers included inconsistent runs, model
disagreements, different days and policy ambiguity. Six flags were solely
about policy. The owner changed three verdicts in the first 20 and two in
the final six.

A second vendor's model (GPT-6 Astra, one run, $1.75) saw 56 distinct items.
Two of the 12 expired posters also belonged to the 26 flags. The remaining
20 were a random sample of agreements.

- On the 26 flags, Astra's binary verdict differed seven times from Opus,
  six times from the interim key and four times from the final key.
- On the expired posters, Astra agreed with the key on 11 of 12.
- On the 20 agreements, Astra matched the interim key on 19 and the final
  key on 18. The owner's separate review, recorded as blind, changed one
  interim label. A link alone gave too little information to publish.
  One change in 20 gives a wide 95% Wilson interval of 0.9% to 23.6%.
  The records do not independently establish what each reviewer saw.

## Results

I ran Claude Sonnet 5.5 at medium effort with three prompts.

The private baseline was the production prompt before this change.
`narrower` targeted false alarms in its results. `broader` also tested an
audience restriction. Each ran twice per image. The [hit rule](docs/hit-rule.md)
defines read and publish misses. The public scorer counts items that flip
between event and non-event before expiry. The original private tables
used the same decision after the expiry check.

| Prompt | Publish misses | Published false alarms | Caught by policy | Day right* | Flips before expiry | Flips after expiry |
|---|---|---|---|---|---|---|
| Baseline | 2 | 8 | 9 | 83 of 87 | 4 | 3 |
| `narrower` (shipped) | 1 | 5 | 9 | 86 of 89 | 1 | 2 |
| `broader` | 5 | 2 | 8 | 82 of 85 | 0 | 0 |

\* Out of the events found whose key has a day. The key leaves the day empty on
a few events with no single date (2 of those the baseline found, 1 each for the
others; 3 for both prompts on the later sample), so this column is a few
short of events found.

By slice, misses / false alarms:

| Prompt | Random (300, 51 events) | Hard (100, 40 events) |
|---|---|---|
| Baseline | 1 / 3 | 1 / 5 |
| `narrower` | 0 / 3 | 1 / 2 |
| `broader` | 2 / 0 | 3 / 2 |

`narrower` is no worse than the baseline on either slice. Its false-alarm gain is all
in the hard slice. On the random slice it has one miss fewer and the same false alarms.

Pooled counts can hide new errors, so item by item: `narrower` fixes 2 misses and 6
false alarms the baseline makes, and introduces 1 miss and 3 false alarms of its
own.

No run errored. On this set misses are the same at the read and publish levels
for every prompt: the publish rule never threw away a real event because of a
wrong end date. On the later sample it did, once (below).

## Read this first: the result is in-sample

The `narrower` change was written after reading the production model's errors
on these same 400 images. So the table shows that the change fixes the errors it was
written for, with fewer errors overall on this set. It does not show
how much it helps on new images. That is what the later sample below tests, and
on it the false-alarm gain does not replicate.

The rule compares misses, false alarms and potentially cost. Dates are
reported but do not gate a change: `narrower` gets 3 days wrong against the
baseline's 4, so it is no worse, but a prompt could pass the rule and still put
an event on the wrong night.

## What the numbers say

- **`narrower` was shipped.** It meets the acceptance rule on the pooled counts: no
  more misses than the baseline (1 against 2) and fewer false alarms (5 against 8).
- **`broader` was rejected**, although it has the fewest false alarms. It more than
  doubled the misses (5 against 2). One of its five is shared with the baseline.
  Four misses were new, including two children's shows.
- **Expiry matters.** Depending on the prompt, the expiry check removed
  eight or nine false positives. Opus had zero such cases. Looking only at
  the final scores would hide the contribution of the date check.

## Later check: the false-alarm gain does not replicate

The 14–15 October sample contained 331 observations and 327 distinct
images by SHA-256. Two matched the development set of 400, and four
matched the larger pool of 795. Each sample of 400 and 331 contained
70 source accounts, with only 43 in common. Keeping the first occurrence
of each image and removing matches to the 400 left 325. Both prompts
still raised one false alarm each, with two versus three publish misses.
This filter cannot identify different crops, slides or posts about the
same event.

The table uses all 331 observations, the same models and two runs each.
`without-narrower` removes the targeted edit from the shipped prompt.

| Prompt | Misses (read) | Misses (publish) | False alarms | Day right* |
|---|---|---|---|---|
| `narrower` (shipped) | 1 | 2 | 1 | 120 of 122 |
| `without-narrower` | 3 | 3 | 1 | 119 of 121 |

127 of the 331 are events under the key. The misses, item by item:

- Both prompts miss a new bar's opening day.
- A cinema promotion is a multi-image post whose first image prints no dates. The shipped
  prompt reads it as an event but guesses the publication day as its end, so the
  publish rule drops it. `without-narrower` rejects it outright. Both lose it.
- A third event only `without-narrower` misses.

Both prompts publish the same false alarm: a concert post with no date or time
on it. So at the publish level the prompts differ on one found event, and the shipped
prompt introduces no error of its own. The in-sample false-alarm drop (8 to 5)
does not appear: both have 1. Neither prompt flipped between runs here.

The owner reviewed 12 event disagreements, two day differences and one
split between Opus runs. He changed nine reference verdicts. Opus then
had three misses and six false alarms. The shipped prompt's publish misses
fell from eight to two solely because the key changed. No blind audit of
agreements checked for shared errors here.

On 16 October a comparison involving an unrelated schema description
produced one extra miss and one extra false alarm on the same 331 items.
One item also flipped between repeated runs. We cannot isolate the effect
of the wording from run-to-run variation.

## A second change: adding gallery slides

One shared miss above was a cinema promotion with dates missing from the
cover. I reused 121 posts from the later sample, including 28 galleries,
and compared the cover alone with the cover plus extra slides (70 additional
images, two runs per arm). With more evidence, the owner relabelled three
cover negatives as events. Both arms use that revised key.

| Reads | Misses (read) | Misses (publish) | False alarms | Day right |
|---|---|---|---|---|
| First image only | 3 | 4 | 1 | 20 of 20 |
| Cover plus extra slides | 0 | 0 | 1 | 24 of 24 |

Only galleries changed. The same false alarm remained. Four recoveries
give a two-sided exact paired p-value of 0.125. The gallery estimate was
$13.15 per 1,000 posts, roughly 65% above a mixed cover run at $7.97.
The input mixes differ. This replay reused the motivating example and
doesn't establish the lift or cost on a new feed sample.

## What the numbers do not support

- **A general gain.** The one-miss difference on the later sample is
  small compared with the development baseline's four raw flips and
  three flips after expiry. The two samples also share source accounts.
- **Production rates.** The 400 include a deliberately hard slice.
- **A model ranking.** An earlier ten-model pilot used 150 Story frames.
  It shared 87 exact images with the 400 and used Sonnet's own labels
  for 102 items. Opus checked the other 48.

## October costs and a separate caption comparison

I estimate about $70 for the main study. That includes roughly $34 for
the pool and development work, $25 for the later check, $1.75 for Astra
and $9 for the gallery comparison. These are estimates from run records.
I haven't reconciled them to an invoice.

On 28 October I compared two runs per arm over 489 posts with the same
code and covers. Adding captions raised list cost by 32%. The changes
below are percentage points with paired 95% bootstrap intervals over posts.

| Input | List cost per 1,000 posts | Event decision | Whole-post agreement |
|---|---|---:|---:|
| Cover | █████████ $9.12 | Reference | Reference |
| Cover + caption | ████████████ $12.08 | +9.2 [5.1, 13.3] | +14.7 [9.9, 19.5] |

The net gains averaged 45 event decisions and 72 whole posts per run.
Claude labelled 173 differing posts with candidate answers visible.
Agreements went unlabelled and 345 posts lacked a publication time.
Captions added roughly 70 true plans and 30 unwanted ones per run.
The comparison supported keeping captions, already in the code.

## Reproduce the method

The [README](README.md) shows how to score stored answers against a
synthetic key. The 20 posters keep the same IDs and key as the October
model run. The labels and layout changed afterwards. The optional paid
runner uses a stand-in prompt.

## November model comparison

The 10 November 2026 study drew 260 items from 27 October to 9 November.
It favoured hard cases and included captions and gallery images. No exact
cover matched the October development or later sets. Fourteen matched
another caption sample. Repeated plans and shared sources remain possible.

**The adversarial review.** Models from two other vendors examined the
method, scorer and key-building steps. They raised five issues. Here is
what changed and where uncertainty remains.

1. **The labellers saw the prompt under test.** The key was built by models that
   had been given the production prompt's rules, so the key repeated the prompt
   and agreement with it proved little. Labellers now get an independent rubric
   ([`docs/labelling-rubric.md`](docs/labelling-rubric.md)) built around one
   question: could a member of the public still attend this at the moment it was
   seen? The rubric still gives conflicting instructions on restricted
   groups, so some borderline labels remain uncertain.
2. **Labellers judged dates against different moments.** One judged "tonight"
   against the publication time, another against the moment of the scan. That
   split 13 of the 14 items disputed in the first key. One rubric now fixes the moment: relative
   words resolve against the publication time to find the calendar day, and
   attendability is judged at the moment the item was seen.
3. **Unanimous items with no readable date were thrown out** as disputes. They
   stay in the key now, with the day left empty and skipped when scoring days.
4. **Scorer bugs.** The private scorer used for the first November pass read
   timestamps with no offset in the machine's time zone, treated a date-only end
   as the start of that day instead of the end, and did not match weekday names
   across formats. The reported November results use revised scoring.
   Early versions of this public scorer also used local parsing and
   midnight for date-only ends. Tests now cover both fixes and weekday
   matching.
5. **Two runs were too few.** Each model now gets several runs (5 for the
   current model, 3 for a cheaper one). I report the range of error counts
   across runs and a paired exact McNemar test, not a single count.

**The key.** Three models from different vendors labelled 256 items
independently under the rubric. On four items a second Opus pass replaced
the third vendor after its quota ran out. The first key had 14 disputes.
The revision excluded ten disputed items and retained 250 items, including
136 positives. Eight accepted events had differing day labels. Two matching
days could establish the date. I have no record of a person resolving every
difference.

**Results (250 retained items).** Per-run ranges:

| Model | Misses | False alarms |
|---|---|---|
| Current model (Sonnet), 5 runs | 10 to 12 | 3 to 8 |
| Cheaper model (Haiku), 3 runs | 16 to 17 | 1 to 2 |

- The cheaper model missed more real plans in every run, and the ranges do not
  overlap. It also raised fewer false alarms.
- No detectable difference in total errors (misses plus false alarms): the two
  models differ on 9 against 10 items, p = 1.00. That does not show they are
  equal. On misses alone they differ on 4 against 9 items, p = 0.27.
- The run ranges show run-to-run noise only. The paired test works item by item,
  and it does not support a difference in misses. It compares majorities of 5 and
  3 runs while production makes one call, and the items are not fully independent
  (the same plan can appear more than once).
- Sonnet's combined errors ranged from 14 to 19, Haiku's from 17 to 19.
  Before expiry, 10/250 Sonnet items and 8/250 Haiku items flipped.
  After expiry the counts were 9/250 and 7/250 respectively. The
  [scorer](src/score.ts) reports raw flips, ranges and paired tests.

## Nightly comparison and decision

The nightly comparison is complete. For inputs dated 11–25 November,
replayed 12–26 November, the logs include 4,978 matched records (3,942
Stories and 1,036 posts). The models agreed on 4,614 and differed on 364.
Haiku was live for 661 post rows, so this wasn't solely a background test.
Disagreement alone cannot tell us which model was correct.

The plan required a one-sided 95% upper bound of at most 1.5 extra misses
or wrong nights per 100 true events separately by source, at least 300 true
events and no excess false alarms. I don't have the weighted labels needed
to reproduce those bounds. I kept Sonnet. It appears on all 4,752 analysis
records from 28 November to 11 December. Over that window 1,445 catalogue
IDs first appeared by UTC date. Estimated API cost was $27.10, with a
separate $17.11 list-price equivalent for subscription use. The IDs can include repeats
and do not establish delivery.

## Verified vs not verified

**Verified (12 December 2026).** A model-assisted review of stored answers
and keys reproduced the October counts, the 325-image sensitivity check and
the November run ranges. The owner reviewed flagged October items. November
used model labels and excluded ten disputes. I kept the narrower prompt
without claiming a repeatable false-alarm gain.

**Not verified.** I cannot establish a pre-scoring rule freeze, a fully
independent sample, universal human review or a production accuracy rate.
The public examples reproduce synthetic scoring only. The real inputs,
production prompt and private answers aren't included.
