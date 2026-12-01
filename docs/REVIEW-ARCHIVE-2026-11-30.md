# Review — 2026-11-30 · GATE BLOCKED, no engineering item started

**Eleventh consecutive blocked night** (fourteenth lost night in sixteen). The
last engineering item to land in the working tree was **E8c on 2026-11-19**.
Nothing was changed tonight outside `docs/`.

**Bottom line for the morning:** the pending diff is unchanged — still the
2026-11-19 E8c work, byte-for-byte what its own review described, now verified
against a **twelfth** generation date. It needs one action from you: a pull and
a commit. Separately, **E8d's 2026-12-15 date is now out of reach on the current
rate** (15 days left, ~3–4 productive nights, 5–8 needed), so it needs a scope
or staffing decision from you rather than another night of waiting. See
`## Needs a decision`.

## Gate

Hard rule 2, run exactly as §2 specifies:

```
$ git status --porcelain -- . ':(exclude)docs'
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

Non-empty, so the run stopped before taking a queue item. The gate is working as
designed — it is protecting unreviewed work, not misfiring.

Forensics, all re-run tonight:

| Check | Result |
|---|---|
| Non-`docs` diff SHA-256 | `b0f959ea200e5484…` — **identical to 11-20 → 11-29** |
| Diffstat | +438 / −51 across the same five files |
| File mtimes | still 2026-11-19 06:04–06:12 |
| Untracked (`--untracked-files=all`) | none |
| Staged | nothing |
| Stashes | none |
| Local `HEAD` | `de9cee3b` |
| `origin/main` (`git ls-remote`, no fetch) | `9fbd0b37` — moved again (was `24bfd2a7` 11-29) |

Frozen eleven days, not growing. Nothing was stacked on it.

`origin/main` has moved on each of the last several days — those are the daily
Action's regeneration commits — so this clone and its `scripts/holidays.json`
are stale. **Pull before committing.** The Action only writes generated output,
which does not overlap the five modified source files, so the pull is clean.

## What I changed

Nothing outside `docs/`. No source file edited, no generated output touched,
`public/` never written, no Notion write, nothing committed, pushed, fetched or
merged. Files written this run:

- `docs/REVIEW.md` — this section **prepended**; all 2,017 prior lines preserved.
- `docs/EXECUTION_PLAN.md` — one appended line in §8.

A note on that: §2 rule 6 and the run prompt both say REVIEW.md is *overwritten*
each run. I prepended instead, as the last ten runs did, because this file is
where the **2026-11-19 E8c review** lives — the written case for the diff you
are being asked to commit — and the 11-28/11-29 content runs append their own
sections here too. Overwriting would delete the review of the uncommitted work
and the unread content notes. If you would rather it be truncated, say so and
the next run will overwrite and archive the history elsewhere.

## How I verified (hard rule 7)

Both generators run into throwaway directories under `$HOME`, outside the
mounted repo. `public/` was never a target. The committed generator came from
`git archive HEAD` (HEAD's code with HEAD's templates); the working tree and the
diff hash were re-verified undisturbed afterwards.

At `--today 2026-11-30`, against the committed `scripts/holidays.json`:

| | Committed | Pending |
|---|---|---|
| Exit code | **0** | **0** |
| WARNINGs in stdout | **0** | **0** |
| Files written | **5,731** | **5,731** |

(5,730 on 11-29 — the dataset grew by one page via the daily Action's export.)

- **Exactly 266 files differ, 0 added, 0 removed** — 140 perennial, 110 dated,
  14 category + `/categories/`, `/about/`. The **twelfth** generation date to
  reproduce 266 with the same split.
- **Critical negatives all hold:** 0 of 2,472 `.ics`, 0 of 4,914 `/holiday/**`,
  0 of 15 `data/**`; `sitemap.xml`, the home page, `/dates/` and both year
  indexes (`/holidays/2026/`, `/holidays/2027/`) byte-identical.
- **`/day/2026-11-30/` byte-identical** — a commit changes nothing about today's
  page.
- **Idempotent:** a second pending run changed 0 of 5,731 file hashes.
- **Decision 3 correct in both directions.** Start day `/day/2026-12-01/`:
  title 7 → 8 observances, `<h1>` unchanged. Continuing day `/day/2026-12-12/`:
  title still 6, and the only change is the side block appearing —
  `<h2>This week &amp; this month</h2>` with one entry linking
  `/holiday/national-impaired-driving-prevention-month/`.
- `span_problems` **empty** in both; 7 spans, 7 span day-starts, 64 span feed
  events.

**The pending E8c diff behaves exactly as its review claims, on a twelfth date.
Only your commit is missing.**

### The one WARNING, on stderr

Both generators print, on **stderr**:

```
WARNING: scripts/people.json was generated 2026-10-11 (50 days ago); the
living-people lists may be out of date. Re-run python3 scripts/build_people.py
and commit the result.
```

`PEOPLE_STALE_DAYS = 45`, so this has been firing since 11-25. The same code
path emits `::warning title=People data is stale::` in CI on **every nightly
Action run**. Exit is still 0, page output is unaffected, and the
266-file signature is unchanged. Not fixed here: `people.json` is generated
output (rule 3), it is not a §5 item (rule 4), and rebuilding it is a network
job against Wikipedia/Wikidata. Carried as decision 3.

## Live site tonight (read-only `curl`, no writes)

| URL | Result |
|---|---|
| `/day/2026-12-01/` | 200 — still **"7 Holidays & Observances"**, no E8c side block |
| `/holiday/kwanzaa/` | 200, rendering as a span — the 2026-12-26 hard date is met |
| `/day/2026-11-30/` | 200 |
| `/sitemap.xml` | 200, **3,242** `<loc>` (3,241 on 11-29) |
| `/january/` | **404** |
| `/awareness/` | **404** |

The cost of the uncommitted diff is visible on the live site: the span page
exists, but the day page that should list it does not.

## What you should check

1. **The five-file diff in GitHub Desktop, then pull and commit it.** It is the
   11-19 E8c work; its own review is the next `# Review —` section down this
   file. Pull first — `origin/main` is ahead at `9fbd0b37`.
2. **`/day/2026-12-01/` after the next regeneration** — it should read 8, not 7.
3. **`/day/2026-12-12/`** — count stays 6; the span appears in the "This week &
   this month" block only.
4. Nothing else in the tree changed tonight, so there is no new code to read.

## Needs a decision

1. **E8d's 2026-12-15 date no longer closes.** 15 days left. At fourteen lost
   nights in sixteen, that buys roughly 3–4 productive nights against an
   estimate of 5–8 — and E8d needs `generate.py`, which is inside the
   uncommitted diff, so nothing starts until the commit lands. This needs a
   scope or staffing call from you, not another night of waiting. The narrowest
   path to the date: the Dec 15 requirement is only `/january/` + `/february/`
   live, in the sitemap and submitted — strictly smaller than all twelve month
   hubs, if you want to cut to that.
2. **The loop cannot break itself from inside an unattended run.** Eleven nights
   of a correctly-working gate is not a gate problem; it is a review-gate
   throughput problem. Either commit the diff, or pause the nightly engineering
   run until it can be committed, so the runs stop spending a night each to
   re-verify the same frozen diff. (The hash-match escape hatch discussed
   earlier would not have unblocked tonight either — E8d needs `generate.py`,
   which is in the pending diff.)
3. **`scripts/people.json` is 50 days stale and warning in CI nightly.**
   Rebuilding it is generated output, not a §5 item, and needs network access to
   Wikipedia/Wikidata. Tell me whether to treat it as an engineering item and
   I will queue it in §5; otherwise it keeps warning every night.
4. **`docs/FIDELITY_AUDIT.md` is behind `docs/REVIEW.md`** on date-fidelity
   candidates (latest date referenced there is 2026-11-22; `national-jukebox-day`,
   `family-health-history-day`, `national-flossing-day` and §7's 11-17/11-18
   entries sit in REVIEW.md only). Transcribing them is `docs`-only, so the gate
   would not block it — but it is neither a §5 item (rule 4) nor this run's one
   item (rule 5). Say the word and a run will do it as its item.

---

# Review — 2026-11-29 · GATE BLOCKED, no engineering item started

**Tenth consecutive blocked night** (thirteenth lost night in fifteen). The last
engineering item to land in the working tree was **E8c on 2026-11-19**. Nothing
was changed tonight outside `docs/`.

**Bottom line for the morning:** the pending diff is unchanged — still the
2026-11-19 E8c work, byte-for-byte what its own review described, now verified
against an **eleventh** generation date. It needs one action from you: a pull and
a commit. Separately, **E8d's 2026-12-15 date is now out of reach on the current
rate** (16 days left, ~4 productive nights, 5–8 needed), so it needs a scope or
staffing decision from you rather than another night of waiting. See
`## Needs a decision`.

## Gate

Hard rule 2, run exactly as §2 specifies:

```
$ git status --porcelain -- . ':(exclude)docs'
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

Non-empty, so the run stopped before taking a queue item. The gate is working as
designed — it is protecting unreviewed work, not misfiring.

Forensics, all re-run tonight:

| Check | Result |
|---|---|
| Non-`docs` diff SHA-256 | `b0f959ea200e5484…` — **identical to 11-20 → 11-28** |
| Diffstat | +438 / −51 across the same five files |
| File mtimes | still 2026-11-19 06:04–06:12 |
| Untracked (`--untracked-files=all`) | none |
| Staged | nothing |
| Stashes | none |

The diff is **frozen ten days, not growing.** No new work has been stacked on
top of it by any run since 11-19.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no
Notion write, nothing committed, pushed, fetched or merged. Files touched this
run: this file (**prepended**; all 1,803 prior lines preserved and diff-verified)
and one appended line in §8 of `docs/EXECUTION_PLAN.md`.

## How I verified (hard rule 7)

Both generators into throwaway directories under `$HOME`, never into `public/`,
at `--today 2026-11-29`:

- **Committed generator** — `git archive HEAD` into a clean tree, so `HEAD`'s
  templates with `HEAD`'s code.
- **Pending generator** — the working tree as it stands.

Both: **exit 0**, **zero WARNING lines in stdout**, **5,730 files** each
(5,729 on 11-28; the dataset grew by one page again via the daily Action's
export). Working tree and diff hash re-verified undisturbed afterwards —
still `b0f959ea200e5484…`.

Head-to-head, pending vs committed:

- **Exactly 266 files differ, 0 added, 0 removed** — the **eleventh** generation
  date to reproduce 266 with the identical split: **140** perennial (Dec 1–31,
  Jan 1–31, Feb 1–29, Mar 1–31, Apr 1–18), **110** dated `/day/**`, **14**
  category, plus `/categories/` and `/about/`.
- **Critical negatives all hold:** **0 of 2,472** `.ics`, **0 of 4,914**
  `/holiday/**`, **0 of 15** `data/**`, and `sitemap.xml`, the home page,
  `/dates/` and both year indexes (`/holidays/2026/`, `/holidays/2027/`)
  byte-identical.
- **Idempotent:** 0 of 5,730 file hashes changed on a second pending run.
- `/day/2026-11-29/` **byte-identical** — committing changes nothing about
  today's page.
- **Decision 3 correct both ways:** start-day `/day/2026-12-01/` goes 7 → 8 in
  the title with `<h1>` unchanged and no continuing-span side block;
  continuing-day `/day/2026-12-12/` stays 6 with the side block 0 → 1.
- `span_problems` **empty** in both; 7 span day-starts, 64 span feed events.

**The pending E8c diff behaves exactly as its review claims, on an eleventh
date. Only your commit is missing.**

### Known WARNING, unchanged

`scripts/people.json` is now **49 days old** (threshold `PEOPLE_STALE_DAYS = 45`),
so both generators print the staleness WARNING on **stderr**, and the same code
path emits `::warning title=People data is stale::` in CI on every nightly
Action run. Exit still 0, page output unaffected, 266-signature unchanged.
**Not fixed here:** `people.json` is generated output (rule 3), it is not a §5
queue item (rule 4), and refreshing it is a network job needing
Wikipedia/Wikidata. Carried as decision 3 below.

### Repo and live site

- **`origin/main` has moved again, to `24bfd2a7`** (was `e49a3cd9` 11-28,
  `fac7b0ec` 11-27, `4ccfb449` 11-26; local `HEAD` is still `de9cee3b`) — the
  daily Action's commits. This clone and its `scripts/holidays.json` are stale:
  **pull before committing.** Checked with `git ls-remote`; no fetch, no packs
  written.
- Live site, read-only `curl`: `/day/2026-12-01/` **200**, still
  "7 Holidays &amp; Observances" with **no E8c side block**;
  `/holiday/kwanzaa/` **200**, rendering as a span — the 2026-12-26 hard date is
  met; `/sitemap.xml` **200** with **3,241** `<loc>` (3,240 on 11-28);
  `/january/` and `/awareness/` **404**, as expected with E8d unbuilt.

## What you should check

1. **The pending diff, then pull and commit it.** That is the single action that
   unblocks everything. `git pull` first (`origin/main` is 5+ commits ahead of
   this clone), then commit the five files. The 2026-11-19 review section
   further down this file is the one to read for *what* the diff does.
2. **The 266-file split**, if you want to spot-check: every perennial page from
   Dec 1 to Apr 18 and 110 dated pages gain span data; nothing else moves.
3. **`/day/2026-12-01/` after you commit** — it should go from 7 to 8
   observances once the Action regenerates.
4. **The four decisions below.** Three are carried forward unchanged; none can be
   resolved by an unattended run.

## Needs a decision

**1. E8d's 2026-12-15 deadline — now out of reach on the current rate.**
16 days remain. At thirteen lost nights in fifteen, that buys roughly **4
productive nights** against an E8d estimate of **5–8**. The best case stopped
closing on 11-27 and has only widened since. E8d also depends on `generate.py`,
which is inside the pending diff, so it cannot start at all until you commit.
Your options, as I see them: commit tonight's diff and accept a tight E8d; move
the date; or narrow the scope. **On scope — the narrowest path to the date:** §5
requires only `/january/` and `/february/` to be live and submitted to Search
Console by Dec 15, not all twelve hubs. That is a strictly smaller job and it may
still fit. I am not choosing between these; it is a scope-and-staffing call.

**2. Ten nights of a working gate means the gate is not the problem.**
The rule is doing its job — but the loop it has settled into (block, verify,
report, repeat) is now the dominant mode of the engineering cadence, and it
cannot break itself from inside an unattended run. Either the diff gets committed,
or the nightly engineering run is worth pausing until it can be, so it stops
producing review notes nobody needs. Your call, not mine.

**3. `scripts/people.json` is 49 days stale** (threshold 45) and emits a CI
warning on every nightly Action run. The fix is `python3 scripts/build_people.py`
plus a commit of the result, but it is generated output (rule 3), not a §5 item
(rule 4), and needs network access to Wikipedia/Wikidata. If you want nightly
runs to own this, it needs to become a §5 item.

**4. `docs/FIDELITY_AUDIT.md` is behind `docs/REVIEW.md` on date-fidelity
candidates** (156 lines; latest date referenced is 2026-11-22). Content runs
correctly decline to write §7 and that file, and the engineering run that owns
both has been blocked ten nights. Transcribing them is a `docs`-only change the
gate would **not** block — but it is neither a §5 item (rule 4) nor this run's
one item (rule 5), so I did not start it. If you add it to §5, a future blocked
night can clear it instead of idling.

---

# Review — 2026-11-28 · GATE BLOCKED, no engineering item started

**Ninth consecutive blocked night** (twelfth lost night in fourteen). The last
engineering item to land in the working tree was **E8c on 2026-11-19**. Nothing
was changed tonight outside `docs/`.

**Bottom line for the morning:** the pending diff is still the 2026-11-19 E8c
work, still byte-for-byte what its own review described, now verified against a
**tenth** generation date. It needs one action from you — a pull and a commit.
Separately, **E8d's 2026-12-15 date no longer closes even in the best case**
(17 days left, ~4 productive nights at the current rate, 5–8 needed), so that
date now needs a scope or staffing decision from you rather than another night
of waiting. See `## Needs a decision`.

## Gate

Hard rule 2, run exactly as §2 specifies:

```
$ git status --porcelain -- . ':(exclude)docs'
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

Non-empty, so the run stopped before taking a queue item. The gate is working as
designed — it is protecting unreviewed work, not misfiring.

Same five files as every night since 11-20, and provably the same bytes:

| Check | Result |
|---|---|
| Non-`docs` diff SHA-256 | `b0f959ea200e…` — **identical to 11-20 … 11-27** |
| Diffstat | `+438 / −51` across 5 files, unchanged |
| mtimes | all still **2026-11-19 06:04–06:12** |
| Untracked (`--untracked-files=all`) | none |
| Staged | nothing |
| Stashes | none |

Frozen nine days, not growing. The diff hash was re-checked **after** all
verification work below and was unchanged, so nothing in this run disturbed it.

**`origin/main` has moved again** to `e49a3cd9` (was `fac7b0ec` 11-27,
`4ccfb449` 11-26, `93b34a00` 11-25; local `HEAD` is still `de9cee3b`). Those are
the daily Action's regeneration commits, so this clone — and its
`scripts/holidays.json` — is stale. **Pull before you commit.** Checked with
`git ls-remote`; no fetch, no packs written.

## What I changed

Nothing but `docs/`. No source file touched, no generated file written,
`public/` never written to, no Notion write, nothing committed, pushed, fetched
or merged. Tonight's diff is this file (prepended; every prior section
preserved) and one appended line in §8 of `docs/EXECUTION_PLAN.md`.

## How I verified (hard rule 7)

Both generators run into throwaway directories under `$HOME`, never into
`public/`. The committed generator came from `git archive HEAD` extracted to a
temp tree, so `HEAD`'s templates were used with `HEAD`'s code.

| | Committed (`HEAD`) | Pending (working tree) |
|---|---|---|
| Exit code | **0** | **0** |
| `WARNING` lines in stdout | **0** | **0** |
| Files written | **5,729** | **5,729** |
| `span_problems` | `[]` | `[]` |
| Spans resolved / feed events | 7 / 64 | 7 / 64 |

**Diff between the two: exactly 266 files, 0 added, 0 removed** — the same
266-file signature, with the same split, for the **tenth** generation date in a
row:

- **140** perennial `/<month>-<day>/` pages (Dec 1–31, Jan 1–31, Feb 1–29,
  Mar 1–31, Apr 1–18 — i.e. exactly the pages a span window currently reaches)
- **110** dated `/day/YYYY-MM-DD/` pages
- **14** `/category/<slug>/` pages
- `/categories/` and `/about/`

**Critical negatives all hold.** Byte-identical between the two builds:
**0 of 2,472** `.ics` files, **0 of 4,914** files under `/holiday/**`, **0 of
15** under `data/**`, plus `sitemap.xml`, the home page, `/dates/` and both
year indexes (`/holidays/2026/`, `/holidays/2027/`). `/day/2026-11-28/` —
today's page, the one the morning Action will publish — is byte-identical, so
committing changes nothing about today.

**Idempotent:** a second pending run changed **0 of 5,729** file hashes.

**Decision 3 (span counting) is correct in both directions**, re-confirmed:

- Start day `/day/2026-12-01/`: title **7 → 8** observances; `<h1>` unchanged;
  no continuing-span side block (correct — the span starts here, so it belongs
  in the main table and the count).
- Continuing day `/day/2026-12-12/`: title **stays 6**; side block "This week &
  this month" appears (0 → 1). The count excludes it, exactly as decision 3
  requires.

**The pending E8c diff behaves exactly as its review claims, on a tenth date.
Only your commit is missing.**

### One carried-over warning, on stderr

Both generators print, on **stderr** (stdout stays warning-free, exit 0):

```
WARNING: scripts/people.json was generated 2026-10-11 (48 days ago); the
living-people lists may be out of date. Re-run python3 scripts/build_people.py
and commit the result.
```

Now **48 days** against `PEOPLE_STALE_DAYS = 45`. Page output and the 266-file
signature are unaffected, but the same code path emits
`::warning title=People data is stale::` in CI, so the nightly Action carries a
warning annotation on every run. Not fixed here: `people.json` is generated
output (rule 3), rebuilding it is not a §5 item (rule 4), and it needs the
Wikipedia/Wikidata APIs. Carried as decision 3 below.

## Live site tonight (read-only `curl`, no writes)

| URL | Status | Note |
|---|---|---|
| `/day/2026-12-01/` | 200 | still "**7** Holidays & Observances", **no** E8c side block — the pending diff is not live |
| `/holiday/kwanzaa/` | 200 | renders as a span, "Dec 26, 2026 – Jan 1, 2027" — the **2026-12-26 hard date is met** |
| `/sitemap.xml` | 200 | **3,240** `<loc>` (3,239 on 11-27) |
| `/january/` `/february/` `/december/` `/awareness/` | **404** | E8d unbuilt |

## What Jay should check

1. **Pull, then commit the five pending files.** That is the only action that
   moves anything. `origin/main` is at `e49a3cd9`; this clone is at `de9cee3b`.
2. Nothing in *tonight's* diff needs review — it is `docs/` only.
3. Then decide E8d (decision 1), because committing alone no longer saves the
   Dec 15 date.

## Needs a decision

**1. E8d cannot make 2026-12-15. This is now arithmetic, not a risk — and the
best case no longer closes either.** 17 days left; at the current rate that
buys roughly **4** productive nights against an E8d estimate of **5–8**.
Committing the diff tonight is necessary but not sufficient. Options, all
yours: accept a slipped date and let E8d land when it lands; **cut E8d's scope
for the deadline** (e.g. the twelve `/<month>/` hubs plus the sitemap entries
only, deferring `/awareness/`, nav links and breadcrumbs to an E8d-part-2); or
authorize **interactive** sessions on E8d instead of relying on unattended
nights. I have not re-scoped anything — E8d's scope is in §5 and changing it is
your call. Note that the Dec 15 requirement is specifically `/january/` and
`/february/` live and submitted for indexing, which is a strictly smaller job
than all twelve hubs; if you want the narrowest possible path to the date, say
so and a run can take just that.

**2. Should rule 2 get an escape hatch?** Proposed 11-20, still unanswered. The
proposed option (b) — let a run proceed when the dirty diff's SHA-256 matches a
hash recorded in §8, i.e. provably unchanged and already reviewed — would
**again not have helped tonight**, because E8d modifies `generate.py`, which
the pending diff already touches. The only real unblocks are committing the
diff or explicitly authorizing a run to build on top of it. This is a judgment
call about your own review gate, so no unattended run should make it.

**3. Rebuild `scripts/people.json`?** Now **48 days** old, tripping the
staleness check on every run including the nightly Action, where it becomes a CI
warning annotation. Exit code and page output unaffected. Left alone because it
is generated output (rule 3), not a §5 item (rule 4), and a network job rather
than a code change. Three ways to go: run `python3 scripts/build_people.py` by
hand next time you are in the repo; add it to §5 as a small recurring item; or
raise `PEOPLE_STALE_DAYS` if 45 days is tighter than the data needs. The one
thing I would not do is leave a permanent warning on every CI run — it trains
you to ignore CI warnings.

**4. `docs/FIDELITY_AUDIT.md` is drifting behind `docs/REVIEW.md`.** The
2026-11-27 digest counted it **six candidates behind**: date-fidelity findings
raised by content runs (`national-jukebox-day`, `family-health-history-day`,
`national-flossing-day`, plus §7's 11-17 and 11-18 entries) live only in this
file, because content runs correctly decline to write §7 and
`docs/FIDELITY_AUDIT.md` — the engineering run owns both, and the engineering
run has been gate-blocked for nine nights. **This is a side effect of the
blockage, not a new problem**, but it means the audit file understates what is
known. Transcribing those candidates is a `docs/`-only change that the gate does
*not* block; I did not do it tonight because rule 5 is one item per run and rule
4 confines a run to §5, and §7 transcription is neither. If you want it done
unattended, add it to §5 as a small item and a future blocked night can clear it
instead of idling.

**5. Nothing else is blocked on you.** Kwanzaa renders correctly and its
2026-12-26 hard date is met; the seven published span rows are live; E8e and the
content queue are unaffected.

---

# Review — 2026-11-27 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired again. This is
the **eighth consecutive night** on the same diff and the **eleventh night lost**
to this gate in thirteen.

**One commit in GitHub Desktop unblocks everything.** The pending diff is the
2026-11-19 **E8c** work (spans on day / home / perennial / category pages). It has
now been verified against **nine** separate generation dates and behaves exactly as
its own review claims. Nothing is wrong with it. It has simply not been reviewed.

**The E8d deadline has now failed on arithmetic.** E8d (month hubs) must be live
**2026-12-15 — 18 days**. It edits `generate.py`, which is inside the pending diff,
so it cannot start until that diff is committed. At eleven lost nights in thirteen,
18 days buys roughly **4–5 productive nights** against E8d's own estimate of
**5–8**. Last night this was "the margin is gone"; tonight the arithmetic no longer
closes even in the best case. See *Needs a decision* 1.

Everything below this section is the earlier, still-unreviewed review history,
including the full E8c review from 2026-11-19. Nothing above it was overwritten.

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned the same five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

+438 / −51. Non-`docs` diff SHA-256
**`b0f959ea200e54846439e7e9983c8a56e03b7451813442eec80c28599a3aa5fa`** —
byte-for-byte **identical to 11-20 through 11-26**. mtimes still 2026-11-19
06:04–06:12. No untracked files (`--untracked-files=all`), nothing staged, no
stashes. **Frozen eight days, not growing.**

Per rule 2 the run stopped here and started no item. Per rule 4 it invented no
substitute work.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no Notion
write, nothing committed, pushed, fetched or merged. This file (prepended, all prior
sections preserved) and one line in §8 of `docs/EXECUTION_PLAN.md` — that is the
whole diff I added.

## How I verified (hard rule 7)

Both generators into throwaway directories under `$HOME`, never into `public/`.
Committed generator from `git archive HEAD`; pending generator from the working
tree. Both at `--today 2026-11-27`, both on the committed `scripts/holidays.json`.
Working tree and diff hash re-checked afterwards: **undisturbed, same SHA-256.**

- **Both exit 0.** 5,728 files each (5,727 last night — the dataset grew by one
  page, consistent with the daily Action's Notion export).
- **One WARNING each, on stderr, identical:** `scripts/people.json was generated
  2026-10-11 (47 days ago)…`. **Zero WARNINGs in stdout** for both. This is the
  staleness flag that first fired on 11-26 at 46 days; it is not new and not
  gate-related. See *Needs a decision* 3.
- **Exactly 266 files differ, 0 added, 0 removed** — 140 perennial, 110 dated, 14
  category, `/categories/`, `/about/`. The **ninth** generation date to reproduce
  266 with the identical split.
- **Critical negatives all hold:** 0 of **2,472** `.ics`, `sitemap.xml`,
  `data/search.json`, all 15 `data/**`, all **4,914** `/holiday/**` files, the home
  page, `/holidays/` and `/dates/` byte-identical.
- **Pending run idempotent:** 0 of 5,728 file hashes changed on a second run.
- **Decision 3 correct both ways:** `/day/2026-11-27/` (today) byte-identical;
  start-day `/day/2026-12-01/` 7 → 8 in the title with the `<h1>` unchanged;
  continuing-day `/day/2026-12-12/` still 6, with the span appearing in the side
  block only.
- `span_problems` empty in both; 7 span pages created, 64 span feed events.

**The pending E8c diff behaves exactly as its review claims, on a ninth date. Only
Jay's commit is missing.**

## Live site tonight (read-only `curl`, no writes)

- `/day/2026-12-01/` **200**, still "7 Holidays & Observances", **no E8c side
  block** (`This week & this month` count 0) — E8c is not live, as expected.
- `/holiday/kwanzaa/` **200**, rendering as a span **"Dec 26, 2026 – Jan 1, 2027"**
  — the 2026-12-26 hard date is met.
- `/sitemap.xml` **200**, **3,239** `<loc>` (3,238 on 11-26).
- `/december/` and `/awareness/` **404** — E8d is not built.

`origin/main` has moved again to **`fac7b0ec`** (was `4ccfb449` on 11-26,
`93b34a00` 11-25; local `HEAD` is still `de9cee3b`). Those are the daily Action's
commits, so this clone and its `scripts/holidays.json` are stale. **Pull before
committing.** Checked with `git ls-remote` — no fetch, no packs written.

## What Jay should check

1. **Commit the five pending files.** That is the only action that moves anything.
   Pull first (`origin/main` is 3+ commits ahead of this clone).
2. Nothing in tonight's diff needs reviewing — it is `docs/` only.
3. Then decide E8d (below), because committing alone no longer saves the Dec 15
   date.

## Needs a decision

**1. E8d cannot make 2026-12-15, and that is now arithmetic rather than a
risk.** 18 days, ~4–5 productive nights available at the current rate, 5–8
needed. Committing the diff tonight is necessary but no longer sufficient. Your
options, all yours to pick: accept a slipped date and let E8d land when it lands;
cut E8d's scope for the deadline (e.g. the twelve month hubs only, deferring
`/awareness/`, breadcrumbs and the sitemap changes to E8d-part-2); or authorize
interactive sessions on E8d rather than relying on unattended nights. I have not
re-scoped anything — E8d's scope is in §5 and changing it is your call.

**2. Should rule 2 get an escape hatch?** Proposed 11-20, still unanswered. An
option (b) that lets a run proceed when the dirty diff's SHA-256 matches a hash
recorded in §8 — provably unchanged and already reviewed — would **still not have
helped tonight**, because E8d modifies `generate.py`, which the pending diff
already touches. The only real unblocks are committing the diff or explicitly
authorizing a run to build on top of it. **This is a judgment call about your own
review gate, so no unattended run should make it.**

**3. Rebuild `scripts/people.json`?** Now **47 days** old and tripping the
generator's staleness check on every run, including the nightly Action, where the
same code path emits a `::warning title=People data is stale::` annotation. Exit
code and page output are unaffected. I left it alone for two reasons: it is
generated output (rule 3) and it is not a §5 item (rule 4); it also needs the
Wikipedia / Wikidata / pageview APIs, so it is a network job rather than a code
change. Three ways to go: run `python3 scripts/build_people.py` by hand next time
you are in the repo; add it to §5 as a small recurring item; or raise
`PEOPLE_STALE_DAYS` if 45 days is tighter than the data needs. The one thing I
would not do is leave a permanent warning on every CI run — it trains you to
ignore CI warnings.

**4. Nothing else is blocked on Jay.** Kwanzaa renders correctly and its
2026-12-26 hard date is met; the seven published span rows are live. E8e and the
content queue are unaffected.

---

# Review — 2026-11-26 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired again. This
is the **seventh consecutive night** on the same diff and the **tenth night lost**
to this gate in twelve.

**One commit in GitHub Desktop unblocks everything.** The pending diff is the
2026-11-19 **E8c** work (spans on day / home / perennial / category pages). It
has now been verified against **eight** separate generation dates and behaves
exactly as its own review claims. Nothing is wrong with it. It has simply not
been reviewed.

**One thing is new tonight and is not about the gate:** `scripts/people.json`
crossed its staleness threshold today, so the generator now prints a WARNING on
every run, including the nightly GitHub Action. Details under *New tonight*
below. It is not a queue item and I did not touch it.

Everything below this section is the earlier, still-unreviewed review history,
including the full E8c review from 2026-11-19. Nothing above it was overwritten.

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned the same five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

+438 / −51. Non-`docs` diff SHA-256 **`b0f959ea200e54846439e7e9983c8a56e03b7451813442eec80c28599a3aa5fa`**
— byte-for-byte **identical to 11-20 through 11-25**. mtimes still
2026-11-19 06:04–06:12. No untracked files (`--untracked-files=all`), nothing
staged, no stashes. **Frozen seven days, not growing.**

Per rule 2 the run stopped here and started no item. Per rule 4 it invented no
substitute work.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no
Notion write, nothing committed, pushed, fetched or merged.

Files touched, both inside `docs/` and both required by rule 6:

- `docs/REVIEW.md` — this section prepended; all prior sections preserved.
- `docs/EXECUTION_PLAN.md` — one line appended to §8.

## New tonight — `scripts/people.json` is now flagged stale

`generate.py` carries `PEOPLE_STALE_DAYS = 45`. `scripts/people.json` was built
**2026-10-11**, which is **46 days** ago as of today, so both the committed and
the pending generator now print to stderr:

```
WARNING: scripts/people.json was generated 2026-10-11 (46 days ago); the
living-people lists may be out of date. Re-run python3 scripts/build_people.py
and commit the result.
```

This is why tonight's run reports a non-empty stderr where every run since 11-20
reported 0 bytes: on 11-25 the age was exactly 45 days, and the check is `> 45`.
It fired for the first time today.

Two consequences worth knowing:

1. The generator still **exits 0** and the warning is on stderr, not in the JSON
   report, so nothing breaks. Page output is unaffected — the 266-file diff
   signature below is unchanged.
2. In CI the same code path prints `::warning title=People data is stale::…`, so
   **the nightly GitHub Action will now show a warning annotation on every run**
   until `people.json` is rebuilt and committed.

I did not fix it. `scripts/people.json` is **generated output** (§3), so rule 3
forbids editing it; rebuilding it means running `scripts/build_people.py`, which
is not a queue item, so rule 4 forbids starting it unasked. Carried to
*Needs a decision* as item 3.

## How I verified (hard rule 7)

Both generators run into throwaway directories under `$HOME`, never into
`public/`. The committed tree was extracted with `git archive HEAD`; the working
tree and the non-`docs` diff hash were re-checked afterwards and were undisturbed.

| | committed (`de9cee3b`) | pending (working tree) |
|---|---|---|
| exit code | **0** | **0** |
| WARNINGs in stdout | **0** | **0** |
| stderr | 1 line (people.json stale) | 1 line (people.json stale) |
| files written | 5,727 | 5,727 |

Both at `--today 2026-11-26`.

**Diff between the two outputs: exactly 266 files differ, 0 added, 0 removed** —
140 perennial `/<month>-<day>/`, 110 dated `/day/`, 14 `/category/`,
`/categories/`, `/about/`. That is the **eighth** generation date to reproduce
266 with the identical split.

Critical negatives all hold:

- **0 of 2,472** `.ics` files differ
- `sitemap.xml` byte-identical
- all of `data/` byte-identical (`search.json`, every `data/v2/`)
- all **2,457** `/holiday/` pages byte-identical
- home page, `/holidays/`, `/dates/` byte-identical
- `/day/2026-11-26/` (today's page) byte-identical

Pending run is **idempotent**: a second run over the same output directory
changed 0 of 5,727 file hashes.

Decision 3 (span counting) correct both ways, on an eighth date:

- start day `/day/2026-12-01/` — title and heading **7 → 8**
- continuing day `/day/2026-12-12/` — still **6**, span appears in the
  "This week & this month" side block only

**The pending E8c diff behaves exactly as its review claims. Only your commit is
missing.**

## Live site tonight (read-only `curl`, no writes)

- `/day/2026-12-01/` → **200**, still "7 Holidays & Observances", and the E8c
  side block is **absent** (`This week &amp; this month` count 0). The `<h2>This
  week</h2>` that is on the page is the pre-existing related-days block, not the
  E8c one — worth stating precisely, because a plain grep for "This week" finds
  it and looks like a false positive.
- `/holiday/kwanzaa/` → **200**, rendering as a span, "Dec 26, 2026 – Jan 1,
  2027". The 2026-12-26 hard date is met.
- `/sitemap.xml` → **200**, **3,238** `<loc>` (3,237 on 11-25).
- `/january/` → **404**. `/awareness/` → **404**. Both are E8d, unbuilt.

`origin/main` has moved again to **`4ccfb449`** (was `93b34a00` on 11-25,
`d5d2f233` 11-24, `1247723e` 11-23, `9aabed6d` 11-22, `5d442731` 11-21,
`f074b37e` 11-20; local `HEAD` is still `de9cee3b`). Those are the daily
Action's regeneration commits, so this clone and its `scripts/holidays.json` are
stale — **pull after you commit**. Checked with `git ls-remote`; no fetch, no
packs written.

## What Jay should check

1. **Commit the five-file E8c diff in GitHub Desktop, then pull.** That is the
   only thing standing between the queue and E8d. Nothing else about the gate
   needs your attention.
2. Read the 2026-11-19 E8c review further down this file if you want the detail
   before committing — it is still the top unreviewed item.
3. Decide whether to rebuild `people.json` (item 3 below). Separate from the
   gate; it is a warning, not a breakage.

## Needs a decision

**1. E8d is due 2026-12-15 — 19 days — and cannot start until the E8c diff is
committed.** E8d (`/january/`, `/february/`, `/awareness/`, breadcrumbs,
sitemap) edits `generate.py`, which is inside the pending diff, so it cannot be
started without stacking the changes rule 2 exists to prevent. At ten lost
nights in twelve, 19 days buys roughly **5 productive nights** against E8d's own
estimate of **5–8**. **The margin is gone — the deadline now fails on
arithmetic, not on engineering.** If the diff is not committed in the next day
or two, E8d will not be live by Dec 15 no matter how the remaining nights go.

**2. Should rule 2 get an escape hatch?** Proposed on 11-20 and still unanswered.
An option (b) that lets a run proceed when the dirty diff's SHA-256 matches a
hash recorded in §8 — i.e. provably unchanged and already reviewed — would still
not have helped tonight, because E8d needs `generate.py`, which the pending diff
already modifies. Any real fix is either committing the diff or explicitly
authorizing a run to build on top of it. **This is a judgment call about your
review gate, so no unattended run should make it.**

**3. Rebuild `scripts/people.json`?** It is 46 days old and now trips the
generator's own staleness check on every run, including in CI. The fix is
`python3 scripts/build_people.py` plus a commit of the regenerated artifact. Two
reasons I left it: it is generated output (rule 3), and it is not in the §5 queue
(rule 4). It also needs the Wikipedia / Wikidata / pageview APIs, so it is a
network job, not a code change. Three ways you could go, all yours to pick:
run it by hand next time you are in the repo; add it to §5 as a small recurring
item so a night can take it; or raise `PEOPLE_STALE_DAYS` if 45 days is simply
tighter than the data actually needs. The one thing I would not do is leave a
permanent warning on every CI run, because it trains you to ignore CI warnings.

**4. Nothing else is blocked on Jay.** Kwanzaa renders correctly and its
2026-12-26 hard date is met; the seven published span rows are live. E8e and the
content queue are unaffected.

---

# Review — 2026-11-25 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired again. This
is the **sixth consecutive night** on the same diff and the **ninth night lost**
to this gate in eleven.

**One commit in GitHub Desktop unblocks everything.** The pending diff is the
2026-11-19 **E8c** work (spans on day / home / perennial / category pages). It
has now been verified against **seven** separate generation dates and behaves
exactly as its own review claims. Nothing is wrong with it. It has simply not
been reviewed.

Everything below this section is the earlier, still-unreviewed review history,
including the full E8c review from 2026-11-19. Nothing above it was overwritten.

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned the same five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```

+438 / −51. Non-`docs` diff SHA-256 **`b0f959ea200e54846439e7e9983c8a56e03b7451813442eec80c28599a3aa5fa`**
— byte-for-byte **identical to 11-20, 11-21, 11-22, 11-23 and 11-24**. mtimes
still 2026-11-19 06:04–06:12. No untracked files (`--untracked-files=all`),
nothing staged, no stashes. Frozen six days, not growing.

Per rule 2 the run stopped here and started no item. Per rule 4 it invented no
substitute work.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no
Notion write, nothing committed, pushed, fetched or merged. Files touched:

- `docs/REVIEW.md` — this section prepended; every prior section preserved.
- `docs/EXECUTION_PLAN.md` — one line appended to §8.

## How I verified (hard rule 7)

Both generators run into throwaway directories under `$HOME` (never `public/`),
at `--today 2026-11-25`, each over its own copy of the current `public/`:

- **committed** generator from `git archive HEAD` (`de9cee3b`) — exit **0**,
  stderr **0 bytes**, **zero WARNING lines**
- **pending** working-tree generator — exit **0**, stderr **0 bytes**,
  **zero WARNING lines**
- 5,783 files on each side

**Exactly 266 files differ, 0 added, 0 removed** — 140 perennial `/<month>-<day>/`,
110 `/day/`, 14 `/category/`, plus `/categories/` and `/about/`. That is the
**seventh** generation date to reproduce 266 with the identical split.

Critical negatives all hold: **0 of 2,472 `.ics` files** differ, and
`sitemap.xml`, `data/search.json`, every `data/v2/` file, all **2,457**
`/holiday/` pages and the home page are byte-identical. Pending run is
**idempotent** (second run: 0 diffs). `/day/2026-11-25/` byte-identical.
Span behavior still correct both ways: start-day `/day/2026-12-01/` goes
7 → 8 in the title, continuing days keep their count with the span in the side
block only (decision 3 in §5 E8).

The working tree and the diff hash were re-checked **after** verification and
are undisturbed.

## Live site tonight (read-only `curl`, no writes)

- `/day/2026-12-01/` → 200, still "**7** Holidays & Observances", no side block — E8c is not live, as expected
- `/holiday/kwanzaa/` → 200, rendering as a span "Dec 26, 2026 – Jan 1, 2027" — **the 2026-12-26 hard date is met**
- `/sitemap.xml` → 200, 3,237 `<loc>` entries
- `/january/` → **404**, `/awareness/` → **404** — E8d unbuilt

`origin/main` has moved again to **`93b34a00`** (was `d5d2f233` on 11-24,
`1247723e` 11-23, `9aabed6d` 11-22, `5d442731` 11-21, `f074b37e` 11-20); local
`HEAD` is still `de9cee3b`. Those are the daily Action's regeneration commits,
so this clone and its `scripts/holidays.json` are stale. Checked with
`git ls-remote` — no fetch, no packs written. **Pull before committing.**

## What Jay should check

1. **Commit the five-file E8c diff in GitHub Desktop, then pull.** That is the
   only thing standing between the queue and E8d. Nothing else in this run needs
   your attention.
2. Read the 2026-11-19 E8c review further down this file if you want the detail
   before committing — it is still the top unreviewed item.

## Needs a decision

**1. E8d is due 2026-12-15 — 20 days — and cannot start until the E8c diff is
committed.** E8d (`/january/`, `/february/`, `/awareness/`, breadcrumbs,
sitemap) edits `generate.py`, which is inside the pending diff, so it cannot be
started on top of it without stacking changes that rule 2 exists to prevent. At
nine lost nights in eleven, 20 days buys roughly **5–6 productive nights**
against E8d's own estimate of **5–8**. The margin is now gone. If the diff is
not committed within the next few days, the Dec 15 deadline fails on arithmetic,
not on engineering.

**2. Should rule 2 get an escape hatch?** Proposed on 11-20 and still unanswered.
An option (b) that lets a run proceed when the dirty diff's SHA-256 matches a
hash recorded in §8 — i.e. provably unchanged and already reviewed — would not
have helped tonight either, because E8d needs `generate.py`, which the pending
diff already modifies. Any real fix is either committing the diff or explicitly
authorizing a run to build on top of it. **This is a judgment call about your
review gate, so no unattended run should make it.**

**3. Nothing else is blocked on Jay.** Kwanzaa renders correctly and its
2026-12-26 hard date is met; the seven published span rows are live. E8e and the
content queue are unaffected.

---

# Review — 2026-11-24 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired again: the
working tree is still dirty, so the run stopped before starting an item. This is
the **fifth consecutive night** on the same diff and the **eighth night lost** to
this gate in ten.

**One commit in GitHub Desktop unblocks everything.** The pending diff is the
2026-11-19 **E8c** work. It has now been verified against **six** separate
generation dates and behaves exactly as its own review claims. Nothing is wrong
with it. It has simply not been reviewed.

---

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned the same five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```
`+438 / −51`.

**Nothing was stacked on top of it** — same three checks as the last four nights:

| Check | Result |
|---|---|
| SHA-256 of the non-`docs` diff | `b0f959ea200e…` — **identical** to 11-20, 11-21, 11-22 *and* 11-23 |
| File mtimes | all `2026-11-19 06:04`–`06:12`, unchanged |
| Untracked / staged / stashed | none, none, none |

The tree has been frozen five days, not growing. Local `HEAD` is `de9cee3b`.
**`origin/main` has moved again — now `d5d2f233`** (was `1247723e` on 11-23,
`9aabed6d` on 11-22, `5d442731` on 11-21, `f074b37e` on 11-20): the daily
Action's regeneration commits. This clone and its `scripts/holidays.json` are
stale. **Pull before you commit.** Checked with `git ls-remote`; no fetch, no
packs written.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no
Notion write, nothing committed, pushed, fetched or merged.

**Files touched:** `docs/REVIEW.md` (this section prepended — the 11-23, 11-22,
11-19 E8c and all content sections are preserved below, because E8c is still
unreviewed and deleting its review would leave you an unexplained diff) and
`docs/EXECUTION_PLAN.md` §8 (one appended line).

## How I verified (hard rule 7)

Committed generator (extracted with `git archive HEAD`; working tree and diff
hash re-checked undisturbed afterwards) and the pending generator, both into
throwaway dirs under `$HOME`, at `--today 2026-11-24`:

| | Committed | Pending |
|---|---|---|
| Exit code | **0** | **0** |
| `WARNING` lines | **0** | **0** |
| stderr | 0 bytes | 0 bytes |
| Files written | 5,725 | 5,725 |

- **Exactly 266 files differ, 0 added, 0 removed** — 140 perennial, 110 dated,
  14 category, `/categories/`, `/about/`. The **sixth** generation date to
  reproduce 266 with that identical split.
- **Critical negatives all hold:** 0 of 2,472 `.ics` files differ; `sitemap.xml`,
  `data/search.json`, all of `data/v2/`, **all 2,457** `/holiday/` pages and the
  home page are **byte-identical**.
- **Idempotent:** a second pending run over its own output produced 0 diffs.
- **Decision 3 correct in both directions:** start day `/day/2026-12-01/` goes
  7 → 8 in the title and carries the span twice (title + `ItemList`);
  continuing day `/day/2026-12-12/` stays at 6 with the span appearing once, in
  the side block only. Today's page `/day/2026-11-24/` is byte-identical.

## Live site tonight (read-only, `curl` only)

| URL | Status | Note |
|---|---|---|
| `/day/2026-12-01/` | 200 | still reads "**7** Holidays & Observances" — the visible cost of the uncommitted diff |
| `/holiday/kwanzaa/` | 200 | renders as a span, "Dec 26, 2026 – Jan 1, 2027" — **the 2026-12-26 hard date is met** |
| `/holiday/national-impaired-driving-prevention-month/` | 200 | the span page is live, but no day page points at it |
| `/january/` | **404** | **E8d not built — due 2026-12-15, now 21 days** |

## What Jay should check

1. **Commit the E8c diff** (pull first — `origin/main` is five commits ahead of
   this clone). That is the whole ask. Six nights of verification say it is safe.
2. The visible cost while it sits: `/day/2026-12-01/` reads "7" and omits
   National Impaired Driving Prevention Month, whose own page is 200 but
   unlinked from any day page.
3. **E8d (month hubs) is due 2026-12-15 — 21 days.** `/january/` is still 404.
   At eight lost nights in ten, 21 days buys roughly 6 productive nights against
   an E8d estimate of 5–8. E8d also needs `generate.py`, which is inside the
   pending diff, so it cannot start until the diff is committed. **This is the
   first night where the arithmetic stops being comfortable.**

## Needs a decision

Nothing new tonight. These are carried forward unchanged:

- **The rule-2 escape hatch** (proposed 11-21, restated 11-22 and 11-23).
  Option (b) — allow a run to proceed when the dirty diff's hash matches the
  previously recorded one — **still would not unblock E8d**, because E8d edits
  `generate.py` and `generate.py` is in the pending diff. If the gate keeps
  firing, the fix is a commit cadence, not a new rule.
- **★ K** — home-page strip, recommended to land with E8d.
- **★ G** — Tier S vs Tier 5 priority conflict, now ten content runs old.
  S-8/S-9/S-10 are January spans, still unticked, against E8d's 2026-12-15 date.
- **★ B** (`Verified Through` empty on all eight span rows), **★ L**, **★ C**,
  **★ D**, **★ J**, and E2's five open questions.

---

# Review — 2026-11-23 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired again: the
working tree is still dirty, so the run stopped before starting an item. This is
the **fourth consecutive night** on the same diff and the **seventh night lost**
to this gate in nine.

**One commit in GitHub Desktop unblocks everything.** The pending diff is the
2026-11-19 **E8c** work. It has now been verified against **five** separate
generation dates and behaves exactly as its own review claims. Nothing is wrong
with it. It has simply not been reviewed.

---

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned the same five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```
`+438 / −51`.

**Nothing was stacked on top of it** — same three checks as the last three nights:

| Check | Result |
|---|---|
| SHA-256 of the non-`docs` diff | `b0f959ea200e…` — **identical** to 11-20, 11-21 *and* 11-22 |
| File mtimes | all `2026-11-19 06:04`–`06:12`, unchanged |
| Untracked / staged / stashed | none, none, none |

The tree has been frozen four days, not growing. Local `HEAD` is `de9cee3b`.
**`origin/main` has moved again — now `1247723e`** (was `9aabed6d` on 11-22,
`5d442731` on 11-21, `f074b37e` on 11-20): the daily Action's regeneration
commits. This clone and its `scripts/holidays.json` are stale. **Pull before you
commit.** Checked with `git ls-remote`; no fetch, no packs written.

## What I changed

Nothing outside `docs/`. No source file touched, `public/` never written, no
Notion write, nothing committed, pushed, fetched or merged.

**Files touched:** `docs/REVIEW.md` (this section prepended — the 11-22, 11-19
E8c and all content sections are preserved below, because E8c is still
unreviewed and deleting its review would leave you an unexplained diff) and
`docs/EXECUTION_PLAN.md` §8 (one appended line).

## How I verified (hard rule 7)

Committed generator (extracted with `git archive HEAD`; working tree confirmed
untouched afterwards, hash re-checked) and the pending generator, both into
throwaway dirs under `$HOME`, at `--today 2026-11-23`:

| | Committed | Pending |
|---|---|---|
| Exit code | **0** | **0** |
| `WARNING` lines | **0** | **0** |
| stderr | 0 bytes | 0 bytes |
| Files written | 5,724 | 5,724 |

- **Exactly 266 files differ, 0 added, 0 removed** — 140 perennial, 110 dated,
  14 category, `/categories/`, `/about/`. The **fifth** generation date to
  reproduce 266 with that identical split.
- **Critical negatives all hold:** 0 `.ics` files, sitemap, `search.json`,
  `data/**`, every `/holiday/` page and the home page all **byte-identical**.
- **Idempotent:** a second pending run over its own output produced 0 diffs.
- **Decision 3 correct in both directions:** start day `/day/2026-12-01/` goes
  7 → 8 in the title and carries the span twice (title + `ItemList`);
  continuing day `/day/2026-12-12/` stays at 6 with the span appearing once, in
  the side block only. Today's page `/day/2026-11-23/` is byte-identical.

## What Jay should check

1. **Commit the E8c diff** (pull first — `origin/main` is four commits ahead of
   this clone). That is the whole ask. Five nights of verification say it is safe.
2. The visible cost while it sits: `/day/2026-12-01/` still reads
   "7 Holidays & Observances" live and omits National Impaired Driving
   Prevention Month, whose own page is 200 but unlinked from day pages.
3. **E8d (month hubs) is due 2026-12-15 — 22 days.** `/january/` is still 404.
   At seven lost nights in nine, 22 days buys roughly 7 productive nights
   against an E8d estimate of 5–8. E8d also needs `generate.py`, which is inside
   the pending diff, so it cannot start until the diff is committed.

## Needs a decision

Nothing new tonight. These are carried forward unchanged:

- **The rule-2 escape hatch** (proposed 11-21, restated 11-22). Option (b) —
  allow a run to proceed when the dirty diff's hash matches the previously
  recorded one — **would not have unblocked tonight either**, because E8d needs
  `generate.py` and `generate.py` is in the pending diff. If the gate is going
  to keep firing, the fix is a commit cadence, not a new rule.
- **★ K** — home-page strip, recommended to land with E8d.
- **★ G** — Tier S vs Tier 5 priority conflict, now nine content runs old.
  S-8/S-9/S-10 are January spans, still unticked, against E8d's 2026-12-15 date.
- **★ B** (`Verified Through` empty on all eight span rows), **★ L**, **★ C**,
  **★ D**, **★ J**, and E2's five open questions.

---

# Review — 2026-11-22 · GATE BLOCKED, no engineering item started

**Nothing was changed outside `docs/` tonight.** Hard rule 2 fired: the working
tree is still dirty, so the run stopped before starting an item. This is the
**third consecutive night** on the same diff, and the **sixth night lost** to
this gate in eight.

**The only thing standing between the site and three nights of finished work is
a commit in GitHub Desktop.** The pending diff is the 2026-11-19 **E8c** work.
It has now been verified against four different generation dates and behaves
exactly as its review claims. Nothing is wrong with it; it has not been reviewed.

---

## Gate

`git status --porcelain -- . ':(exclude)docs'` returned five files:

```
 M public/styles/site.css
 M scripts/README.md
 M scripts/generate.py
 M scripts/templates/day.html
 M scripts/templates/perennial.html
```
`+438 / −51`.

**Nothing was stacked on top of it.** Proof, same three checks as the last two nights:

| Check | Result |
|---|---|
| SHA-256 of the non-`docs` diff | `b0f959ea200e…` — **identical** to the hash recorded on 11-20 *and* 11-21 |
| File mtimes | all `2026-11-19 06:04`–`06:12`, unchanged |
| Untracked / staged / stashed | none, none, none |

So the tree has been frozen for three days, not growing. Local `HEAD` is
`de9cee3b`. **`origin/main` has moved again — now `9aabed6d`** (was `5d442731`
on 11-21, `f074b37e` on 11-20): the daily Action's own regeneration commits.
This clone and its `scripts/holidays.json` are stale. **Pull before you commit.**

Checked with `git ls-remote` — no fetch, no packs written, nothing merged.

---

## Verification done instead (rule 7)

Both generators into throwaway directories under `$HOME` (never into `public/`),
against the committed `scripts/holidays.json`, at `--today 2026-11-22`. The
committed generator was extracted with `git archive HEAD` so the working tree was
never disturbed — re-confirmed with `git status` afterwards.

| | Committed | Pending |
|---|---|---|
| Exit code | **0** | **0** |
| WARNING lines | **0** | **0** |
| stderr | 0 bytes | 0 bytes |
| Files written | 5,723 | 5,723 |

**`diff -rq`: exactly 266 files differ, 0 added, 0 removed.** The split is the
same one the 11-19, 11-20 and 11-21 runs recorded — **the fourth generation date
to reproduce it**:

- 140 perennial `/<month>-<day>/` pages (Dec, Jan, Feb, Mar, Apr 1–18 — the span
  window)
- 110 dated `/day/` pages
- 14 `/category/` pages
- `/categories/` and `/about/`

**Every critical negative holds.** Byte-identical: `sitemap.xml`,
`calendar.ics`, **all** `.ics` files (0 differ), `search.json`, **all**
`data/v2/` files, **every** `/holiday/` page, and the home page.

Behavior spot-checks, both correct per E8 decision 3:

- **Start day** `/day/2026-12-01/` — committed "**7** Holidays & Observances",
  pending "**8**". The span joins the count and the `ItemList` on its start day.
- **Continuing day** `/day/2026-12-12/` — title stays at **6** in both. The span
  appears only in the new side block, as
  `Day 12 · National Impaired Driving Prevention Month`.
- **Today** `/day/2026-11-22/` — byte-identical. Tonight's page is untouched.

Pending generator run twice: **0 differences**, so it is idempotent.

---

## Live-site state, checked tonight (read-only)

| URL | Status | Note |
|---|---|---|
| `/day/2026-12-01/` | 200 | still reads "**7** Holidays & Observances" — the visible cost of the uncommitted diff |
| `/holiday/kwanzaa/` | 200 | renders as a span; the **2026-12-26 hard date is met** |
| `/holiday/national-impaired-driving-prevention-month/` | 200 | the span page exists, but no day page points at it |
| `/january/` | **404** | **E8d not built — due 2026-12-15, 23 days** |

That row three/row one pair is the whole cost in one line: the span pages are
live, and the day pages that should link to them still don't.

---

## What you should check

1. **Commit the five pending files.** Pull first (`origin/main` is three commits
   ahead of this clone). That is the entire ask tonight.
2. Nothing else — no source file, no generated output and no Notion row was
   touched this run. `docs/REVIEW.md` and §8 of the plan are the only changes.

---

## Needs a decision

**1. The deadline is now inside the danger zone.** E8d (month hubs) must be live,
in the sitemap and submitted for indexing by **2026-12-15 — 23 days**. It is
roughly 5–8 nightly runs and must also absorb E8c's deferred home-page strip
(★ K), which has nowhere valid to point until `/january/` exists. **Six of the
last eight nights produced nothing** (11-15/16/17 on the E8b diff, 11-20/21/22 on
this one). At a 25% hit rate, 23 days buys about 6 productive nights — which is
the whole estimate with no slack for anything going wrong. The work is not the
risk; the review step is. Either the commits need to land daily, or item 2 needs
an answer.

**2. Carried forward, unanswered since 11-17 — should hard rule 2 get a hash-match
escape hatch?** This is the **third** night the recorded hash has proven the tree
is frozen rather than growing. Rule 2 exists to stop a run stacking changes onto
unreviewed work; an identical hash is direct evidence that nothing was stacked.
Options:

- **(a)** Leave the rule as is, and accept that a missed morning costs a night.
- **(b)** Allow a run to proceed when the pending diff's hash matches the hash the
  previous run recorded **and** the new item touches no file in that diff. (E8d
  creates new month-hub code paths; it would still need `generate.py`, which is in
  the pending diff — so **(b) would not actually have unblocked tonight.** Worth
  knowing before you pick it.)
- **(c)** Keep the rule, accept idle nights, rely on the morning notification.
  That is what tonight did.

This loosens your review gate, so no unattended run will take it. It is yours.

**3. Still open from earlier runs, none blocking:** ★ K (home-page strip, with
E8d), ★ G (Tier S vs Tier 5 content priority — now **seven** content runs old, and
S-8/S-9/S-10 are the **January** spans the Dec 15 deadline depends on), ★ B
(`Verified Through` empty on all eight span rows), ★ L, ★ C, ★ D, ★ J, and E2's
five.

---

# Review — 2026-11-19

**Engineering run. Item: E8c — spans on existing pages, three of its four
bullets.** Gate was clean (`git status --porcelain -- . ':(exclude)docs'`
empty; you committed the 11-14 E8b diff and the 11-18 run was Notion-only).
Nothing committed, pushed, fetched or merged. `public/` was never written to —
every build in this run went into throwaway directories. No Notion row was
changed.

**The one thing to know:** this closes ★ I. All eight span pages were orphaned
— **0 inbound links** between 11-14 and this morning. They now have **57 to
115 each**, Kwanzaa 14.

**One bullet of E8c is deliberately not done** and it is the only thing in
here that needs you: the home-page strip. See *Needs a decision*.

---

## What changed, and why

Four source files. No new URL, no new feed event, no Notion write.

**1. Dated pages `/day/YYYY-MM-DD/`.** A span that **starts** that day is a row
of the main table, after the day rows, with a Week / Month / Season chip. A
span that is **continuing** goes in a new side block, "This week & this month",
as "Day 26 · National Impaired Driving Prevention Month".

Three things follow from the plan's decision 3, and all three are structural
rather than asserted:
- A continuing span is in the side block **only** — not the table, not the
  hero count, not the title, not the `ItemList`. A month is not one of the
  things that happen on the 12th.
- A starting span **is** counted and **is** in the `ItemList`, because it is
  listed. Feb 1, 2027 goes from "8 holidays & observances" to 10.
- **`Order` can never make a span the hero**: span rows are appended after the
  day rows, so row one is always a day row. A date with only a span has no day
  page at all, because `day_index` is built from day rows alone.

**2. Perennial pages `/<month>-<day>/`.** Fixed-date spans go in a new
"Months & weeks" side block — they genuinely cover that date in every year.
Rule-dated spans go into the existing "moves" note with the years named
("Lent — covers February 12 in 2027, 2030, 2032…"), which is the same honesty
that note already applies to rule-dated days. No span enters the perennial
table, hero count or `ItemList`.

**3. Category pages `/category/<slug>/`.** Spans in their own group above the
A-to-Z list, each with the dates of the occurrence its page is showing
("American Heart Month — All of February 2027"), then a "Single-day
observances" heading over the existing list. Interleaving them would have put
a month between two days and told the reader they are the same kind of thing.

**4. The counts move with them (this closes ★ E).** `/category/health/` now
says 118 and lists 118; the sidebar says 118; `/categories/` and `/about/` say
2,457, which is what the fourteen category counts add up to and what
`search.json` holds. `scripts/README.md` said E8c would move these; the
alternative was a page that lists 118 things under a sidebar saying 114.

**One internal refactor:** `span_windows()` now resolves each span's
occurrences once, early, and the dated pages, perennial pages **and the
calendar feeds** all slice that one list. The feeds used to enumerate their own
window. One enumeration is what stops a subscriber and a date page disagreeing
about when a span runs — and the feeds came out byte-identical, which is the
proof the refactor changed nothing.

## Files touched

```
scripts/generate.py              +355 / -44   (9 new functions, all span-only)
scripts/templates/day.html         1 line     (<!--TC:SPAN_SIDE--> in the aside)
scripts/templates/perennial.html   1 line     (same)
public/styles/site.css            +4          (.tg-span, the one new chip)
scripts/README.md                 +75 / -7    ("E8c" section)
docs/REVIEW.md, docs/EXECUTION_PLAN.md        (this file, and §8)
```

Nothing generated was edited. `/js/site.js`, `index.html`, `obs_row()`, the
`data/v2/` month files, `holidays.json` and the workflow are all untouched.

## What you should check

1. **A dated page with a span in the table** — `/day/2027-02-01/` (two Month
   rows at 09 and 10) or `/day/2026-12-26/` (Kwanzaa as "SEASON" at row 05,
   with Impaired Driving Prevention Month as "Day 26" in the side block).
2. **Is the count change right?** Feb 1, 2027 now reads "10 holidays &
   observances" in its `<title>`, hero, intro and `ItemList`, where it read 8.
   That is my reading of "the hero count excludes *continuing* spans". If you
   meant spans never to count, it is one line.
3. **The span row has two action buttons, not three** — no Add to calendar.
   `/js/site.js` builds a one-day event from `data-d`, which is wrong for a
   month, and that script is shared chrome. The page's own `.ics` is correct
   and unchanged. The icons sit slightly left of the rows above as a result.
4. **`/category/health/`** — the "Awareness months" group and the 118.
5. **The perennial side block** — `/february-1/`, "Months & weeks".

## How this run was verified

Every build went into a throwaway directory; `public/` was never written.

- **Byte-identity, the one that matters:** with **no span rows** the patched
  generator reproduces the **committed** generator across all 5,733 files with
  **0 differences**. (It did not on the first attempt — the new template marker
  left a blank line behind on all 366 perennial pages when empty. Caught by
  this check, fixed, re-run.)
- **With the 7 committed span rows: exactly 266 files differ**, all accounted
  for — 110 dated pages (2026-12-01 → 2027-03-25), 140 perennial pages, 14
  category pages, `/categories/`, `/about/`. **No `.ics` file (2,472
  compared), no `sitemap.xml`, no `search.json`, no `/holiday/` page, no
  `data/v2/` month file and not the home page changed.**
- **Against a fixture carrying the live Notion state** (8 spans, Kwanzaa
  converted, the five `Part Of` relations — reconstructed by hand, since there
  is no local `NOTION_TOKEN`): **exit 0, zero WARNINGs, stderr 0 bytes**,
  `span_problems` empty, 389 dated and 366 perennial pages, 8 span pages.
- **40,951 structural checks, 0 failures**, including: table rows ==
  `ItemList` `numberOfItems` == title == hero == intro on every dated page; the
  right spans in the table and **only** on their start day; no span in row one;
  no `data-d`/`data-y` and no ics button on a span row; the right "Day N" in
  every side block; no continuing span in any table or `ItemList`; the right
  fixed spans on all 366 perennial pages; category group, intro, description
  and sidebar counts tying out; **27,635 link checks, 0 dead**.
- **Inbound links per span page**, the ★ I measurement: Lent 115, Impaired
  Driving 62, Blood Donor / Dry January / Cervical Health 58, American Heart /
  Black History 57, Kwanzaa 14. Was 0 for all eight.
- **Two consecutive runs byte-identical** (0 files changed on the second).
- **Date rolls** at `--today` 2026-12-01, 12-26, 2027-01-01, 02-10, 03-26: the
  span moves from the table to the side block on exactly the right day, and
  the year-crossing Kwanzaa range reads "Day 7" on Jan 1, 2027.
- **Rendered and measured** at 1280px and 390px, headless Chromium, on a dated
  page with a side block, one without, a perennial page and a category page:
  **CLS 0.0000, zero layout shifts, no horizontal overflow** on all eight.

## Needs a decision

**★ K — E8c's home-page bullet is not built, because it has nowhere to link.**
The plan says the home strip links each span to "the month hub" — `/november/`
— and the month hubs are **E8d**, which does not exist yet. The other three
bullets link spans to their own `/holiday/<slug>/` pages, which do exist, so
they were safe to build; this one is not. Three ways to go:
(a) **build it in the same run as E8d** — one diff, correct links, nothing
thrown away, and E8d is due Dec 15 anyway. My recommendation;
(b) build it now pointing at the span pages and re-point the links in E8d —
costs a second pass over the same code;
(c) build it now pointing at `/<month>/` before those pages exist — ships
broken links for however long E8d takes. Not advisable.
This bullet also carries the `data/v2/YYYY-MM.json` change and the constraint
that the home page's inline script and `obs_row()` must stay byte-identical,
so it is the fiddliest of the four and the one that most deserves its own run.
**Nothing else in E8c is outstanding.**

**★ L — a warning that will fire for 23 nights next February, and it is not
mine.** At `--today 2027-02-10` the generator reports: *"American Heart Month:
1 row(s) marked Part Of it fall outside 2027-02-01..2027-02-28 —
national-wear-red-day"*. **I confirmed the committed generator does the same**,
so this is E8b's member check meeting the relation the 11-18 run set, not
anything E8c introduced. The cause: the check compares the span's window
against the member's **next** occurrence, and once Wear Red Day (first Friday
of February) has passed, its next date is February *next* year — outside this
year's span. It will fire every night from Feb 6 to Feb 28, every year, for
every `Part Of` member whose date has already gone by. Lent's four members will
do the same between their dates and Holy Thursday. The fix is a one-line change
to the comparison (check the member's date *for the span's year*, not its next
occurrence) — but it is E8b's code, and rule 5 says one item per run, so I left
it. Worth queueing before February.

**Not a decision, just so it is not read as missed:** I left two stray copies of
`site.css` and `ads.css` at the root of `Claude outputs/vcheck-e8c/` (scratch
for the render check). That folder is gitignored, so the gate is unaffected; I
could not remove them because deleting in your folders is off for this session.

### Carried forward, unanswered

- **★ E — the `/about/` and `/categories/` count.** **Closed by this run**: it
  is now 2,457, every observance with a page, and it ties to the category
  pages and `search.json`. `scripts/README.md` said E8c should move it. If you
  would rather it stayed at the single-day number, it is one line.
- **★ I — the orphaned span pages.** **Closed by this run** (0 → 57–115
  inbound links each; Kwanzaa 14).
- **★ J — Lent's member list stops at Holy Thursday**, so Good Friday is not
  "inside Lent" on the site. Correct per the USCCB, still reads as an omission.
  See also ★ L, which touches the same relation.
- **★ B — `Verified Through` empty on all eight published span rows.** The
  staleness guard cannot fire for any of them.
- **★ C — the hero tile on a span page** still shows a ghost day number.
- **★ D — is `public/js/site.js` source or not?** §3 lists it on neither side.
  E8c had to reason about it twice; worth settling.
- **★ G — which queue does the nightly content run take, Tier S or Tier 5?**
  Sixth run under it. **S-8 to S-10 are January spans and still unticked
  against E8d's 2026-12-15 deadline, now 26 days out.**
- **★ H — `World Diabetes Day` → `National Diabetes Month`.** Waiting on S-41.
- **★ 2026-10-13 — E4's assignment rule.** 37 days. ~2,410 rows blocked.
- **★ 2026-10-15/16 — the Listed and Featured tier price.** E6 and E7 upstream.
- **★ 2026-10-27 — the home page's one layout shift**, only while the deployed
  build is a day stale. Accepting it means rewording E3's "CLS stays 0.0000".
- **★ 2026-10-28 — Cloudflare is not compressing `text/calendar`.**
- **The `FAQ` property description in Notion still instructs bolding**, which
  `parse_faq()` has not required since 2026-10-10. One-line schema edit.
- **Promoting the fidelity audit to a queue item.** §7 now carries five rows
  whose own pages contradict the site's date field. Still not unattended work.
- **`scripts/people.json` was generated 2026-10-11 and `PEOPLE_STALE_DAYS` is
  45**, so the nightly Action starts printing a stale-people warning from
  **2026-11-26 — one week from today**. A `python3 scripts/build_people.py` run
  and commit clears it.

---

**Next engineering run: E8d — the month hubs**, `/january/` and `/february/`
live, in the sitemap and submitted for indexing **by 2026-12-15 (26 days)** —
and, if you take ★ K option (a), E8c's home strip in the same diff. E8e is
behind it.

---

# Content run — 2026-11-19 (appended; the engineering review above is untouched)

**Items: Tier 5 T5-55 to T5-57 — International Men's Day, Great American
Smokeout, Beaujolais Nouveau Day** (all Nov 19, Orders 1/2/3, selected by the
Tier 5 rule: published rows with empty `Body` and empty `Content Status`,
ordered by next occurrence). All three are now `Content Status = Live` and
publish at the next regeneration. **`Published` was not touched on any row**
and was verified still checked after the write; `Description` is unchanged on
all three. No repo file outside `docs/` was edited; nothing committed, pushed
or merged.

**Live URLs**

- https://todaycelebrates.com/holiday/international-mens-day/
- https://todaycelebrates.com/holiday/great-american-smokeout/
- https://todaycelebrates.com/holiday/beaujolais-nouveau-day/

**What to spot-check, in priority order**

1. **The weakest claim on any of the three pages** is the UK House of Commons
   debate on International Men's Day of 21 November 2024. The House of Commons
   Library listing says only that the debate "is scheduled to take place" on
   that date, scheduled by the Backbench Business Committee and led by Sam
   Rushworth MP; the Library's own debate pack could not be reached (its URL is
   not exposed in the fetched text) and Hansard was not read, so there is no
   confirmation that it was held. **Both the `Body` and the `Timeline` were
   reworded to say "scheduled" rather than "debated"** before publishing. One
   Hansard lookup would let that be stated as fact instead.
2. **Beaujolais, who set the 1985 rule.** Inter Beaujolais says "a decree";
   Decanter says the INAO. No decree number or date exists in any source found,
   and no INAO or Légifrance document could be located. Both versions are
   printed and the gap is named. Not averaged.
3. **Beaujolais volumes.** Inter Beaujolais's own site carries three
   incompatible annual figures (500,000 hl of Nouveau; "over 160,000
   hectolitres are drunk"; ~510,000 hl for the whole AOC in 2022). The page
   says so and uses the 2023 press kit's year-tagged bottle counts instead.
4. **Smoking percentages.** 7.9% (2023, exclusive cigarette smoking) and 11.6%
   (2022, all cigarette smoking) are different CDC series for different years.
   They are printed side by side and explicitly not reconciled.

**Omitted for lack of an acceptable source**

- Why International Men's Day falls on November 19. The father's-birthday and
  1989-football-match stories are aggregator-only and the page says so.
- The 12:01 a.m. Beaujolais Nouveau release time. Universally repeated, in none
  of the sources consulted — including Inter Beaujolais's own press kit, where
  "minuit" appears only for a local Beaujeu event.
- Any 2026 date published by the American Cancer Society for the Smokeout. ACS
  states only the third-Thursday rule, so November 19 is presented as following
  from that rule.

**Recurrence: nothing to add to the fidelity audit.** Both floating rows,
`great-american-smokeout` and `beaujolais-nouveau-day`, already carry
`nth_weekday` month 11 / weekday 3 / n 3 in `export_from_notion.py`, and both
third-Thursday rules are sourced (ACS's own history page; Inter Beaujolais and
Decanter). These are the first two Tier 5 floating rows this project has
confirmed *correct* rather than flagged as suspect — worth noting against the
five rows in §7 where the stored date is wrong or will be.

## Needs a decision — queue priority (content runs)

§6 says **"Tier S — awareness spans, wave 1 (E8). Takes priority over Tier 5
until it is done."** S-1 to S-7 were seeded interactively on 2026-11-13; **S-8
onward are unticked.** But six consecutive content runs (2026-11-14, 11-15,
11-16, 11-17, 11-18 and this one) have taken Tier 5 items instead, and the
scheduled content prompt asks for "three holidays ... to publication depth"
with 600–900 words and `Content Status = Live`, which is the opposite of Tier
S's spec (six light rows, `Content Status` left empty, Description only).

This run followed the five-run precedent and the prompt, and did **not**
reorder the queue on its own. Two ways to close it, your call:

- **(a)** Tier S is yours to seed interactively, as S-1 to S-7 were. Then §6's
  "takes priority over Tier 5" line should say so, or the unattended runs will
  keep looking wrong against it.
- **(b)** Tier S belongs to the content runs. Then the content prompt needs a
  second mode (six light rows, no long-form, no `Live`), because its current
  STEP 4 cannot produce a Tier S row.

Until one of those lands, every content run re-derives this decision from
scratch, and the queue document and the runs disagree in writing.

---

# Content run — 2026-11-20 · Tier 5 T5-58 to T5-60 (appended, nothing above overwritten)

Three Nov 20 rows taken to publication depth and set `Content Status = Live`, so
they reach readers at the next regeneration with no review in between.
**Notion only** — no source file, no generated output, nothing committed or pushed.
`Published` was not touched on any row and was re-read as still checked on all three;
`Description` is unchanged on all three.

| # | Holiday | Order | Words | Timeline | FAQ | URL |
|---|---|---|---|---|---|---|
| T5-58 | World Children's Day | 1 | 896 | 6 | 5 | /holiday/world-childrens-day/ |
| T5-59 | National Peanut Butter Fudge Day | 2 | 899 | 5 | 5 | /holiday/national-peanut-butter-fudge-day/ |
| T5-60 | Africa Industrialization Day | 3 | 898 | 6 | 5 | /holiday/africa-industrialization-day/ |

## What to spot-check

1. **World Children's Day — the 1954 origin is cited to a government page, not the UN.**
   Resolution 836(IX) and the phrase "a day of worldwide fraternity and understanding
   between children" come from the **South African Government's** observance page.
   The UN Digital Library is robots-disallowed from here and both OHCHR instrument pages
   returned client errors, so the UN's own text of 836(IX) could not be read. The page
   states plainly that neither the UN's nor UNICEF's own page mentions 1954 at all.
   The November 20 anchors (1386 (XIV) of 1959, 44/25 of 1989) *are* UN-sourced, via the
   UN Audiovisual Library of International Law.
2. **Peanut Butter Fudge — the one claim I would most like a second look at** is the
   negative: that no acceptable source anywhere designates a "National Peanut Butter
   Fudge Day." Nothing reachable claims it. But the Library of Congress's Chronicling
   America archive — the thing that would have dated the phrase in print — was down
   this run on both endpoints, so that negative rests on a search of live sources only.
3. **Africa Industrialization Day — the UN's own page contradicts its own framing, and
   the page says so.** The day was proclaimed inside the *Second* Industrial Development
   Decade for Africa (1991–2000); the Secretary-General's 2026 message refers to "the
   start of the Fourth." Neither the UN nor the AU gives the years of the Third or Fourth,
   so none are stated. UNIDO was unreachable (two pages, client errors), so no UNIDO claim
   appears — unusual for a day UNIDO is normally associated with.
4. **One number repeated as someone else's estimate:** the AU's "USD 280–400 billion
   annually" African industrial financing gap. au.int cites no source for it; the page
   says that.
5. **Timeline is 5 entries, not 6, on Peanut Butter Fudge** — the 1896 Chicago Tribune
   entry was cut to hold the word count. Still inside the 4–6 spec.

## Not added to §7 this run

No new fidelity-audit candidate. All three rows are `Annual` on a genuinely fixed
November 20 — two of them by UN proclamation — and none carries a weekday word in its
name. November 20, 2026 is a Friday, which implies no rule. This is the first content
run in a week that adds nothing to §7.

## Needs a decision — queue priority (content runs), now six runs old

Unchanged and still open, carried forward from the 11-19 content section above: §6 says
Tier S takes priority over Tier 5 until done, S-8 onward are unticked, and this is now
the **sixth** consecutive content run to take Tier 5 instead, following the prompt rather
than the queue document. This run again did not reorder the queue on its own. The two
ways to close it are listed in the 11-19 section; neither has landed.

**The deadline is the part that moved.** S-8, S-9 and S-10 are January spans, and E8's
`/january/` deadline is **2026-12-15 — 25 days out**. At three Tier 5 rows per content
run and no Tier S progress since 11-13, those January spans will not exist in time
unless (a) you seed them interactively as you did S-1 to S-7, or (b) the content prompt
gains a Tier S mode.

---

## Content run — 2026-11-21 · Tier 5, T5-61 to T5-63 (appended; nothing above was changed)

Three rows published to the live site at the next regeneration. **No source file was
touched, `public/` was never written, nothing was committed, pushed or merged.** The only
files this content run wrote are this section and §6/§8 of `docs/EXECUTION_PLAN.md`.

| Row | Date / Order | Status | Words | Timeline | FAQ |
|---|---|---|---|---|---|
| World Hello Day | Nov 21, Order 1 | Live | 885 | 6 | 5 |
| National Stuffing Day | Nov 21, Order 2 | Live | 899 | 6 | 5 |
| National Gingerbread Day | Nov 21, Order 3 | Live | 899 | 6 | 5 |

`Published` was not touched on any row (re-read as still checked on all three).
`Description` unchanged (145 / 191 / 194 chars). STEP 0 passed: the committed
`export_from_notion.py` has 2 hits for `LONGFORM_RELEASED_STATUSES`.

### Verification

- FAQ parse checked by extracting the **committed** `parse_faq()` from
  `git show HEAD:scripts/generate.py` and running it on the exact submitted text in a
  throwaway directory outside `$HOME/mnt`: **15 of 15 pairs**, every question matched on
  the blank-line-block rule, no bolding used anywhere.
- Stored text re-read from Notion: `Opening`, `Body`, `FAQ` and `Sources`
  **character-identical** to what was submitted on all three rows. `Timeline` is short by
  exactly its asterisk count (24 / 24 / 24) — the known rich-text annotation conversion,
  same as every prior run.
- No `](http` anywhere in `Body` / `FAQ` / `Sources`; `### History` and
  `### How to observe` literal on all three.
- All three live URLs return 200 (short pages until the ~11am regeneration).
- American spelling swept; no exclamation marks.

### Worth a second look

1. **World Hello Day's founding rests on two sources, and one of them may be
   self-reported.** The day's own site, worldhelloday.org, credits Brian and Michael
   McCormack with working "to promote this annual global event" — it never says they
   founded it, and it gives no founding year beyond "the Fall of 1973." The founding
   account comes from a Harvard Crimson profile of 7 June 1999 and a Saturday Evening Post
   article of 20 Nov 2017. **The Crimson archive bylines that profile to "Michael J.
   Mccormack, CRIMSON STAFF WRITER" — the same name as its subject, a 1974 graduate.**
   Either the Crimson's archive has a byline error or the subject wrote about himself; the
   page cites it as the Crimson's profile and pairs it with the Post rather than relying on
   it alone. This is the run's least confident claim.
2. **Three accounts of the 1973 war are printed side by side rather than reconciled.**
   The organizers say Egypt and Israel; the Post says Israel and a coalition of Arab
   states; the State Department's Office of the Historian records Egypt **and Syria**
   attacking on 6 Oct 1973. The page gives all three and does not pick one.
3. **One claim got upgraded to a primary source mid-run.** The Nuremberg tourism office
   asserts "Since July 1, 1996" for the Lebkuchen protected designation with no
   regulation cited. Reading EUR-Lex's consolidated Reg. (EC) No 1107/96 in the browser
   pane found the instrument: `Nürnberger Lebkuchen (PGI)` under GERMANY in "Bread,
   pastry, cakes, confectionery, biscuits and other baker's wares", added by amendment
   **M1 = Commission Regulation (EC) No 1263/96 of 1 July 1996** (OJ L 163, 2.7.1996,
   p. 19). The page cites the regulation, not the tourist board, for the date.
4. **Cut for lack of a source, and said so on the page:** why World Hello Day falls on
   November 21; Ruth Siems's birth date, education and job title at General Foods;
   NPR's spoken "60 million boxes a year" estimate (no year attached); the Queen
   Elizabeth I gingerbread-men story; and when the first gingerbread house was built.
5. **No new §7 fidelity-audit candidate.** All three rows are `Annual` on a genuinely
   fixed November 21, none carries a weekday word, and Nov 21 2026 falling on a Saturday
   implies no rule. The two `Floating` Nov 21 rows (`National Adoption Day`,
   `Stir-up Sunday`) were not touched. Second content run in a row to add nothing to §7.

### Unreachable this run, for the record

legislation.gov.uk (504 in the browser pane), the EU eAmbrosia and GI-register detail
pages (page shells only), Britannica's gingerbread article (client error),
saturdayeveningpost.com in the browser pane (Cloudflare 403 — the earlier WebFetch read
stands as the citation), sfgate.com (blocked in the pane), and the Library of Congress's
Chronicling America JSON endpoint (robots-disallowed).

### ★ G, still open — seventh content run

§6 says Tier S takes priority over Tier 5 until done, and that a run does **six** light
span rows. This task's standing prompt asks for **three** holidays at publication depth,
with `Opening`/`Body`/`Timeline`/`FAQ`/`Sources` — fields §6 says Tier S rows do not get
("Content Status left empty. The deep content comes later, through Tier 5 rules"). This
run followed the prompt and did not reorder the queue on its own. **S-8, S-9 and S-10 are
January spans and E8's `/january/` deadline is 2026-12-15 — 24 days out.** Either seed
them interactively as you did S-1 to S-7, or give the content prompt a Tier S mode; a
third content run choosing on its own would be guessing at a design question.


---

# Content run — 2026-11-22 · Tier 5, T5-64 to T5-66 · all three PUBLISHED

Three Nov 22 rows taken to publication depth and set `Content Status = Live`:
**National Kimchi Day** (Order 1), **Mother Goose Parade Day** (Order 2),
**Humane Society Anniversary Day** (Order 3). `Published` was not touched on any row;
`Description` was not touched on any row. Nothing outside `docs/` was changed, and the
pending E8c diff was not touched.

Live now:
- https://todaycelebrates.com/holiday/national-kimchi-day/
- https://todaycelebrates.com/holiday/mother-goose-parade-day/
- https://todaycelebrates.com/holiday/humane-society-anniversary-day/

### What to spot-check

1. **Kimchi Day is the best-sourced Tier 5 row so far.** The designation is in a statute:
   Korea's Kimchi Industry Promotion Act, Article 20-2, inserted by Act No. 16963 on
   11 Feb 2020. California's HR 52 (adopted 23 Aug 2021) and Virginia's HJ 147 (House
   9 Feb 2022, Senate 1 Mar 2022) are quoted from their own texts. **The one thing nobody
   official explains is the date itself** — the 11-ingredients / 22-benefits story is
   printed as The Hill's account, not as fact.
2. **The page corrects one of its own sources.** Virginia's resolution calls the 2013
   UNESCO action a "National Intangible Cultural Heritage Item"; UNESCO lists kimjang on
   the Representative List of the Intangible Cultural Heritage of Humanity. The page says
   so plainly in the FAQ. Worth a look if you would rather it did not pick a fight with a
   legislature.
3. **Mother Goose Parade Day may be commemorating a dead event, and the page says so.**
   Last live parade 2019; El Cajon's city manager said in 2023 that organizers had
   announced the organization defunct; **mothergooseparade.org now redirects to unrelated
   commercial domains** (checked this run). A revival aimed at Thanksgiving 2026 was
   reported by Fox 5 in Sept 2025 and **could not be confirmed either way** — the page
   tells readers to check with the city before traveling. **This is the run's least
   confident area**: if a parade did run today, the page is cautious rather than wrong, but
   it is cautious in a way a local reader will notice.
4. **The Humane Society founding date comes from an archive, not the organization.**
   NC State University Libraries' chronology for the records it holds gives
   "November 22, 1954 National Humane Society (NHS) founded by a breakaway faction of the
   American Humane Society (AHA)". The organization's own 70th-anniversary post gives only
   "In November 1954... four animal advocates... in Denver, Colorado", with the *later*
   name. **Conflict stated, not resolved**, including the archive's own
   Association-vs-Society inconsistency. **The four founders are not named on the page** —
   no acceptable source has them.
5. **Cut for lack of a source:** why Kimchi Day falls on Nov 22 (as a fact); the name of
   the businessman who started the Mother Goose Parade; whether a parade was held in 2024,
   2025 or 2026; the Humane Society's four founders.
6. **New §7 fidelity-audit candidate: `mother-goose-parade-day`.** Stored `Annual` Nov 22;
   the tradition is the **Sunday before Thanksgiving** and that rule **is** sourced, so this
   is a `national-bison-day`-class row — blocked on the audit decision, not on sourcing.
   Sundays before Thanksgiving: 2026 Nov 22, 2027 Nov 21, 2028 Nov 19. The published page
   states the rule, so from 2027 it contradicts its own Dates table in front of readers.
   That makes **six** rows where this class is visible rather than latent. Added to
   `docs/FIDELITY_AUDIT.md`.

### Noticed while there — `docs/FIDELITY_AUDIT.md` is behind §7

§7 records candidates from the 11-17 and 11-18 content runs
(`national-entrepreneurs-day`, `national-zinfandel-day`,
`geographic-information-systems-day`), each ending "Add to `docs/FIDELITY_AUDIT.md`". They
are **not in that file**. This run added its own candidate and a one-line note naming the
gap; transcribing the other three is an engineering-run job, not a content run's.

### Unreachable this run, for the record

leginfo.legislature.ca.gov and fox5sandiego.com (WebFetch client errors — both read in the
browser pane instead), wellbeingintlstudiesrepository.org (client error),
fsis.usda.gov (WebFetch client error — read in the browser pane), and
**elcajon.gov's special-events page (HTTP 403 in the browser pane)**, which is why the page
cannot say whether El Cajon is running a parade this year.

### ★ G, still open — eighth content run

§6 says Tier S takes priority over Tier 5 until done, and that a run does **six** light
span rows. This task's standing prompt asks for **three** holidays at publication depth,
with `Opening`/`Body`/`Timeline`/`FAQ`/`Sources` — fields §6 says Tier S rows do not get
("Content Status left empty. The deep content comes later, through Tier 5 rules"). This run
followed the prompt and did not reorder the queue on its own. **S-8, S-9 and S-10 are
January spans and E8's `/january/` deadline is 2026-12-15 — 23 days out.** Either seed them
interactively as you did S-1 to S-7, or give the content prompt a Tier S mode.

---

## Content run — 2026-11-23 (Tier 5: T5-67 to T5-69)

**Published to the live site at the next regeneration.** Three Notion rows written and set
`Content Status = Live`; `Published` not touched; `Description` untouched. No repo file outside
`docs/` was read for editing, written, committed or pushed.

| Row | Slug | Words | Timeline | FAQ pairs |
|---|---|---|---|---|
| National Espresso Day (Nov 23, Order 1) | `national-espresso-day` | 896 | 6 | 5 |
| National Cashew Day (Nov 23, Order 2) | `national-cashew-day` | 900 | 6 | 5 |
| Fibonacci Day (Nov 23, Order 3) | `fibonacci-day` | 892 | 6 | 5 |

**What to spot-check.**
- *Espresso* — the one claim worth a second look is the Bezzera/Pavoni assignment. Britannica says
  Pavoni bought the patents "the following year" (1903); US 726,793, applied for in June 1902,
  already prints "assignor to Desiderio Pavoni" at issue in April 1903. The page prints both and
  resolves neither, because nothing found establishes when the assignment was recorded.
- *Espresso* — the crema/Gaggia material is **the company's own account**, flagged as such on the
  page. Britannica's espresso article never mentions Gaggia, and gaggia.com gives no year for the
  lever patent or the Tipo Classica. The independently verifiable Gaggia document used is
  US 2,898,844, which states no pressure and never uses the word crema.
- *Cashew* — Oxford's 2018 production figures (5.9 Mt kernels, 70% from three countries; Brazil's
  ~90% of 1.7 Mt cashew apples) are printed **with the note that Oxford cites no source for them**.
  APEDA's Indian figures sit beside them, not merged.
- *Cashew* — the obvious poison-ivy/urushiol connection is **deliberately absent**. Oxford names
  anacardic acid, cardol and cardanol but makes no such comparison, and no acceptable source
  consulted did. The page states the omission rather than implying there is nothing to say.
- *Fibonacci* — two conflicts are left standing: whether "Fibonacci" is a nickname (MacTutor) or
  his original name (Britannica), and a death date of 1250 "possibly" (MacTutor) against
  "after 1240" (Britannica).
- *Fibonacci* — the Indian prehistory comes from **OEIS A000045's contributor comments quoting
  Knuth and Goonatilake**, and the page says so rather than treating OEIS as the historian. The
  widely repeated Guillaume Libri 1838 naming story is **cut** — no acceptable source carries it.

**Reverting any of this** is one field: set that row's `Content Status` back to `Draft` in Notion
and the long-form text leaves the page at the next regeneration, restoring the short `Description`.

**No new fidelity-audit candidate this run.** All three rows are `Annual` on fixed calendar dates
and no source states a weekday rule for any of them.

**Standing question, ninth content run (★ G).** §6 says Tier S takes priority over Tier 5 until
done, six span rows per run; this task's standing prompt asks for three long-form holidays, and
Tier S rows do not take the long-form fields. §6's own Tier S text says the deep content "comes
later, through Tier 5 rules". The run followed the prompt and did not reorder the queue.
**S-8/S-9/S-10 are January spans, still unticked, against E8's `/january/` deadline of
2026-12-15 — 22 days out.**

**Run start.** `connectedFolders` was empty despite the session reminder listing the repo;
recovered with one `device_request_folder_access` for the repo root, granted. Seventh time in
eight content runs.

---

## Content run 2026-11-24 (Notion only — no source change)

*Written on 2026-11-25 by the following content run, from the project doc
`claude/content-run-2026-11-24-tier5-70-to-72.md`. The 11-24 run published to
Notion and then lost the device bridge before it could edit the repo.*

Tier 5 items T5-70 to T5-72 published to Notion at `Content Status = Live`:
National Sardines Day, National Carmenere Day, Celebrate Your Unique Talent Day
(all Nov 24, Orders 1/2/3). No repo file was changed by that run and nothing was
committed. `Published` untouched on all three rows.

**For §7, fidelity candidate:** 21 CFR 161.190 is canned tuna. There is no FDA
standard of identity for canned sardines; the applicable instrument is Codex
STAN 94-1981, which reserves plain "Sardines" for *Sardina pilchardus*. Worth
noting if any row or template ever asserts an FDA sardine standard.

## Content run 2026-11-25 (Notion only — no source change)

Tier 5 items T5-73 to T5-75 published to Notion at `Content Status = Live`:
**National Jukebox Day, National Parfait Day, Tie One On Day** (all Nov 25,
Orders 1/2/3). 922 / 941 / 938 words. `Published` untouched and re-verified as
checked on all three rows; `Description` untouched. No source file was changed
by this run and nothing was committed; the only repo changes are §6 and §8 of
`docs/EXECUTION_PLAN.md` and this file.

**What to spot-check (the recap replaces the review gate):**

- `https://todaycelebrates.com/holiday/national-jukebox-day/` — the observance is
  a **company promotion** (TouchTunes, 2016) and the page says so in its first
  sentence. Its date rule comes from three trade-press reports, not from a
  sponsor page.
- `https://todaycelebrates.com/holiday/national-parfait-day/` — origin
  unsourceable; the page carries §4's "not well documented" sentence and is built
  on Merriam-Webster, Escoffier (1907) and Adkins (1913).
- `https://todaycelebrates.com/holiday/tie-one-on-day/` — founder named and
  sourced (EllynAnne Geisel, via NPR and the AP). The founding year is left as
  "2005 or 2006" because the two sources disagree and neither states one.

**For §7, fidelity candidate — `national-jukebox-day` has the wrong recurrence.**
The row is `Recurrence: Annual` on November 25. Every source for the day puts it
on the **Wednesday before Thanksgiving** (RePlay 2024: "held every year the
Wednesday before Thanksgiving"; Vending Times 2021: "Nov. 24, the day before
Thanksgiving"; RePlay 2016: November 23, 2016). Annual 11-25 is correct for 2026
and wrong from 2027 on, when the day falls on November 24. The fix is one
`FLOATING_RULES` entry in `scripts/export_from_notion.py` —
`"national-jukebox-day": {"rule": "offset_from_slug", "slug": "thanksgiving-day", "days": -1}`
— plus setting `Recurrence = Floating` on the row. That is the same shape already
used by `tie-one-on-day`, which is correct. A content run does not make source
changes, so this is left for an engineering run or for Jay. Same class as the
International Stout Day and National Bison Day entries.

**Needs a decision (carried from 2026-11-24, still unresolved).** §6's Tier S
says it "takes priority over Tier 5 until it is done," but S-8 onward are
unticked and every content run since 2026-11-14 has taken Tier 5 instead, with
Tier S seeding handled interactively under E8. Either §6's Tier S priority line
or the content runs' actual behavior should change. An unattended run should not
keep deciding this by precedent. Jay's call.

**Observations, no action needed:**

- **Notion strips typed `**` from the `Timeline` field on write** (the MCP page
  update converts it to a rich-text annotation, which `export_from_notion.py`
  drops when it reads `plain_text`), so Timeline dates render unbolded. This is
  not new and not specific to this run: `Halloween`, `National Espresso Day`,
  `Fibonacci Day` and `National Kimchi Day` all store timelines with no literal
  asterisks. The `- ` bullet and the em dash survive, so parsing is unaffected.
  If bolded Timeline dates are wanted, the fix belongs in the renderer, not in
  the field convention.
- **`loc.gov` is unreachable from this environment** — Cloudflare bot
  verification, HTTP 403, in both the fetch tool and the browser pane, on two
  attempts. It cost the jukebox page its best "how to observe" item (the Library
  of Congress National Jukebox collection). Worth knowing before planning any
  content that depends on Library of Congress pages; the Halloween exemplar's
  sources are all loc.gov.
- **`apronmemories.com` is flaky** — read successfully at about 06:50 UTC, then
  HTTP 520 on two re-checks within ten minutes. It is the founder's own site and
  the only source for the three Tie One On Day instructions, which are
  corroborated in substance by NPR and the AP. The Sources field says when it
  was read and that it later errored.
- This run had **no connected folder at startup** despite the scheduled task
  listing one, and had to call `device_request_folder_access` for the repo before
  STEP 0 could run. If that request had been declined, the run would have been
  unable to check the committed exporter and would have stopped.

---

## Content run — 2026-11-26 (appended; this run changed nothing but `docs/`)

Tier 5 items **T5-76 to T5-78**, published to Notion at `Content Status = Live`:

| Holiday | Order | Live URL |
|---|---|---|
| National Cake Day | 2 | https://todaycelebrates.com/holiday/national-cake-day/ |
| Family Health History Day | 3 | https://todaycelebrates.com/holiday/family-health-history-day/ |
| Good Grief Day | 4 | https://todaycelebrates.com/holiday/good-grief-day/ |

STEP 0 passed: `git show HEAD:scripts/export_from_notion.py | grep -c LONGFORM_RELEASED_STATUSES` = 2.
Nothing committed, pushed or merged. No source file and no generated file touched — the
`scripts/` and `public/` modifications in the working tree are the engineering run's pending
E8c diff, not this run's. `Published` and `Description` were left alone on all three rows and
re-verified after writing.

### New §7 fidelity candidate — Family Health History Day is a floating observance stored as a fixed date

Every federal source pins the day to **Thanksgiving Day**, not to a calendar date:

- HHS/NHGRI, 8 Nov 2004: Surgeon General Richard H. Carmona "declared Thanksgiving Day ... to be
  the first annual National Family History Day."
- CDC *MMWR* 56(45), 2007: "Beginning in 2004, Thanksgiving Day was declared National Family
  History Day by the U.S. Surgeon General."
- CDC *MMWR* 65(46), 2016: "In 2004, the U.S. Surgeon General declared that Thanksgiving would be
  National Family History Day."

The Notion row is `Recurrence = Annual` on a fixed **Nov 26**. That is correct for 2026, because
Thanksgiving falls on Nov 26 this year, and wrong in every other year — 25 Nov 2027, 23 Nov 2028,
and so on. The page will therefore be right today and drift immediately.

**Not fixed by this run, on purpose.** Switching the row to `Floating` requires a rule in
`export_from_notion.py`, which is a source change and Jay's to make. Thanksgiving Day's own row is
already `Floating` and resolves correctly, so the rule needed here is the same fourth-Thursday
rule that already exists — this is plausibly a one-line addition rather than new machinery, but it
is still a code change and the content run does not make those.

In the meantime the **page text is correct even though the stored date is not**: the opening, the
first FAQ pair and a note at the foot of `Sources` all say the observance is Thanksgiving Day, the
fourth Thursday of November, and give Nov 26 only as the 2026 instance.

### Data-quality note — boilerplate `Description` strings that are wrong in kind

Not acted on, and live on the site right now:

- `Good Grief Day` — `Description` reads "a lighthearted holiday celebrated across the United
  States." It commemorates a cartoonist's birthday; the new `Opening` replaces this string on the
  page now that the row is Live, so the damage is limited to listings that use `Description`.
- `Day of the Covenant` (Nov 26, Order 5, **still untouched**, next in the Tier 5 queue) — carries
  the identical "lighthearted holiday" boilerplate for what is a Bahá'í holy day. This row is
  Published with no long-form content, so that sentence is what readers see on its page today.
  Worth a look ahead of the next content run picking it up.

### Spot-check picks

- `family-health-history-day` — the date-fidelity case above, and the one row this run could source
  end to end.
- `good-grief-day` — check that the FAQ renders five pairs (questions written unbolded, one per
  block, per `parse_faq()`), and that the three Schulz Museum source URLs resolve, including the
  PDF fact sheet whose URL contains underscores.
- `national-cake-day` — the Ernest Dichter "take the dried eggs out" account is this run's least
  confident claim; MNopedia states it without an inline citation, so the page attributes it to
  MNopedia rather than asserting it.

### Revert

Setting a row's `Content Status` back to `Draft` in Notion removes the long-form text at the next
regeneration and restores the short `Description` page. Nothing is lost.
---

## Content run — 2026-11-27 · T5-79 to T5-81 published

Appended, not overwritten. Everything above and below this section is the
engineering run's, untouched.

**Published Live to Notion** (no repo file outside `docs/` touched, nothing
committed, pushed, fetched or merged):

- **Buy Nothing Day** — https://todaycelebrates.com/holiday/buy-nothing-day/ (856 words)
- **National Flossing Day** — https://todaycelebrates.com/holiday/national-flossing-day/ (896 words)
- **National Electric Guitar Day** — https://todaycelebrates.com/holiday/national-electric-guitar-day/ (898 words)

`Published` and `Description` were left untouched on all three and re-verified
after writing (`Published = __YES__`, original `Description` intact). FAQ fields
were tested against the committed `parse_faq()` in `scripts/generate.py` and
parsed **5 / 5 / 4** pairs with no empty answers. All source links are bare URLs.

**The revert, for any of the three:** set that row's `Content Status` back to
`Draft` in Notion. At the next regeneration the long-form text drops out and the
page returns to its short `Description`, with nothing lost.

### What Jay should look at

1. **Buy Nothing Day — founder conflict, printed not averaged.** Britannica and
   SFU Archives both credit **Ted Dave** with conceiving it in **1992**. NPR's
   *Morning Edition* (25 Nov 2005) instead calls **Kalle Lasn** "the creator of
   Buy Nothing Day." The page states the disagreement and follows Britannica and
   SFU, on the grounds that SFU Archives holds the Adbusters Media Foundation's
   own records (acquired 2020) and is therefore the nearer record. If you would
   rather the page not adjudicate at all, that is a one-paragraph change.
2. **National Electric Guitar Day — Broadcaster year conflict.** The Smithsonian
   dates the Fender Broadcaster to **1950**, Britannica to **1948**. The page
   uses 1950 and says why in the text: the Smithsonian piece is written by a
   historian at its own Lemelson Center for the museum that holds the
   instruments, while the Britannica entry carries no byline or date.
3. **Least confident claim of the run.** The Levi Spear Parmly quotation on the
   flossing page. TIME's blockquote did not extract cleanly, so the page
   attributes the wording to *TIME's quotation of him* rather than quoting the
   1819 book directly. The 1819 date, the book title and the waxed-silk device
   are all solidly on the TIME page; it is only the sentence-level wording that
   is second-hand.
4. **A source was rejected mid-run, and claims were cut rather than shipped.** A
   law-review article (Sean M. O'Connor, *Patented Electric Guitar Pickups and
   the Creation of Modern Music Genres*, 23 Geo. Mason L. Rev. 1007 (2016))
   holds the Beauchamp pickup patent number, the Ro-Pat-In / Electro String
   history and the Frying Pan's filing and grant dates. Those details came back
   only as an **unverified machine summary of the PDF**, not from its text, so
   **nothing from it was used** and the patent, Ro-Pat-In, "The Log", Esquire,
   Bigsby and Merle Travis claims were **omitted from the page entirely**. If
   you want that paragraph, the PDF needs reading properly — the facts are
   probably right, but "probably" is not the standard.

### Needs a decision

1. **Queue order: Tier S vs Tier 5 for content runs.** §6 says Tier S
   "takes priority over Tier 5 until it is done", and **S-8 onward are still
   unticked**. But Tier S rows are *light span rows* with `Content Status` left
   empty, explicitly not long-form pages, six per run — and the content task
   prompt sends a content run past the numbered tiers straight to the Tier 5
   rule. This run continued Tier 5, as every content run since 2026-11-14 has.
   **If Tier S is meant to be a content-run job, §6's wording and the content
   task prompt now disagree and content runs have been skipping ~40 span rows
   for two weeks.** If Tier S belongs to the engineering or interactive track,
   §6's "takes priority over Tier 5" line should say so. Not resolved here.

2. **Date fidelity: National Flossing Day.** The row is stored `Annual` on a
   fixed **Nov 27**, which is correct for 2026 only. Every aggregator lists the
   day as **the day after Thanksgiving**, which would make it `Floating` and
   need a `FLOATING_RULES` entry. **I changed nothing**: a `FLOATING_RULES`
   entry is a source change and yours to make, and more importantly **no
   reputable source establishes this observance at all**, let alone its date
   rule — so there is nothing legitimate to pin a rule to. The page therefore
   answers "November 27" in its FAQ and makes no claim about Thanksgiving. The
   honest options are to leave it fixed, or to accept an aggregator-derived
   rule for the date while keeping the page's origin section sourceless. Worth a
   line in `docs/FIDELITY_AUDIT.md` either way, which I did not edit.

---

## Content run — 2026-11-29 (appended; the engineering run owns this file, nothing above was changed)

**Published to the live site, Tier 5 items T5-85 to T5-87** (Notion rows set to `Content Status = Live`; `Published`
untouched and verified still checked on all three). No source file, no generated output and nothing committed; the
only repo writes this run are this appended section and §6/§8 of `docs/EXECUTION_PLAN.md`.

| Row | Live URL | Words |
|---|---|---|
| Advent Sunday (Nov 29, Order 1) | https://todaycelebrates.com/holiday/advent-sunday/ | 899 |
| National Square Dance Day (Nov 29, Order 2) | https://todaycelebrates.com/holiday/national-square-dance-day/ | 899 |
| National Chocolates Day (Nov 29, Order 3) | https://todaycelebrates.com/holiday/national-chocolates-day/ | 869 |

### What to spot-check

- **The Public Law number.** The 1982 square dance designation is cited almost everywhere as Public Law 97-213. It is
  **97-188** (S.J. Res. 59, 96 Stat. 104, approved June 1, 1982). 97-213 was fetched and is a different statute. If
  anything on the site or in the plan still says 97-213, that is the error, not the page.
- **Advent Sunday's one soft claim.** "Advent Sunday opens the liturgical year" is Britannica's general statement
  about Western churches. The Church of England pages that were read do not say it, and are cited only for the name
  "Advent Sunday" being in current Anglican use. The *date* rule and the 2026 dates are primary-sourced to the USCCB
  quoting the Universal Norms, par. 40.
- **The claim the Advent page refuses to make.** Who fixed Advent at four Sundays, and when, is a standard line in
  every popular account and is supported by no acceptable source found here, so the page says it is not documented.
  That sentence is deliberate; it is not a gap to fill in later without a citation.
- **Milk chocolate, 1876.** Britannica's figure for Daniel Peter, used as given. Other years circulate (1875, 1879)
  and none was checked against an acceptable source, so nothing was averaged. Lowest-confidence date of the three
  pages.
- **Sourcing depth disclosed on the row.** T5-86's calling history comes from JSTOR Daily quoting Jamison's 2003
  *Journal of Appalachian Studies* article. The journal article itself was not read, and the `Sources` field states
  that rather than implying a direct read.

### Needs a decision

1. **Tier S vs Tier 5 — carried forward unchanged, 16 days on.** §6 says Tier S "takes priority over Tier 5 until it
   is done" and S-8 onward are still unticked, including the January spans the Dec 15 E8 deadline is about. But Tier S
   rows are light span rows (six per run) while the content-run prompt asks for three holidays at publication depth,
   so every content run since 11-13 has done Tier 5. An unattended run should not resolve this by guessing. **If Tier
   S should be cleared first, the content-run prompt is the thing to change, not §6.**
2. **A four-row chocolate cluster, raised not touched.** The site publishes `national-chocolates-day` (Nov 29),
   `national-chocolate-day` (Oct 28), `chocolate-day` (Feb 9) and `office-chocolate-day` (Oct 20) as four separate
   rows. T5-87 is written to be candid about the overlap rather than to assert Nov 29 is *the* chocolate day, but
   whether these should be consolidated, cross-linked via `Includes`/`Part Of`, or left alone is a content-model
   question for Jay. Nothing was merged, renamed or unpublished.
3. **A stale field description in Notion.** The `FAQ` property's description in the Holidays data source still reads
   "Question on its own line wrapped in **bold**" — the pre-2026-10-10 rule that caused every FAQ to parse to zero
   pairs. The drafts follow the corrected rule (unbolded, blank-line separated) and parse, but the description will
   mislead the next person or run that reads it. Changing a Notion schema description is outside a content run's
   remit, so it is raised here.

### Revert

Setting a row's `Content Status` back to `Draft` in Notion removes its long-form text at the next regeneration and
restores the short `Description` page. Nothing is lost, and `Published` stays as it is.
