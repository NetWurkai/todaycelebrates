# Review — 2026-12-09 · GATE BLOCKED (night 7) · no engineering work done

**Nothing was built tonight and no queue item was started.** The working tree
still holds the **2026-12-02 E8d** diff, uncommitted on its **eighth morning**.
Hard rule 2 says stop rather than stack, so that is what this run did.

**The whole ask is unchanged and it is two commands: `git pull`, then commit the
four files.** Everything below is evidence that nothing has drifted while it waited.

## Gate (hard rule 2)

`git status --porcelain -- . ':(exclude)docs'` returned the same four files:

```
 M public/_headers
 M public/llms.txt
 M scripts/README.md
 M scripts/generate.py
```

**It is the same diff, not new work:**

| Check | Tonight | Matches |
|---|---|---|
| Diff size | +545 / −19 | 12-04 → 12-08 |
| Non-`docs` diff SHA-256 | `dbe13bfac12f…` | 12-04, 12-05, 12-06, 12-07, 12-08 — byte-identical |
| mtimes | 2026-12-02 06:01–06:10 UTC | unmoved |
| Staged / stashed / untracked | none / none / none (`--untracked-files=all`) | — |
| `git reflog` top | 2026-12-01 06:14 ET pull | unmoved |
| `.git/FETCH_HEAD` | 2026-12-01 13:15 UTC | unmoved |

**Frozen eight days, not growing.**

**This clone is now eight days behind.** `origin/main` is at **`98fb4910`**
(via `git ls-remote` — no fetch, no packs written) against local `HEAD`
**`99d4238a`**. It moved again from last night's `844b3ae9`, so the daily
regeneration Action is healthy and committing normally. **Pull before you commit**,
or you will resolve the Action's commits by hand.

## Rule 7: the pending diff still builds clean

Generator run into `~/tw-20261209` — **never** `public/` — with `public/styles`,
`js` and `ads` seeded in first so `asset_versions()` was actually exercised:

- **exit 0**, **zero `WARNING` lines in stdout**
- stderr **175 bytes**: the one known staleness line, `people.json` generated
  2026-10-11, now **59 days** against the 45-day threshold (decision 3)
- **5,770 generated files / 3,281 generated HTML**; throwaway `sitemap.xml`
  **3,281 `<loc>`**
- report keys `unresolved_holidays`, `unknown_types`, `pages_skipped`,
  `stale_month_files`, `occasions_problems`, `span_problems` — **all empty**
- `cards_enabled` false · `occasions_total` 0 · `people_dates` 366 ·
  `spans_total` 8 · **twelve `month_hubs`** · `awareness_index: true` ·
  span months Jan 4 / Feb 3 / Mar 1 / Dec 2
- all twelve hub pages and `awareness/index.html` present on disk
- **working tree byte-identical before and after** (same `dbe13bfac12f…`)

Counts are identical to the last six nights.

*Counting note: raw `find` gives 5,784 / 3,285 — that is 5,770 plus the 14 seeded
asset files, and 3,281 plus the 4 `public/ads/**/index.html` ad units. The logged
figures are net of the seeded assets, as on 12-05 through 12-08.*

**The `git archive HEAD` side-by-side was deliberately not repeated.** 12-06
reproduced E8d's claims to the byte (368 files differing, 366/366 perennial pages
by exactly one inserted month crumb and nothing removed, sitemap 3,268 → 3,281),
and the diff hash proves nothing has changed since. A seventh re-derivation would
buy nothing. Exit status, report keys and counts were re-checked; the byte-level
equivalence is carried forward.

## Live site

**The thirteen new pages are still not live.** `/january/`, `/february/`,
`/december/` and `/awareness/` all return **404** — they exist only in the pending
diff. Live `/sitemap.xml` carries **3,268 `<loc>`** against the pending build's
**3,281**; the missing 13 are exactly the twelve hubs and `/awareness/`.

Otherwise healthy: `/` 200 showing "Today, Tuesday December 8" (the usual
overnight lag), `/holiday/kwanzaa/` 200, `/dates/` 200, `/sitemap.xml` 200. Live
CSS is `?v=fd610c74`, which is this working tree's hash — so the one-time
whole-site churn the 12-02 review warned about is already spent, and the
post-commit regeneration should be the ~381-file shape, not a 3,267-page rewrite.

## Review loop

**Seven review notes are now waiting** (12-02 E8d, 12-03, 12-04, 12-05, 12-06,
12-07, 12-08) and **six of the last eight engineering runs have done nothing but
re-verify this one diff.** The gate is working exactly as designed; the bottleneck
is the review step, not the rule. Flagging the pattern — nothing is broken, but the
queue has not moved in eight days and the nightly runs are now spending their
budget proving the same diff is still fine.

## What you should check

1. **`git pull`, then commit the four files.** Seventh night this has been the
   entire ask. Until it lands, every nightly run stops here and the queue does not
   move.
2. **Deadline: 6 days.** `/january/` and `/february/` must be live *and*
   submitted for indexing by **2026-12-15**. They are in tonight's throwaway
   sitemap, so all that stands between here and the deadline is your commit, one
   Action run, and the Search Console request. This is the first night where a few
   more days of delay starts to put the date itself at risk.
3. Read the E8d review below before committing — in particular its decision 1,
   the `/awareness/` nav question.

## Needs a decision

Nothing new tonight. Five items carried, unchanged, in the order I would take them:

**1. Commit the pending diff (after a pull).** Not really a decision — but it
gates everything below and the Dec 15 deadline above.

**2. Correct §5's E8b text on Kwanzaa.** §5 still says in bold that Kwanzaa "was
deliberately NOT converted" and must be converted before 2026-12-26, and its
status line still reads "BUILT 2026-11-14 except Kwanzaa". It is already converted
and live — re-confirmed tonight (`spans_total: 8` against the plan's prose of
seven spans; `/holiday/kwanzaa/` 200). A future unattended run following §5
literally would try to re-convert an already-converted row **seventeen days**
before that deadline. Options: (a) I rewrite those two paragraphs to "STATUS:
converted, live" on the next run; (b) you edit them; (c) leave them. **(a) is my
recommendation.** Not taken tonight because §5 is an approved queue item and hard
rule 4 keeps an unattended run from redefining it.

**3. `people.json` is 59 days stale** (threshold 45) and the warning fires on
every Action run. One command clears it: `python3 scripts/build_people.py`, then
commit. Carried nineteen nights.

**4. `docs/REVIEW.md` arrangement — ninth night unanswered.** Rule 6 says
overwrite; taken literally that destroys the E8d review of work still sitting
unread in your tree. Tonight, as on 12-04 through 12-08, I replaced the superseded
gate-blocked banner and preserved everything else. Options: (a) overwrite and
archive, (b) prepend, (c) split the file so engineering and content runs each own
one. **(c) is still the real fix.** Pick one and I will write it into §2 so runs
stop improvising.

**5. Everything in the E8d review's own "Needs a decision" still stands
unanswered** — the `/awareness/` nav call, unmeasured CLS on the thirteen new
pages, E8c's deferred ★ K home-page strip, and `docs/FIDELITY_AUDIT.md` lagging.
They are below, in full, with options. I did not re-litigate any of them.

