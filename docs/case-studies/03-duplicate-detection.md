# Duplicate detection and the eight-card limit

**The stricter rule cut estimated wrong merges from 18 to two but left
18 more duplicates.** Both versions scored about 96% overall. The choice
depends on how much it hurts to hide a real event versus showing one twice.

Imagine that Venue A and Band X both announce Friday's concert. Those cards
should merge. If the venue hosts two different acts that night, merging the
cards could hide one gig.

## How 1,865 labels became a weighted estimate

The first measurement used a database snapshot from 16 October 2026
and a separate pool of model extractions from 3–12 October. Cards qualified if they shared a city and day
or came from the same account within three days. It excluded pairs of cards
split from the same programme.

| Candidate group | Pairs | Labelled |
|---|---:|---:|
| A rule matched | 970 | 970 |
| Shared identifying word, place or account | 775 | 775 |
| Remainder, sampled at random | 2,209 | 120 |
| Total | 3,954 | 1,865 |

One model read the listing text without seeing the rule decisions. A second
model checked 478 pairs, including 100 random agreements with the rules.
I settled the 19 disputes between labellers. The labels were 822 same,
957 different and 86 unsure. I excluded the unsure pairs from scoring.

Each sampled pair from the remainder represents 2,209/120 pairs. The other
pairs have weight one. None of the 120 was labelled “same”, so weighting
changes only the “different” count among the scored pairs.

| Source | Same | Different | Weighted same | Weighted different |
|---|---:|---:|---:|---:|
| Database | 718 | 841 | 718 | 2,791 |
| Extraction pool | 104 | 116 | 104 | 255 |

The 1,779 scored pairs represent an estimated 3,868 pairs after weighting
and rounding. All error counts below use that weighting. Several pairs can
refer to one concert, so a count of misses cannot tell us how many concerts
appeared twice.

## Which mistake gets through?

| Source | Old wrong merges | Strict wrong merges | Old misses | Strict misses |
|---|---:|---:|---:|---:|
| Database | 18 | 2 | 126 | 129 |
| Extraction pool | 0 | 0 | 16 | 31 |
| Combined | 18 | 2 | 142 | 160 |

The November web switch for the stricter rule defaulted to off. The
extraction pool accounts for 15 of the 18 extra misses.

I also checked two partitions made by hashing only the first card's
account in each pair. Counting both sides reveals 26 accounts and 73 cards
in both database partitions. The pool partitions share six accounts and
13 cards. Full-set results also informed tuning. These partitions can
diagnose problems but cannot provide an independent test.

For example, in the odd database partition, wrong merges fell from 17 to
two and misses fell from 70 to 43. The direction of the miss count reverses
on the full database. To test generalisation I would freeze the rule in
an earlier window and keep linked cards together across the split.

## When the benchmark hid duplicates

I tried two ways of asking a model for help. One compared pairs. The
other grouped cards by venue and day and asked the model to find matches
within each list. The first benchmark cut lists into chunks of eight cards.
When two copies of a concert fell in different chunks, the model never
saw them together.

Raising the limit to 25 let all 142 groups fit. The list judge recovered
74 of the 124 labelled duplicates separated by the old limit. The earlier
run cost $0.058. The corrected run added $0.006 for 14 calls with 270
cache hits, bringing the two runs to $0.064.

Database pairs (718 duplicates):

| Rule | Wrong merges | Missed duplicates |
|---|---|---|
| Stricter rule | 2 | 129 |
| + pairwise judge | 2 | 90 |
| + venue-day list judge | 2 | 94 |
| List judge alone | 0 | 309 |

Extraction pool (104 duplicates):

| Rule | Wrong merges | Missed duplicates |
|---|---|---|
| Stricter rule | 0 | 31 |
| + pairwise judge | 0 | 25 |
| + venue-day list judge | 0 | 28 |
| List judge alone | 0 | 50 |

The pairwise combination missed 90 database pairs and the list
combination missed 94. In the odd database partition the order reversed,
with 42 and 40 misses respectively and two wrong merges each. One run per
judge gives no estimate of run-to-run variation or evidence of equivalence.

## What place matching misses

Of the 822 pairs labelled “same”, 624 shared a place key and day. The
remaining 198 (24.1%) shared a day but had different place keys. A matcher
that requires the same place key misses them. Account or headline rules
can still find many.

The original grouping excluded 322 pairs in total, including the 124
separated only by the limit. A seeded sample of **40 from those 322**
included 13 such cases. That left 27 examples with different place keys.

| Explanation | Observed in 27 | Rough estimate across 198 |
|---|---:|---:|
| Same venue written differently | 13 | 95 |
| Promoter or relay versus venue | 12 | 88 |
| Apparent label error | 2 | 15 |

Several examples came from the same events. I would use these estimates
to choose what to try next, without treating them as precise counts.

## What normalising venue names bought

A separate 17 November benchmark made 79 of the 198 pairs comparable by
place. The strict rule alone moved from 129 to 128 database misses, with
no change on the odd partition. Most newly comparable pairs already had
other matching signals. Just six became new candidates for the pairwise
judge, which merged three correctly and made no new wrong merges.

That run kept the strict rule's original key and changed eligibility for the
judge. Database misses fell from 88 to 85, including 42 to 39 on the odd
partition. The 148 calls cost about $0.26. Compare 85 with 88 here, since
the earlier 90 and 94 came from a different comparison.

## Verified vs not verified

**Verified (12 December 2026).** The label records and October and November
benchmarks support the raw sample, weighting, shared cards, list limit,
recorded costs and the separate venue-name comparison.

**Not verified.** No independent sign-off on the corrected judge run,
repeat-run spread or estimate of what visitors saw. I would test the
stricter rule and judge on later, separately labelled cards before choosing
between the judges.
