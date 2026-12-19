# Review — 2026-12-19 · **no item started · stopped at hard rule 2 (night 9)**

**Nothing was changed tonight.** Hard rule 2 trips. The working tree still holds
the **2026-12-10 E8e** diff, uncommitted on its **ninth** morning:

```
 M scripts/README.md
 M scripts/export_from_notion.py
```

No source file, no generated output, no Notion write, nothing committed,
pushed, fetched or merged. The only files this run touched are `docs/REVIEW.md`
(this one) and §8 of `docs/EXECUTION_PLAN.md`.

**The diff has not moved in nine days:** +37/−0, non-`docs` diff SHA-256
**`f51a367c29c7…`** — byte-identical to the hash logged on 12-11 through 12-18;
mtimes still **2026-12-10 06:03 and 05:59 UTC**; nothing staged, no stashes,
nothing untracked (`--untracked-files=all`); `git reflog` top entry still the
12-09 pull, `.git/FETCH_HEAD` 2026-12-10 01:30.

**Pull before committing.** `origin/main` is **`20f58b2d`** (read via
`git ls-remote`, no fetch) against local `HEAD` **`c7176f48`** (Dec 9), so the
daily Action is healthy and this clone is **ten days behind**.

## What you should check

1. **The diff itself** — 37 lines, 16 of them one `SPAN_RULES` entry (10 of those
   a comment), 21 a `scripts/README.md` subsection. The five dates it produces
   are 2027 May 3–7 · 2028 May 8–12 · 2029 May 7–11 · 2030 May 6–10 ·
   2031 May 5–9; check them against nea.org/TAW.
2. **Then pull, then commit, and only then set `Span = Week` in Notion** —
   that order (decision 1). The full E8e review is no longer in this file; it is
   filed verbatim at `claude/run-log-2026-12-18-engineering-gate-blocked.md`
   in the Claude project.
3. Nothing is broken on the live site. `/`, `/january/`, `/february/`,
   `/awareness/`, `/holiday/national-teacher-appreciation-week/`,
   `/day/2027-05-03/`, `/holiday/kwanzaa/` and `/sitemap.xml` all **200**; live
   sitemap **3,281 `<loc>`**, matching tonight's build.

## How I verified (hard rule 7)

Generator into `~/tw-20261219`, **never** `public/`; assets seeded first (13
files: `styles/`, `ads/`) so `asset_versions()` was exercised.

- **exit 0**, **zero `WARNING` in stdout**
- stderr 175 bytes — the known stale-`people.json` line, now **69 days** against
  a threshold of 45 (decision 4)
- **5,770** generated files / **3,281** generated HTML (raw `find` 5,783 / 3,285,
  net of the 13 seeded assets and the 4 ad units), **2,472** `.ics` feeds
- report keys `unresolved_holidays`, `unknown_types`, `pages_skipped`,
  `stale_month_files`, `occasions_problems`, `span_problems` **all empty**;
  `spans_total` 8, twelve `month_hubs`, `awareness_index: true`,
  `people_dates` 366, `cards_enabled` false, `occasions_total` 0; span months
  Jan 4 / Feb 3 / Mar 1 / Dec 2 — identical to the last eight nights
- throwaway sitemap **3,281 `<loc>`**; a second run into the same directory
  returned **`month_diffs: {}`** and changed no file count — idempotent
- `generate.py`, `scripts/templates/`, `public/` and `wrangler.jsonc` confirmed
  byte-identical to `HEAD`, so that is the **committed** generator's behaviour,
  not the uncommitted diff's
- working tree byte-identical before and after (same `f51a367c29c7…`)

The 12-10 fixture and blast-radius work was **not repeated** — the diff hash
proves nothing has changed, and a ninth re-derivation would buy nothing.

**Notion, read-only, no write:** `National Teacher Appreciation Week` still has
**`Span` empty**, `Recurrence` Floating, `Published` checked, `Content Status`
Live — still a day row, so decision 1's hazard has **not** fired and nothing
has been dropped.

**Home page** read "Today, Friday December 18" at 05:56 UTC on the 19th — the
documented lag before the day's Action lands (§5 E3's CLS note), not a fault.

## Needs a decision

Seven open, none new tonight. Numbers 1–3 are what actually restart the queue.

1. **Commit E8e, then convert the Notion row — that order.** `build_span()`
   skips a Floating span with no committed `SPAN_RULES` entry, so setting
   `Span = Week` before the commit lands drops the live page out of the site,
   the sitemap, `search.json` and every feed. After the commit the row needs
   `Span = Week` and nothing else. Say the word and the next run does it.
2. **`/january/` and `/february/` submitted for indexing** — the last unmet E8
   bullet; its **2026-12-15 deadline passed four days ago**. Needs you in Search
   Console, or the two URLs added to the indexing task's own prompt. A run's
   attempt to write them into that task's log was refused by this session's
   permission layer on 12-10 and has not been retried.
3. **`/day/2027-05-03/` disappears when the row converts** — it is live and in
   the sitemap today, and exists only because this week row is the single
   observance on that date. Options and a recommendation (generate a dated page
   when a span starts that day) are in the 12-10 review.
4. **`scripts/people.json` is 69 days stale** against a 45-day threshold and
   warns on every nightly Action run. One command: `python3
   scripts/build_people.py`, then commit. Carried 29 nights.