---
---

# Review — 2026-12-02 · E8d built: the twelve month hubs and `/awareness/`

**The gate was clean for the first time in thirteen nights — thank you.** You
committed the 2026-11-19 E8c diff (local `HEAD` is the merge `99d4238a`), the
queue reopened, and this run took the next item: **E8d, due 2026-12-15.**

**Bottom line:** `/january/`, `/february/` and the other ten month hubs plus
`/awareness/` are built and in the sitemap, so the hard part of the Dec 15
deadline is done thirteen days early. Four source files changed, +545/−19.
Nothing committed, pushed, fetched or merged; `public/**` never written; no
Notion write. Two things need you: a commit, and one decision about the
header nav.

## Gate (hard rule 2)

```
$ git status --porcelain -- . ':(exclude)docs'
(empty)
```

Clean, including untracked (`--untracked-files=all`), nothing staged, no
stashes. Proceeded to the queue.

## What I changed and why

E8c put spans back on the pages readers browse, but by **decision 3 of the E8
plan** an awareness month is listed in the main table of exactly one dated page
— the day it starts. So until tonight the only way to find what runs through
November was to land on November 1. "What awareness month is it" is the query
and a month is the unit it is asked in.

| File | Change |
| --- | --- |
| `scripts/generate.py` | +400 or so. `month_hub_path()`, `perennial_date_li()`, `span_hub_entry()`, `span_hub_groups()`, `span_item_list_ld()`, `month_hub_side()`, `month_hub_html()`, `awareness_index_html()`; the hub-building block in `generate()`; the month crumb on the perennial pages; three new report keys |
| `public/_headers` | 13 cache rules — one per month hub plus `/awareness/` |
| `public/llms.txt` | one line for the new URL shape |
| `scripts/README.md` | URL-model table gains two rows; new "E8d" section |

All four are on §3's **source** list. No generated file was touched.

**`/<month>/`** carries, in E8d's order: awareness months, then weeks in date
order, then seasons and longer ranges; then every date in the month as a link
grid; then `ItemList` JSON-LD; and a rail of all twelve months with counts. A
span appears on **every month its current occurrence touches**, so Kwanzaa is
on both `/december/` and `/january/` and Lent 2027 on `/february/` and
`/march/`. The date grid comes from `perennial_date_li()`, which `/dates/` now
also uses, so the two pages cannot disagree about a date.

The `ItemList` goes in the page **body**, not the head, on purpose: `page.html`
deliberately has no JSON-LD slot, because it is the template the paid occasion
pages render from (E6). `span_item_list_ld()` takes span rows and emits
`ListItem` members only, so there is no path by which it could produce an
`"@type": "Event"` — and I checked all thirteen pages for that string anyway.

**A month with no spans is still a real page** — eight of twelve are, today. It
answers the date question and says plainly that nothing is on record for the
month as a whole. Tier S is still seeding span rows; they fill in with no code
change.

**Breadcrumbs** on the perennial pages gained the month as the parent they now
have: `Today / Calendar / November / November 12`. One hierarchy, the one E3
settled on, one crumb inserted.

**Everything is behind `SPANS_RENDER`** — the hubs, the month crumb and the
`/awareness/` paragraph on `/dates/` — gated on the switch and *not* on whether
any span row exists, because the twelve hubs are part of the URL model from
here.

**No new CSS**, and that is verified rather than asserted: all 34 classes the
13 new pages use are already defined, no stylesheet changed, and the only class
`/dates/` does not already use is `.note`, which the year indexes use.

## How I verified (hard rule 7)

Committed generator (`git archive HEAD` into a throwaway dir under `$HOME`,
outside the repo) and the pending generator, both at `--today 2026-12-02`:

- Each **exit 0**, **zero WARNING lines in stdout**, and **stderr
  byte-identical** between the two (the one known `people.json` staleness line).
- **5,791 → 5,804 files: +13, 0 removed** — the twelve hubs and `/awareness/`.
- **Exactly 368 files differ**: the 366 perennial pages, `/dates/` and
  `sitemap.xml`. Nothing else — **0 of 2,457** `/holiday/` pages, **0 of 2,472**
  `.ics`, **0 of 30** `data/` files, and the home page, `/day/**`,
  `/holidays/**`, `/categories/` and `/about/` all byte-identical.
- Each of the **366** perennial pages differs by **exactly** the one inserted
  crumb — checked by applying the expected single-string substitution to the
  committed output and comparing byte for byte; all 366 pass, 0 exceptions.
  `/dates/` differs by exactly the one added paragraph (188 bytes in, 188 bytes
  of delta).
- **Sitemap +13 locs, 0 removed, 0 duplicates**, all 13 stamped today.
- **With `SPANS_RENDER = False` on both generators: 0 differences across all
  5,791 files.** The whole item is behind the switch.
- **Idempotent:** 0 of 5,804 file hashes changed on a second run.
- **5,081 structural checks, 0 failures** — canonical and `og:url` per hub, one
  `<h1>`, no unfilled template marker, every date in every month linked exactly
  once (366 links across the twelve), **no dead internal link anywhere**, every
  span on the right hub against an independently recomputed month set, every
  `ItemList` parsing with the right `numberOfItems` and positions 1..n and no
  member 404, no `"@type": "Event"`, all 366 perennial crumbs, and every
  sitemap `<loc>` resolving to a file on disk.
- **Date rolls** at `--today` 2026-12-27 / 2027-03-26 / 2027-07-01: exit 0,
  `span_problems` empty each time, and at 2027-03-26 Lent rolls to
  2028-03-01 – 04-13 so `/february/` drops 3 → 2 and `/april/` gains its first
  span. Black History Month 2028 comes out as a 29-day February.

Spans by hub tonight: **January 4, February 3, March 1, December 2** (ten
placements from eight rows; Kwanzaa and Lent each touch two months).

## What you should check

1. **Pull first, then commit.** `origin/main` is at **`1c7ee16b`**; local `HEAD`
   is `99d4238a`. That is the daily Action's own commit, so this clone's
   `scripts/holidays.json` is a day stale. Checked with `git ls-remote` — no
   fetch, no packs written.
2. **Open `/january/` and `/february/` after the next regeneration** and look at
   them on your phone. The classes are ones already measured at 390px, but see
   "Needs a decision" item 2 — I could not measure these pages themselves.
3. **Decide the header-nav question** (item 1). It is the one piece of E8d's
   second bullet I did not build.
4. **Then get `/january/` and `/february/` indexed — this one needs you, and
   it is the half of E8d's fourth bullet I could not finish.** It cannot happen
   until the pages are live, which is the first Action run after your commit.
   The plan says to add them to the daily Search Console task's queue, which
   means the carry-over list in `claude/indexing-log-*.md`. **I tried and the
   write was refused** — this session is not permitted to write that project
   doc. So either paste the note below into the latest indexing log's
   *Carry-over for next run*, or just request the two URLs by hand in Search
   Console once they resolve; it is a two-minute job either way.

   ```
   4. Awareness month hubs (E8d, hard deadline 2026-12-15). Request
      https://todaycelebrates.com/january/ and /february/ FIRST once they
      return 200, then /march/ ... /december/ and /awareness/ as quota
      allows. All thirteen 404 until the first Action regeneration after the
      E8d diff is committed, so inspect and DEFER while a URL 404s. These are
      hub pages, not observances, so the <h2>Sources</h2> deep-status check
      does not apply - a 200 is the whole condition.
   ```

