# Hit rule

This is the current scoring rule. The first dated record of the acceptance
criterion is 15 October 2026, two days after the narrower edit shipped.
The record doesn't establish that the rule was fixed before scoring.

## Unit

In the October study, one image is one item. In the November study, one whole
post (cover, other images and caption) is one item. See `REPORT.md`.
The model gives one answer per item per run, "an event" or
"not an event", plus a start, an end and, for a standing weekly plan, the weekdays.

## Verdict per item

- A model may answer each item several times (runs).
- A run that errored is ignored when deciding the verdict. If every run errored,
  or there is no answer at all, the item is an **error**. Errors are their own
  column and stay in the item total. A failed answer can turn a miss into
  an error and lower the miss count. The paired test skips and counts pairs
  with either verdict in error. Unmatched items drop out. An item without a
  key entry disappears even from the scored total.
- Otherwise the verdict is the strict majority of the answered runs. A tie is
  "not an event", because publishing is the costly side.
- Items whose runs disagree count towards the flip rate. A flip count alone hides
  run-to-run spread: also report the per-run range of misses and false alarms.

## Two levels

Reading a poster and deciding whether to publish it are different jobs. The
second is policy, so the caller supplies it and it is scored apart.

- **Read level.** The model's answers as given, with no policy.
- **Publish level.** The same answers after the publish policy. The default
  policy drops an event whose end is strictly before the moment the item was seen.

The key is a publishability key: it answers "should this be published at the
moment it was seen?". So a poster of an event already over is "not an event" in
the key, at both levels.

| Outcome | Key | Read | Publish |
|---|---|---|---|
| found | event | event | event |
| miss | event | not an event | not an event |
| publish miss | event | event | dropped by the policy |
| false alarm | not an event | event | event |
| caught by policy | not an event | event | dropped by the policy |
| correct reject | not an event | not an event | not an event |

"Caught by policy" is an item the key says is not an event (usually a poster for
an event already over) that the model reads as an event with an end in the past. A model that reads it as an event and gives an
end before the seen time is stopped by the policy. It is neither a found event
nor a published false alarm, and it is reported on its own because it shows how
much work the policy is doing. The scorer does not check whether that past date
matches the poster; that needs a person looking at the image.

## Fields scored on a found event

Detection and dates are reported as separate numbers. A found event with the
wrong day still counts as found, and it shows up in the day number.

- **Day:** the day most of the event runs gave (a strict majority; a tie gives
  no day) must equal the key's day. No tolerance. Scored on every found event
  whose key has a day. A missing day counts as wrong, so leaving dates out cannot
  improve the number.
- **Weekdays:** the same majority, then the set must equal the key's set,
  ignoring case and order.
- **Not scored:** title, description, place, time of day, price. The first three
  are prose, where an exact-match rule would mostly measure wording. Time and price
  are often missing or written several ways on the poster, and were left out to
  keep the first version of the rule small.

## Out of scope

- **Posters that list several events.** One verdict per item (October: per image; November: per whole post). Splitting a
  programme into one plan per act is a different task with its own labels.
- **Duplicates.** Two images of the same event are scored independently.
- **Malformed answers.** An answer without a yes/no event field is an error, not
  a rejection. Two answers for the same item and run are rejected outright.
- **Time zones.** All times, the seen time included, are the venue's local
  wall-clock time with no offset, and are compared as written, the same on every
  machine. A date-only end means the end of that day.
- **Policy before the vote.** The publish policy is applied to each run, then the
  runs vote. A run whose end is already past votes "not an event". The flip rate
  in this repo counts disagreement on the raw event decision. The original
  private reports counted disagreement after expiry. REPORT.md gives both.
- **Ambiguous items.** The October key includes the owner's decisions on
  flagged items. The November comparison excludes ten disputed items.
  Agreement on the event decision allowed some differences on dates.

## Accepting a change

Before comparing, require a complete key for the comparison set, all
expected runs and an explicit error limit. Inspect individual answers too,
since successful runs can mask failed ones in the vote. These checks are
manual. The CLI does not enforce them.

I use two criteria on pooled counts for prompt changes.

1. Publish misses must not increase.
2. False alarms must fall, or cost must fall without increasing false alarms.

Report random and hard slices separately too, so differences are visible.

The rule compares counts. Passing it does not establish significance. For a comparison
between two models, `npm run score` also prints the per-run range of misses and
false alarms and a paired exact McNemar test on the majority answers.