5. **§5's E8b text is stale** — it still says Kwanzaa "was deliberately NOT
   converted" when it is converted and live (`spans_total` 8 against the prose's
   seven). Rule 4 stops a run rewriting an approved queue item, so this needs
   one word from you. **Seven days** before its own 2026-12-26 date.
6. **Tier S vs Tier 5 in §6** — 36 days open, re-raised by nearly every content
   run. If Tier S should be cleared first, the content-run prompt is what needs
   changing, not §6.
7. **The review loop itself.** Fifteen review notes unread, and **fourteen of the
   last seventeen engineering runs were re-verifications of this one 37-line
   diff.** Nothing is technically blocked: a pull, a commit and three rulings
   restart the queue, and E8e's remaining sub-items (Hanukkah's range bounds,
   Ramadan, Oktoberfest's `_redirects`) are each waiting on a judgment call that
   an unattended run must not make.

## Note on this file

Rule 6 says `docs/REVIEW.md` is overwritten each run. Seven runs declined to,
because it held the only copy of the 12-10 E8e review; the 12-18 run filed that
review to the Claude project, so tonight the overwrite is finally literal.
The nine content-run sections that had accumulated here are preserved — four
already had their own project doc, and the other five (12-11, 12-13, 12-14,
12-16, 12-17) were filed tonight, verbatim, to
`claude/content-run-review-sections-archive-2026-12-11-to-12-17.md`. Nothing was
lost, and this file is back to being a two-minute read.

---

## Content run — 2026-12-19 · T5-145 to T5-147 (appended, nothing above overwritten)

Three Tier 5 pages published to Notion at `Content Status = Live`. Repo changes are
`docs/` only: three §6 ticks, one §8 Run Log line, and this section. `Published` was
not touched on any row, `Description` was not overwritten, and nothing in `scripts/`,
`public/` or `scripts/holidays.json` was read for writing or changed.

| # | Holiday | Date / Order | Words | Origin sourced? |
|---|---|---|---|---|
| T5-145 | National Wreaths Across America Day | Dec 19, Order 1 | 862 | Yes — fully, government + sponsor |
| T5-146 | National Hard Candy Day | Dec 19, Order 2 | 899 | **No — cut, stated on the page** |
| T5-147 | Look for an Evergreen Day | Dec 19, Order 3 | 899 | **No — cut, stated on the page** |

### What to spot-check

1. **T5-145's two WJLA-only figures.** The $17 sponsorship price and the "more than
   $28 million in 2024" vendor payment come solely from WJLA's I-Team report. Both are
   the kind of number that moves, and the price in particular may already be stale.
   If you would rather the page carried no price, it is one sentence in `Body` and one
   in How to observe.
2. **T5-145's candor paragraph.** The page states, with the organization's response
   alongside, that Worcester Wreath is the sole supplier through 2026, that family
   members sit on both boards, and that CharityWatch has withheld a grade. §4's Voice
   rule asks for exactly this where a history is commercial, but it is the first time a
   Tier 5 page has carried a live governance controversy, so it is worth your eye.
3. **T5-146's hard-candy boiling gloss.** "Boiled until nearly all the water is driven
   off" is stated without a temperature because no consulted source gives one. It is
   the least load-bearing sentence on the page and can go.

### Needs a decision

4. **DATE FIDELITY — new §7 candidate. `FLOATING_RULES` pins
   `national-wreaths-across-america-day` to the third Saturday of December, and the
   designated Saturday is not fixed.** The Senate has named the second Saturday in
   2008, 2019, 2024 and 2025 and the third in 2017, 2022 and 2023; the sponsor
   announces the date each year and publishes no rule. The rule produces the correct
   **Saturday, December 19, 2026** — confirmed twice from the sponsor's own pages — so
   nothing is wrong on the site today, and it will be wrong in the next
   second-Saturday year. The rule and the row were left untouched, because a
   `FLOATING_RULES` change is a source change and yours to make. Options: (a) leave it
   and correct the row annually, (b) change the rule to the second Saturday and accept
   the inverse error, or (c) treat the row as a lookup like National Small Business
   Week, with `Verified Through` set each year. The page itself is already honest about
   it: the opening and the FAQ both say the date moves and that no published rule fixes
   it, so no reader is misled either way.
5. **The `FAQ` and `Timeline` property descriptions in Notion are stale.** Both still
   instruct that questions and timeline years be wrapped in `**bold**`, which §4 records
   as the formatting that silently parsed to zero FAQ pairs before 2026-10-10. The
   drafts followed §4 and the run prompt, not the field descriptions. Editing a property
   description is a schema change in your source of truth, so it was not done — but any
   future writer reading the field hint instead of the plan will reintroduce the bug.
6. **Sixth consecutive run that arrived with no connected folder.** 12-08, 12-15, 12-16,
   12-17, 12-18 and tonight. Access to
   `/Users/digitashealth/Documents/GitHub/todaycelebrates` was re-requested and granted
   each time, so the runs complete, but the task's folder attachment is not surviving
   into the session and every run spends its first call recovering from that.
7. **Tier S vs Tier 5 — 36 days open.** §6 says Tier S "takes priority over Tier 5 until
   it is done" and S-8 onward are unticked, but Tier S rows are light span rows seeded
   six per run, while the content-run prompt asks for three holidays at publication
   depth. Every content run since 11-13 has followed the prompt. **Resolving this means
   editing the content-run prompt, not the plan.**

### The revert

Setting a row's `Content Status` back to **Draft** in Notion removes its long-form text
at the next regeneration and restores the short `Description` page. Nothing is lost.