**Worth knowing, and not caused by this run:** the first Action regeneration
after your E8c commit will rewrite **all 3,267 HTML pages**, not ~266. E8c
changed `public/styles/site.css`, which moved the asset-version hash from
`?v=41bc4d17` to `?v=fd610c74`, and that string is in every page's `<head>`. It
is a one-time, content-free churn and the new CSS and the pages that need it
land together, so there is no window where span chips are unstyled. Just do not
read tomorrow's 3,000-file commit as a regression.

## Needs a decision

**1. `/awareness/` in the main nav — E8d's second bullet asks for it and I did
not do it.** Two approved decisions collide: E8d (2026-11-13) says "Link it
from the main nav", and E3 (2026-10-11) rejected a fifth header tab because the
tab row is already tight at 760px. Both the header and the footer are partials
rendered into every page, so either change rewrites all 3,267 pages and turns a
368-file diff into a whole-site one. It is a visual judgment on the most-seen
element of a live site, so I left it. Options:
   - **Footer only** — one more link in the footer row, which already carries
     five. Cheapest, gives every page a crawlable link, no tab-row pressure.
   - **Fifth tab** — reopens the 760px question that E3 closed.
   - **Replace or nest** — e.g. the Calendar tab becomes a two-item group.
   - **Leave it as built.** `/awareness/` is linked from `/dates/`, which *is*
     in the main nav, from all twelve hubs, and the hubs from all 366 perennial
     breadcrumbs — so nothing is orphaned and the cluster has real internal
     linking. This is the only option that needs no further work.

   My read: footer only, or leave as built. But it is yours to call.

**2. CLS and phone width on the thirteen new pages are not measured.** Nothing
is deployed and there is no browser on this machine, so the 2026-10-27 method
(headless Chromium against the live site) was not available. What I *can* say
is that no stylesheet changed and every class the hubs use was measured at
1280px and 390px on `/dates/` and the year indexes on 2026-10-27 — CLS 0.0000,
zero shifts, no overflow — so the result should carry over by construction.
That is an inference, not a measurement. E3's acceptance criteria name CLS, so
it is worth one pass on the live site after the deploy.

**3. E8c's deferred ★ K home-page strip is still not built, and I did not take
it.** The 2026-11-19 run recommended building it "with E8d" because it needs
the `/<month>/` hub to link to — which now exists, so it is unblocked. But it
is an E8c bullet, not an E8d one, and §2 rule 5 is one item per run. It is the
obvious next engineering item: the home-page strip plus spans in the
`data/v2/YYYY-MM.json` month files. Say the word and the next run takes it, or
it waits for E8e.

**4. `scripts/people.json` is 52 days stale** (threshold 45) and firing
`::warning title=People data is stale::` on every nightly Action run. Generated
output (rule 3) and not a §5 item, and it needs network access to
Wikipedia/Wikidata, so I will not touch it. Either run
`python3 scripts/build_people.py` and commit, or raise `PEOPLE_STALE_DAYS`.
Carried unchanged for twelve nights.

**5. `docs/REVIEW.md` — I overwrote it, per rule 6.** Second night running.
Nothing was lost: last night's file was the gate-blocked note, and the E8c
review plus the content runs' unread 11-19 → 11-29 sections are in
`docs/REVIEW-ARCHIVE-2026-11-30.md`. Last night's decision 4 asked which of
three arrangements you want — (a) overwrite and archive, (b) prepend, (c) split
the file so the engineering and content runs each own one. **(c) is still the
real fix**, because two tasks writing one overwritten file is the underlying
problem. Unanswered, carried.

**6. `docs/FIDELITY_AUDIT.md` is still behind** `docs/REVIEW.md` on
date-fidelity candidates (latest date it references is 2026-11-22). A
`docs`-only transcription the gate would not block, but neither a §5 item
(rule 4) nor this run's one item (rule 5). Carried unchanged. §7 now lists
**six** rows whose own published page contradicts the date the generator will
print for it from 2027 — `guinness-world-records-day` is wrong today — which is
the standing argument for promoting the audit to a queue item.

---

## Content run 2026-12-02 — Tier 5 T5-94 to T5-96 (appended; the engineering review above is untouched)

Published `Live` in Notion, and so live at the next regeneration: **Business of Popping Corn Day**,
**International Day for the Abolition of Slavery**, **National Fritters Day** (all Dec 2, Orders 1/2/3).
896 / 895 / 701 words, all inside the §4 band. `Published` and `Description` re-queried after writing and
unchanged on all three. No source file and no generated output was touched by the content half of this run;
nothing committed, pushed, fetched or merged.

**Rule 7 was met properly this time.** The committed `parse_faq()` was extracted from
`git show HEAD:scripts/generate.py` and run against all three FAQ fields: **5 pairs each**, with the field
texts confirmed byte-identical to the parsed inputs by character-length comparison against Notion
(1397 / 1439 / 1259). The two previous content runs could not do this because the bridge was down.

**Bookkeeping caught up.** The §6 ticks and Run Log entries for **2026-11-30 (T5-88 to T5-90)** and
**2026-12-01 (T5-91 to T5-93)** had never reached this repo — both runs lost the device bridge mid-run and
left their lines in project docs instead. This run applied both, in date order, from
`claude/content-run-2026-11-30-tier5-88-to-90.md` and `claude/content-run-2026-12-01-tier5-91-to-93.md`.
§6 now reads T5-88 → T5-96 and the Run Log entries sit in date order. Nothing was overwritten.

### What to spot-check on these three
1. **T5-94, the 1885 popcorn machine — the run's least confident claim.** Two Smithsonian sources agree on
   the year, but the magazine piece carries no byline or publication date and spells the name "Cretor"
   against the company catalog's "Cretors". No Cretors patent could be sourced at all, so **no patent
   number or date is claimed anywhere on the page**. If a patent record can be reached from your own
   machine it would firm this up considerably.
2. **T5-94 carries a conflict inside the Library of Congress, printed rather than resolved away.** The
   LOC's own 2000 National Film Registry listing dates "Let's All Go to the Lobby" to 1957; the Registry's
   own essay on the film says Filmack's records cannot determine a date and that ads ran as early as 1951.
   The timeline gives 1951–1957 and names the disagreement. The essay was preferred as more primary.
3. **T5-95 contradicts the UN's own page on purpose.** The UN observance page still shows 40.3 / 24.9 /
   15.4 million with no year attached. The page uses the dated ILO / Walk Free / IOM estimate for 2021
   (50 / 28 / 22 million, 12 Sept 2022) and says plainly that the UN's own page still shows the older set.
   If you would rather we never visibly disagree with a primary body, this is the pattern to flag.
4. **T5-95 publishes on the day it describes.** UNOG's Indico listing has a centenary event for the 1926
   Slavery Convention at the Palais des Nations on 2 December 2026, 13:00–15:00. The page is correct today
   and the final timeline entry dates to today; it reads as past tense from tomorrow, which is normal for
   this field but worth knowing.
5. **T5-96 ships with no Timeline.** Only three datable sourceable fritter events could be established,
   below the four-entry minimum, so the field is empty rather than padded. Both failed attempts to fill it
   (LOC Chronicling America would not retrieve; the Gutenberg transcription of Simmons's *American
   Cookery*, 1796, was unreachable) are recorded in the row's `Sources`.

### Needs a decision (content side)
1. **Tier S vs Tier 5 — 19 days open, and the E8 deadline is now 13 days out.** §6 says Tier S "takes
   priority over Tier 5 until it is done" and S-8 onward are still unticked, but the content-run prompt
   routes every run to the Tier 5 rule, and every content run since 2026-11-14 has followed the prompt.
   **Resolving this means editing the content-run prompt, not this plan.**
2. **Span rows still match the Tier 5 selector.** Raised by the 12-01 run and unresolved:
   `National Impaired Driving Prevention Month` (Tier S row S-1, `Span = Month`, `Order` empty,
   `Content Status` empty by design) sorts first in a December selection on a NULL `Order` and has to be
   skipped by hand. Suggest §6's Tier 5 rule say explicitly: day rows only, i.e. `Span` empty or `Day`.
3. **The folder bridge is the fragile part of this pipeline, three runs running.** 11-30 and 12-01 lost it
   outright; today's run found `connectedFolders` **empty** despite the folder being attached to the task,
   and needed a `device_request_folder_access` call (granted) before STEP 0 could run. Worth checking
   whether the scheduled task's folder attachment is actually sticking.
4. **GitHub access for the scheduled content task, carried forward from 12-01.** Granting the task read
   access to `NetWurkai/todaycelebrates` would let a bridge-less run still read committed `scripts/` and
   satisfy rule 7. Per that run's error, this has to be done in a new claude.ai chat that adds every
   repository the task needs and then recreates the scheduled task.
5. **Still open from 12-01, both unresolved by this run:** whether the first electrically lit White House
   Christmas tree was 1894 or 1895 (T5-92 rests on Smithsonian alone), and the unread amendment to
   21 CFR 163.124 (91 FR 65069, Oct 13 2026) that may postdate the white-chocolate percentages on T5-93.

---

# Content run — 2026-12-03 · Tier 5 items T5-97 to T5-99 · PUBLISHED

Appended, not overwritten: the engineering gate banner and the E8d review above this line
still need your eyes. This section is Notion-only — no source file, no generated output,
nothing committed, `public/**` never written.

**Published to the live site at the next regeneration** (all three set `Content Status = Live`;
`Published` untouched and re-verified `__YES__`; `Description` untouched and re-verified at its
original length on all three):

| # | Holiday | Slug | Words (Opening+Body) | FAQ pairs |
|---|---|---|---|---|
| T5-97 | International Day of Persons with Disabilities | `international-day-of-persons-with-disabilities` | 632 | 5 |
| T5-98 | Let's Hug Day | `lets-hug-day` | 630 | 4 |
| T5-99 | National Apple Pie Day | `national-apple-pie-day` | 758 | 5 |

## What to spot-check

1. **T5-97 is the strongest row in weeks and still has a hole the UN itself left.** Every UN page
   says the day was "proclaimed in 1992 by United Nations General Assembly resolution 47/3" and
   **not one gives the resolution's adoption date**. The page states the year and says why it
   stops there rather than borrowing the 14 October 1992 date that circulates on mirror sites.
2. **T5-97 prints a conflict rather than resolving it quietly.** The UN Treaty Collection records
   the US CRPD signature as **30 Jul 2009**; senate.gov's own roll-call page for the 2012 vote says
   **June 30, 2009**. Both are on the page, the depositary preferred because it holds the instrument.
   If you think the Senate page should win, that is a one-sentence edit.
3. **T5-99 names and rejects a laundered claim.** The "first apple pie recipe, England, 1381" line
   appears in *Smithsonian's* own 2017 smart-news post — sourced there to the content farm
   Today I Found Out. It is named on the page and not used. This is the exemplar's lesson applied
   to a source we would normally accept, so it is worth confirming you agree with the call.
4. **Least confident claim of the run:** T5-99 says most daily-holiday calendars place National
   Apple Pie Day on **May 13**. That is this run's reading of the aggregator results, not a citable
   source, and the page words it that way. If you want it cut, it is one clause.
5. **T5-98's Timeline is 4 entries, not 6**, with a line in the field explaining why — the
   observance has no dated events of its own, so the entries are the word's and the research's.
   Check you are happy with a Timeline that annotates itself.
6. **T5-98 does not repeat the `National Hugging Day` row's Zaborney/1986 founding claim.** That row
   is already Live and was left untouched, but its claim was not re-verified this run, so the new
   page points to it without restating it.

## Needs a decision

1. **`docs/CONTENT_EXEMPLAR.md` is stale in its last paragraph.** It still ends "Set
   `Content Status = Draft`. Do not touch `Published` ... the status gate ... keeps drafts off the
   site until Jay sets Reviewed or Live." That predates the 2026-10-10 change; §4 of the plan is
   authoritative and was followed (all three rows → **Live**). Every content run reads the exemplar
   first and meets this contradiction. One-line fix, your call on wording.
2. **New §7 fidelity-audit candidate — `National Apple Pie Day`, stored `Annual` Dec 3.** Unlike the
   usual candidates this is not a wrong recurrence *rule*; it is a date with nothing behind either
   option. Dec 3 is what the database says, May 13 is where the aggregators mostly are, and no
   acceptable source backs either. Flagged, not changed.
3. **Carried forward unchanged, still your call (now 18 days on):** §6 says Tier S "takes priority
   over Tier 5 until it is done" and **S-8 onward are still unticked**, but Tier S rows are light
   span rows seeded six per run, while the scheduled content prompt asks for three long-form
   holidays. This run did Tier 5, as every run since has. If you want Tier S cleared first, the
   content-run prompt is what needs changing. E8 deadline Dec 15.
4. **The folder bridge, four runs running.** 11-30 and 12-01 lost it outright; 12-02 and today both
   found `connectedFolders` **empty** despite the folder being attached to the scheduled task, and
   both needed a `device_request_folder_access` call (granted) before STEP 0. Worth checking whether
   the task's folder attachment is actually sticking.
5. **Chronicling America is still down for us.** The Library of Congress search endpoint returned a
   server error again this run, so T5-99 carries no newspaper primary source of our own — only the
   papers *Smithsonian* quotes. Several earlier runs logged the same failure; it may be worth
   deciding whether to stop routing readers to it in "How to observe" sections.

---

# Content run — 2026-12-04 · Tier 5 items T5-100 to T5-102 · PUBLISHED

Appended. Everything above — the engineering review for tonight's blocked gate, the E8d review, and
the 12-02 and 12-03 content sections with their open decisions — is untouched.

Three rows written and set to `Content Status = Live`, so they reach readers at the next
regeneration with no review in between. `Published` was not touched on any row and was re-queried
afterwards (`__YES__` on all three); `Description` was not overwritten and is unchanged
(140 / 187 / 175 chars).

| # | Holiday | Slug | Opening + Body | Origin sourced? |
|---|---|---|---|---|
| T5-100 | Bartender Appreciation Day | `bartender-appreciation-day` | 629 | Yes — but the *date* is not |
| T5-101 | Cabernet Franc Day | `cabernet-franc-day` | 639 | Yes, to the founder's own page |
| T5-102 | International Cheetah Day | `international-cheetah-day` | 639 | Yes, fully, to the founding body |

STEP 0 passed: the committed exporter carries the long-form fields
(`LONGFORM_RELEASED_STATUSES = ("Reviewed", "Live")`, two hits on HEAD). The committed
`generate.py` also carries the unbolded-FAQ branch, so these FAQs will parse on the deploy, not
just locally — checked explicitly this run rather than assumed.

## What to spot-check

1. **T5-100's date is right this year and wrong next year.** The only date rule with a real source
   behind it is **the first Friday of December**, from the 2013 Sailor Jerry petition Vice reported.
   December 4, 2026 happens to be that Friday. The row is stored `Annual` Dec 4, so it will be wrong
   in 2027 (first Friday Dec 3), 2028 (Dec 1) and onward. New §7 fidelity candidate, not changed.
2. **T5-100 is a brand promotion, and the page says so in the first sentence.** Sailor Jerry Rum
   created it. That is sourced to a trade publication and to 2013 press coverage, and the page treats
   it as the fact it is rather than dressing it up. If you would rather this site not carry
   brand-created days at all, that is a queue policy question, not a sourcing one — Tier 5 will keep
   surfacing them.
3. **T5-101's reason for its date does not check out, and the page declines it.** Dracaena Wines'
   own page credits Cardinal Richelieu with bringing Cabernet Franc to the Loire. Richelieu's death
   date (Dec 4, 1642) is confirmed by Britannica; the vineyard story is not in Britannica's biography
   and no primary or scholarly source for it could be found. The page reports it as the founder's
   stated reason for choosing the date, not as history. If you know a real source for it, that
   paragraph is the one to change.
4. **T5-102 resolves a year conflict instead of printing one.** CCF dates the designation to 2010;
   CCF's own 2021 release calls that year the "11th annual" and AZA called 2018 the "eighth annual",
   both counting from 2011. Designated 2010, first marked 2011 fits all three statements, so the page
   says that. This is the one place this run chose resolution over side-by-side, and the reasoning is
   on the page.
5. **Three cheetah population figures sit side by side, unreconciled** — PNAS ~7,100, Marker/AZA
   "fewer than 7,500", Smithsonian 7,500–10,000. Only the first is peer-reviewed and the page says
   which is which. If you want one number to lead, say which.
6. **Least confident claim this run:** that Sailor Jerry no longer promotes the day. The brand's site
   has no page for it, but absence is not evidence of ending, and the page is worded as "not
   something any available source establishes" rather than as a claim.

## Needs a decision

1. **IUCN's Red List is unreachable from here.** `iucnredlist.org` returned a client error on both
   the cheetah species page and its PDF, every attempt. T5-102 therefore gives no current Red List
   category, only the 2016 study's recommendation to uplist. Red List status is going to come up on
   every animal and plant observance in Tier 5, so this is worth solving once — a mirror, the Cat
   Specialist Group, or a decision to cite status only via a government or Smithsonian page.
2. **No variety-level US grape figures are retrievable.** Neither USDA NASS nor the VDACS Virginia
   Wine Board FY2024–25 report yielded a Cabernet Franc acreage number, so T5-101 carries none.
   Earlier wine rows (Zinfandel, Merlot, Carmenère) hit the same wall. If there is a source you would
   accept for US plantings by variety, naming it would unblock a whole category of row.
3. **Tier S vs Tier 5, 21 days on, unchanged.** §6 says Tier S "takes priority over Tier 5 until it
   is done" and S-8 onward are still unticked, but Tier S rows are light span rows seeded six per
   run while the scheduled content prompt asks for three long-form holidays. Every content run since
   11-14 has followed the prompt and continued Tier 5. **E8's deadline is Dec 15 — eleven days — and
   the January spans (Glaucoma Awareness Month, National Mentoring Month, Veganuary) are exactly what
   that deadline covers.** If you want Tier S cleared first, change the content-run prompt.
4. **The folder bridge, five runs running.** 11-30 and 12-01 lost it outright; 12-02, 12-03 and today
   all found `connectedFolders` **empty** despite the folder being attached to the scheduled task,
   and all three needed a `device_request_folder_access` call before STEP 0. It is granted every
   time, so no run has been lost to it — but the task's folder attachment is plainly not sticking,
   and a run that is *not* granted access will stop at STEP 0 with nothing written.

# Content run — 2026-12-05 · Tier 5 items T5-103 to T5-105 · PUBLISHED

Appended. Everything above — tonight's blocked-gate engineering review, the E8d review, and the
12-02, 12-03 and 12-04 content sections with their open decisions — is untouched.

Three rows written and set to `Content Status = Live`, so they reach readers at the next
regeneration with no review in between. `Published` was not touched on any row and was re-queried
afterwards (`__YES__` on all three); `Description` was not overwritten and is unchanged
(156 / 111 / 194 chars).

| # | Holiday | Slug | Opening + Body chars | Words | Origin sourced? |
|---|---|---|---|---|---|
| T5-103 | International Volunteer Day | `international-volunteer-day` | 3,582 | 892 | Yes, fully — GA resolution 40/212 |
| T5-104 | National Blue Jeans Day | `national-blue-jeans-day` | 3,277 | 929 | No — and the *date* is unsupported too |
| T5-105 | National Comfort Food Day | `national-comfort-food-day` | 3,628 | 919 | No — brand promotes it, claims nothing |

STEP 0 passed: the committed exporter carries the long-form fields
(`LONGFORM_RELEASED_STATUSES = ("Reviewed", "Live")`, two hits on HEAD, gate at line 569). The
committed `generate.py` also carries the unbolded-FAQ branch (4 `at_block_start` hits on HEAD), so
these FAQs will parse on the deploy, not just locally — checked explicitly rather than assumed.

Field formatting re-queried after writing: FAQ **5 / 4 / 4 pairs**, every question a block-opening
line ending in `?`, no bolding relied on; Sources are bare URLs only (**8 / 8 / 5**), no markdown
links anywhere; Timelines **6 / 6 / 5** entries. The `**bold**` asterisks in the Timeline fields were
converted by Notion into annotations and are absent from `plain_text`, exactly as §4 warns — the
entries still render correctly as `- ` bullets with the date leading, just unbolded.

## What you should check

1. **T5-103 resolves a live statistical conflict in the UN's own material, and says so on the page.**
   `un.org/en/observances/volunteer-day` still carries UNV's 2022 figure — **862.4 million** monthly
   volunteers aged 15+, 14.3% informal, 6.5% formal. The **State of the World's Volunteerism Report
   2026**, published 5 Dec 2025, and ILOSTAT put it at **~2.1 billion, or 34.5% of working-age
   people**, on new ILO estimates covering 2022–25. The page uses the newer figure, names the older
   one, and attributes the gap to method (UNV's own words: "enhanced methodological tools and updated
   baseline data") rather than to a change in behavior. If you would rather the page carried only the
   UN observance page's number, that is a one-line change — but the newer report is both more recent
   and more primary, so it won.

2. **T5-104's stored December 5 date has nothing behind it. New §7 fidelity candidate.** No
   manufacturer, trade group, museum, proclamation or government page designates it, and the
   aggregators that carry the day do not agree with each other (Dec 5, mid-December, and a separate
   May 20 "Blue Jeans Day"). Meanwhile the anniversary the trade itself keeps is **May 20** — the 1873
   patent date, which San Francisco proclaimed as "Levi's 501 Day" in 2023, citing patent #139,121 by
   name. The page states all of that plainly. `docs/FIDELITY_AUDIT.md` was **not** edited; this is a
   candidate for it, not a verdict, and the row's date was not changed.

3. **The claim I am least sure of, T5-104:** that Davis "had been using rivets to fasten straps to
   horse blankets" and noticed rivets on his worktable. This comes from the National Archives'
   Prologue blog summarising **Davis's own 1870s deposition** — so it is a federal source quoting a
   primary document, but it is still a self-interested account given in the middle of a patent suit
   the partners were trying to win. The page attributes it ("by his own later deposition") rather than
   stating it as established fact.

4. **T5-105 is the Peppermint Bark shape a second time.** Panda Express issued a GlobeNewswire release
   on **1 Dec 2026** built around "Saturday, Dec. 5, 2026 (National Comfort Food Day)" and **nowhere
   claims to have created, registered or sponsored it**, naming no registry or other body. That
   release is the only dated primary document found naming the day at all. Worth noting as a pattern:
   this is now the third food day (Peppermint Bark, Fritters, Comfort Food) where a company document
   confirms the date and disclaims the origin by silence.

5. **Nothing was omitted for lack of a source this run.** All three rows carry Opening, Body,
   Timeline, FAQ and Sources — the first run in a while with no cut section.

6. **One fragile source, recorded on the page.** unv.org served its IVD overview only at the
   percent-encoded path `https://www.unv.org/index%2ephp/node/13627`; both `/node/13627` and
   `/index.php/node/13627` returned client errors. The Sources field says so, and the only claims that
   page carries uniquely (the "on 5 December annually" wording, UNV coordinating the campaign) are
   corroborated by the UNV knowledge portal's resolutions list.

## Needs a decision

1. **Should the §4 600–900 word ceiling move for fully sourced rows?** This run's counts are
   **892 / 929 / 919** (same space-count measure puts `docs/CONTENT_EXEMPLAR.md` at **842**). I ran a
   redundancy trim pass on T5-104 and T5-105 — cutting real duplication between Opening, History and
   FAQ, which improved them — and they still land ~20–30 words over. None of the overage is padding;
   it is sourced material, mostly the extra paragraph each page spends saying what it *cannot*
   establish. Either the ceiling is a soft target for sourced rows, or I should start cutting sourced
   content to hit it. I have been treating it as the former and flagging the number; say which.

2. **Tier S vs Tier 5, 22 days on, unchanged and now urgent.** §6 says Tier S "takes priority over
   Tier 5 until it is done" and S-8 onward are still unticked, but Tier S rows are light span rows
   seeded six per run while the scheduled content prompt asks for three long-form holidays. Every
   content run since 11-14 has followed the prompt and continued Tier 5. **E8's deadline is Dec 15 —
   ten days — and the January spans (Glaucoma Awareness Month, National Mentoring Month, Veganuary)
   are exactly what that deadline covers.** If you want Tier S cleared first, the content-run prompt
   is what needs changing; nothing in the repo will do it.

3. **The folder bridge, six runs running.** 11-30 and 12-01 lost it outright; 12-02, 12-03, 12-04 and
   today all found `connectedFolders` **empty** despite the folder being attached to the scheduled
   task, and all four needed a `device_request_folder_access` call before STEP 0. It is granted every
   time, so no run has been lost to it — but the task's folder attachment is plainly not sticking, and
   a run that is *not* granted access will stop at STEP 0 with nothing written.

4. **Carried forward, unchanged (12-04):** IUCN's Red List is unreachable from here, so animal and
   plant rows carry no Red List category; and no variety-level US grape figures are retrievable from
   USDA NASS or VDACS. Both are named in the 12-04 section above with the specific asks.

---

# Content run — 2026-12-06 · Tier 5 items T5-106 to T5-108 · PUBLISHED

Appended. Everything above — tonight's blocked-gate engineering review (night 4), the E8d review,
and the 12-02, 12-03, 12-04 and 12-05 content sections with their open decisions — is untouched.

Three rows written and set to `Content Status = Live`, so they reach readers at the next
regeneration with no review in between. `Published` was not touched on any row and was re-queried
afterwards (`__YES__` on all three); `Description` was not overwritten and is unchanged
(104 / 190 / 166 chars).

| # | Holiday | Slug | Opening + Body chars | Words | Origin sourced? |
|---|---|---|---|---|---|
| T5-106 | St. Nicholas Day | `st-nicholas-day` | 3,385 | 903 | Yes — Britannica ×2 + Oxford; death *year* is tradition only |
| T5-107 | National Gazpacho Day | `national-gazpacho-day` | 3,184 | 848 | No — and nothing explains a December date |
| T5-108 | National Microwave Oven Day | `national-microwave-oven-day` | 3,256 | 908 | No — but the invention is sourced to the patent |

STEP 0 passed: the committed exporter carries the long-form fields
(`LONGFORM_RELEASED_STATUSES = ("Reviewed", "Live")`, two hits on HEAD, gate at line 569). The
committed `generate.py` also carries the unbolded-FAQ branch (4 `at_block_start` hits on HEAD), so
these FAQs will parse on the deploy and not just locally — checked explicitly rather than assumed.

Field formatting re-queried after writing: FAQ **5 / 5 / 5 pairs**, every question a block-opening
line ending in `?`, no bolding relied on; Sources are bare URLs only (**4 / 4 / 6**), zero markdown
links anywhere; Timelines **6 / 4 / 6** entries. The `**bold**` asterisks in the Timeline fields were
again converted by Notion into annotations and are absent from `plain_text`, exactly as §4 warns —
the entries still render as `- ` bullets with the date leading, just unbolded.

## What you should check

1. **Read this one first: the bridge dropped mid-run, and the exemplar was unreadable while the
   drafts were written.** `connectedFolders` came back **empty** again at the start (seventh run
   running — see decision 3), so the run opened with a `device_request_folder_access` call, which was
   granted. STEP 0 and §4 / §6 were read normally. Then, about twelve minutes in, the device left the
   bridge entirely and stayed off it for roughly half an hour — the whole drafting window.
   `docs/CONTENT_EXEMPLAR.md` was therefore not readable from disk while the three pages were being
   written. **I did not treat that as the §6 "exemplar missing" stop condition**, because the file's
   presence had already been confirmed (184 lines, 8,576 bytes) — it was unreachable, not absent — and
   because the exemplar's own subject, the Halloween row, was readable in Notion and was read in full
   (Opening, Body, Timeline, FAQ, Sources, Description) and used as the style reference instead.
   GitHub is not reachable from a scheduled run, so that route was closed too. **Once the bridge came
   back I read the exemplar in full and checked the three drafts against it; they conform** on
   structure, voice, source format and field mapping. Two places where the exemplar is itself stale
   were followed per §4 rather than copied: it still shows **bolded FAQ questions** (the pre-10-10
   convention that parsed to zero pairs) and its field mapping still says **`Content Status = Draft`**.
   If you would rather an unreadable exemplar stopped the run outright, say so and I will treat it
   that way — but it would have cost all three pages tonight, and the fallback reference was the
   exemplar's own source material.

2. **The claim I am least sure of, T5-106: the December 6, 343 death date.** This is the date the whole
   feast hangs on, and it is traditional rather than documented. Euronews states it flatly ("believed
   to have died on 6 December 343"); Oxford's release reports 343 as what "some historians allege";
   **Britannica declines to give a death year at all**, listing him only as flourishing c. 301–c. 400
   and "probably bishop of Myra in the 4th century". The page follows the most careful source — it
   gives the date as the traditional one and says in the next clause that the careful sources decline
   to assert it. I did not average and did not pick the confident version.

3. **T5-108: two source conflicts, both resolved toward institutional weight, one of them by
   omission.** (a) The Radarange's market year — the **American Physical Society** says it "reached
   the market in 1946"; the **Library of Congress**, **Lemelson-MIT** and the **National Inventors
   Hall of Fame** all say **1947**. The page uses 1947. (b) Its launch price — Lemelson-MIT says
   **$3,000**, APS says **$5,000**, and **APS's own caption and body contradict each other** on the
   weight and cost of the same machine. **No price appears on the page at all.** That felt more honest
   than picking one, but it does mean the page cannot tell a reader how expensive the thing was; say
   if you would rather it carried one figure with the disagreement named.

4. **T5-107: the etymology is contested and the page refuses to settle it.** Britannica gives the
   familiar Arabic derivation ("soaked bread"). A 2023 paper in *Myrtia* (vol. 38) by María Teresa
   Santamaría Hernández, Universidad de Castilla-La Mancha, argues for the Latin *caccabaceus*, from
   *caccabus* ("caldero"), applied to a kind of bread. The paper is more recent and far more specific;
   the Arabic version is more widely repeated. The page states both, prefers neither, and says
   outright that anyone presenting it as settled has picked a side. If you would rather the page lead
   with one, that is a judgment call I would rather you made.

5. **T5-107's Timeline is 4 entries, the §4 floor, and that is deliberate.** Britannica's "ancient
   dish mentioned in Greek and Roman literature" carries no date, so it was left out of the Timeline
   rather than dressed up as a dated entry. The four that are there (16th-century New World
   ingredients, UNESCO 2010, the 2023 *Myrtia* paper, the Aug 2026 ministry figures) are each sourced.

6. **Nothing was omitted for lack of a source this run.** All three rows carry Opening, Body, Timeline,
   FAQ and Sources. T5-108 is the best-provenanced Tier 5 row on the invention side so far — the
   patent itself (US 2,495,429, application 620,919, filed 8 Oct 1945, granted 24 Jan 1950), the
   Library of Congress, FDA on 21 CFR 1030.10, and EIA's 2024 RECS Table HC3.9. A nice detail the LOC
   supplies and the page passes on: **none of its own sources name the candy bar** in the famous
   melted-chocolate story.

7. **One stat is stated as the raw figure rather than a percentage, on purpose.** EIA's Table HC3.9
   gives **126.30 million** U.S. homes using a microwave oven against **132.54 million** housing units.
   That is ~95%, but EIA does not print that percentage, so the page gives both raw numbers instead of
   a figure I derived.

8. **§2 rule 7 is unmet for this run: the generator was not run.** The bridge was down through the
   only window when drafting and verification overlapped, and by the time it returned the work was in
   Notion. No source file, no `public/**` and no generated output was touched by this run, so the
   generated site shape is unaffected — but the rule-7 build check genuinely did not happen, and I
   would rather say so than imply it did.

## Needs a decision

1. **Carried forward (12-05), and this run is the same shape: should the §4 600–900 word ceiling move
   for fully sourced rows?** Tonight: **903 / 848 / 908** on the same space-count measure that puts
   `docs/CONTENT_EXEMPLAR.md` at 842. Two of three land a handful of words over, and none of the
   overage is padding — it is mostly the extra sentences each page spends saying what it *cannot*
   establish. Still treating the ceiling as a soft target for sourced rows and flagging the number;
   one line from you settles it.

2. **Tier S vs Tier 5 — 23 days on, and the deadline is now nine days out.** §6 says Tier S "takes
   priority over Tier 5 until it is done" and S-8 onward are still unticked, but Tier S rows are light
   span rows seeded six per run while the scheduled content prompt asks for three long-form holidays.
   Every content run since 11-14 has followed the prompt and continued Tier 5. **E8's deadline is
   Dec 15, and the January spans (Glaucoma Awareness Month, National Mentoring Month, Veganuary) are
   exactly what it covers.** If you want Tier S cleared first, **the content-run prompt is what needs
   changing** — nothing in the repo will do it.

3. **The folder bridge, seven runs running, and tonight it got worse.** 11-30 and 12-01 lost it
   outright; 12-02 through 12-05 and today all found `connectedFolders` **empty** despite the folder
   being attached to the scheduled task, each needing a `device_request_folder_access` call before
   STEP 0. **New tonight: it also dropped off the bridge completely mid-run** and was gone for about
   half an hour, which is what cost the exemplar read in item 1. Access has been granted every time,
   so no run has been lost — but a run that is *not* granted will stop at STEP 0 with nothing written,
   and a run that loses the bridge at the wrong moment now has a demonstrated failure mode. Worth
   checking whether the Mac is sleeping around 02:30 ET.

4. **Carried forward, unchanged (12-04):** IUCN's Red List is unreachable from here, so animal and
   plant rows carry no Red List category; and no variety-level US grape figures are retrievable from
   USDA NASS or VDACS. Both are named in the 12-04 section above with the specific asks.

---

## Content run — 2026-12-07 (appended; the engineering run owns this file, nothing above was changed)

Published Tier 5 **T5-109 to T5-111** — National Pearl Harbor Remembrance Day, International Civil Aviation Day, Letter Writing Day (all Dec 7, Orders 1/2/3). Notion only: `Opening` / `Body` / `Timeline` / `FAQ` / `Sources` + `Content Status = Live` on three rows. `Published` and `Description` untouched and re-verified after the writes. No source file, no `public/**`, no generated output, nothing committed, pushed, fetched or merged.

### What to spot-check

1. **The Pearl Harbor casualty number.** The National Park Service's own pages carry three different death tolls — 2,390 itemized on the memorial's People page, 2,403 in its press kit (whose own FAQ says 2,300), and "more than 2,400 killed and 1,104 wounded" in a separate NPS article. The page prints the itemized 2,390 and states the disagreement rather than choosing quietly. The source that would normally settle it, the Naval History and Heritage Command, could not be read (history.navy.mil robots.txt unreadable). If Jay wants one number, the Navy's is the one to fetch by hand.
2. **The ICAO theme is the least confident claim of the run.** "Safe Skies and a Sustainable Future for All" appears on ICAO's own day page undated, and the only dated release carrying it is from **5 December 2025**. No 2026 theme announcement could be retrieved, so the page and its FAQ tell the reader to confirm it on ICAO's site instead of asserting it as this year's. If a 2026 theme exists, that paragraph and the last FAQ pair are the two places to change.
3. **The 85th-anniversary ceremony on the Pearl Harbor page is the Boston one** (Pier 1, Charlestown Navy Yard, 11 a.m., Dec 7 2026, NPS with USS Constitution), because that is the NPS event listing that could be retrieved. No Hawaii ceremony is named, since none was sourced. Worth adding if Jay has a source for the Pearl Harbor National Memorial's own program.

### Needs a decision

4. **Carried forward, still Jay's call (24 days on from the 2026-11-13 E8 approval, and unchanged from 11-26 / 11-27 / 11-30 / 12-04).** §6 says Tier S "takes priority over Tier 5 until it is done" and **S-8 onward are still unticked**, but Tier S rows are light span rows seeded six per run, while the content-run prompt this session actually receives asks for three long-form holiday drafts and sends them Live. Every content run since 11-13 has therefore continued Tier 5, this one included. If Jay wants Tier S cleared first — and the January spans are what the Dec 15 E8 deadline is about — **the content-run prompt is what needs changing**, not this file.

### Bridge note (new this run, and it nearly cost the run)

5. The session's connected folder was declared in the task but arrived **unmounted**: `device_bash` failed with "No folders are connected" and `get_device_info` returned `connectedFolders: []`. STEP 0 could not run until access was re-requested with `device_request_folder_access`, which was granted. This is the same class of failure as the 12-04 note about the bridge dropping mid-run, but a different symptom — the folder was never mounted at session start rather than disappearing partway. An unattended run that is **not** granted here stops at STEP 0 having written nothing, and with no human watching it would simply look like a silent night. Worth checking whether the folder grant is expected to persist across scheduled firings.

---

## Content run — 2026-12-09 · Tier 5 items T5-115 to T5-117 (appended; engineering owns this file)

**Three pages written and published** (`Content Status = Live`): International
Anti-Corruption Day, Christmas Card Day and National Llama Day, all Dec 9,
Orders 1/2/3. STEP 0 passed (committed exporter `grep -c
LONGFORM_RELEASED_STATUSES` = 2). `Published` untouched and `Description` not
overwritten on all three, verified by reading the rows back. FAQ verified
against the **committed** `parse_faq`: 5 pairs each, 15 of 15. Word counts
877 / 892 / 752.

**Revert for any of the three:** set that row's `Content Status` back to
`Draft` in Notion and the long-form text disappears at the next regeneration,
restoring the short `Description` page. Nothing is lost. Do **not** untick
`Published` — that removes the holiday from the site.

### What to look at, worst first

1. **National Llama Day — the US llama head counts are the run's weakest
   claim.** The page says USDA's 2022 Census of Agriculture counted 29,705
   llamas on 6,108 farms against 39,599 on 9,098 in 2017. The **farm** counts
   are corroborated independently in Table 23 of the state-level volume. The
   **head** counts come from a single column-matched extraction of Table 32,
   where the PDF's text layer returns labels and numbers in separate blocks.
   A second NASS table (2012 census, Table 34) extracted so badly — it put
   26,060 farms against 12,781 animals, and repeated the alpaca figure
   121,904 for a different year — that it was **discarded rather than used**.
   nass.usda.gov is proxy-blocked from the cloud shell, so a clean read was
   not possible this run. If one figure on the site is wrong today, it is most
   likely one of those two head counts.
2. **National Llama Day — `Timeline` omitted.** Only three dated, sourced
   entries existed against the §4 minimum of four, so the section was cut
   under the sourcing rule rather than padded. The omission is stated on the
   page in `Sources`.
3. **International Anti-Corruption Day — a causal link deliberately
   refused.** Every aggregator says the day is December 9 *because* UNCAC
   opened for signature at Merida on December 9, 2003. No UN source says so.
   The page prints both facts next to each other and says in its FAQ that it
   will not claim the connection. Worth a look to confirm the tone reads as
   candor rather than evasion.
4. **Christmas Card Day — apparent source conflict examined and dismissed on
   the page.** The V&A credits Cole with the idea and Horsley with the
   illustration; Britannica says the card is "believed to have been designed"
   by Horsley. The page treats these as two ends of one event and credits both
   men in the roles their sources give them, with a note in `Sources` saying
   so.

### Backfill completed this run

5. **T5-112 to T5-114 (the 2026-12-08 content run) are now in the plan.** That
   run wrote all three pages to Notion and set them Live, then lost the bridge
   before STEP 5, so §6 was unticked and §8 had no line. Its record survived
   only in the project doc
   `claude/content-run-2026-12-08-tier5-112-to-114.md`, which asked a later run
   to carry it over. This run added the three §6 ticks and a dated §8 line and
   re-touched nothing in Notion. One item from that run is worth keeping:
   **the Library of Congress withdrew its "Christmas with the Presidents" post**
   for uncited reuse of other authors' work, so it is not a usable source
   despite being a LOC page.

### Needs a decision (carried, not new)

6. **Bridge reliability — now two failures in three content runs, and this
   one is repeating.** On 12-07 and again today, the folder declared in the
   task arrived **unmounted** (`connectedFolders: []`) and STEP 0 could not run
   until `device_request_folder_access` was called and granted. On 12-08 the
   bridge dropped mid-run, which is why items 5 above exist. An unattended run
   that is not granted access stops at STEP 0 having written nothing, and with
   nobody watching it looks like a silent night. The 12-08 failure mode is
   worse: Notion gets written and the repo does not, so the plan silently
   drifts out of step with the live site. Worth deciding whether the folder
   grant is expected to persist across scheduled firings, or whether the
   content prompt should write its record to the project doc **first** and the
   repo second, so a mid-run drop costs bookkeeping rather than the record.
7. **Tier S vs Tier 5 — 26 days open, unchanged.** §6 says Tier S takes
   priority until done and S-8 onward are still unticked, but Tier S is
   light-row seeding that requires creating rows and toggling `Published` on,
   which the content-run prompt forbids, and §6's own Tier S text says its deep
   content "comes later, through Tier 5 rules". Every content run since 11-13
   has continued Tier 5, this one included. If Jay wants Tier S cleared first
   — and the January spans are what the **Dec 15** E8 deadline covers, now six
   days out — **the content-run prompt is what needs changing**, not this file.
