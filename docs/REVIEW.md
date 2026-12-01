# Review — 2026-12-01 · GATE BLOCKED, no engineering item started

**Twelfth consecutive blocked night** (fifteenth lost night in seventeen). The last
engineering item to land in the working tree was **E8c on 2026-11-19**. Nothing was
changed tonight outside `docs/`.

**Bottom line for the morning:** the pending diff is unchanged — still the 2026-11-19
E8c work, byte-for-byte what its own review described, now verified against a
**thirteenth** generation date. It needs one action from you: **pull, then commit.**
Two things are newly urgent:

1. **E8d's 2026-12-15 deadline is 14 days out and unreachable at the current rate.**
   E8d needs `generate.py`, which is inside the pending diff, so it cannot start until
   you commit. Needs a scope or staffing decision tonight-ish, not another night of
   waiting.
2. **Today is a span start day.** Committing the diff changes *today's live page*
   (`/day/2026-12-01/`: "7 Holidays & Observances" → "8"), not just future ones. That
   is correct behaviour, but it is the first time the commit has a same-day visible
   effect, so it is worth knowing before you click.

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

Returned five files → **stopped, no item started, nothing stacked.**

- Non-`docs` diff SHA-256 **`b0f959ea200e54846439e7e9983c8a56e03b7451813442eec80c28599a3aa5fa`**
  — **identical to every night 11-20 through 11-30.** Frozen 12 days, not growing.
- `+438 / -51` across the five files. mtimes still 2026-11-19 06:04–06:12.
- No untracked files (`--untracked-files=all`), nothing staged, no stashes.
- **`origin/main` has moved again to `938b810b`** (was `9fbd0b37` on 11-30); local `HEAD`
  is still `de9cee3b`. Those are the daily Action's own commits, so this clone and its
  `scripts/holidays.json` are stale. **Pull before committing.** Checked with
  `git ls-remote` — no fetch, no packs written.

## What I changed

Only `docs/`:

- `docs/REVIEW.md` — **overwritten**, per §2 rule 6, for the first time in twelve runs.
- `docs/REVIEW-ARCHIVE-2026-11-30.md` — **new.** A byte-identical copy of the previous
  2,192-line `REVIEW.md` (verified with `cmp`), made *before* the overwrite. See
  `## Needs a decision` item 4.
- `docs/EXECUTION_PLAN.md` — one appended Run Log line in §8.

No source file touched. `public/` never written. No Notion write. Nothing committed,
pushed, fetched or merged.

## How I verified (hard rule 7)

Committed generator (`git archive HEAD` into a throwaway dir, so `HEAD`'s templates with
`HEAD`'s code) and the pending generator, both into throwaway dirs under `$HOME`, at
`--today 2026-12-01`:

- Each **exit 0**, **zero WARNING lines in stdout**, **5,732 files** (5,731 on 11-30 — the
  dataset grew by one page via the daily Action's export).
- **Exactly 266 files differ, 0 added, 0 removed** — 140 perennial `/<month>-<day>/`,
  110 dated `/day/`, 14 `/category/`, plus `/categories/` and `/about/`. The
  **thirteenth** generation date to reproduce 266 with the same split.
- Critical negatives all hold: **0 of 4,914** `/holiday/**` files, **0 of 2,472 `.ics`**,
  **0 of 15** `data/**`, `sitemap.xml`, the home page and `/dates/` all byte-identical.
- Pending run **idempotent**: 0 of 5,732 file hashes changed on a second run.
- `span_problems` **empty** in both reports; 7 spans, 7 span day-starts, 64 span feed events.
- **Decision 3 checked both ways on today's page:** `/day/2026-12-01/` is a *start* day, so
  the count goes 7 → 8 in `<title>`, meta description, OG/Twitter description, `ItemList`
  JSON-LD (`numberOfItems`), hero meta and intro. The `<h1>` is **unchanged**
  ("Everything December 1, 2026 celebrates"), and the span renders as row 08 with a
  `Month` tag and no calendar button — exactly as E8c's review claims.

**One stderr WARNING, in both generators, unchanged in kind since 11-21:**

```
WARNING: scripts/people.json was generated 2026-10-11 (51 days ago); the living-people
lists may be out of date. Re-run python3 scripts/build_people.py and commit the result.
```

51 days against a `PEOPLE_STALE_DAYS = 45` threshold. The same path emits
`::warning title=People data is stale::` in CI on **every** nightly Action run. Exit still
0, page output unaffected, 266-signature unchanged. **Not fixed here:** it is generated
output (rule 3), not a §5 item (rule 4), and needs network access to Wikipedia/Wikidata.
Carried as decision 3.

## Live site tonight (read-only `curl`, no writes)

- `/day/2026-12-01/` → 200, still **"7 Holidays & Observances"**, **no** E8c side block.
- `/holiday/national-impaired-driving-prevention-month/` → 200 (span pages render
  identically under both generators, which is why 0 of `/holiday/**` differ).
- `/sitemap.xml` → 200, **3,243** `<loc>` (3,242 on 11-30).
- `/january/` → **404**. `/awareness/` → **404**. E8d unbuilt.

## What you should check

1. **Pull first** (`origin/main` is at `938b810b`, you are at `de9cee3b`), then review the
   five-file diff in GitHub Desktop and commit it. That is the single unblock.
2. Know that committing changes **today's** page (7 → 8), not only future ones.
3. Confirm you are happy with the fresh `REVIEW.md` + archive file arrangement, or tell me
   to go back to prepending (decision 4).
4. Decide E8d's Dec 15 scope (decision 1).

## Needs a decision

**1. E8d's 2026-12-15 deadline — 14 days left, and it is now the binding constraint.**
E8d requires `generate.py`, which is inside the pending diff, so **it cannot start until
you commit.** At fifteen lost nights in seventeen, 14 days buys roughly 3–4 productive
nights against an E8d estimate of 5–8. Options, cheapest first:
   - **Narrow to the literal requirement.** §5's hard deadline is only `/january/` and
     `/february/` live, in the sitemap and submitted for indexing — not all twelve hubs
     plus `/awareness/`. That is a strictly smaller job and the narrowest path to the date.
   - **Move the date.** Nothing downstream of Dec 15 is named in §5 except Kwanzaa's
     separate 2026-12-26 span deadline, which E8b already satisfies.
   - **Do it interactively with me in one sitting**, rather than across unattended nights.

   I cannot pick one of these: it is a scope decision on a live site.

**2. The loop cannot break itself — now twelve nights old.** A correctly-working rule 2
means an unattended run can never clear its own gate. So either commit the diff, or pause
the nightly engineering task until you can. Twelve of the last seventeen nights have
produced only this note. If you want the nights to keep being useful while the gate is
blocked, the plan needs a rule for it (e.g. "if blocked, verify and report only" — which
is what these runs already do in practice, but as a deviation rather than by design).

**3. `scripts/people.json` is 51 days stale** and firing a CI warning on every nightly
Action run. It is generated output and not a §5 item, so I will not touch it. Either run
`python3 scripts/build_people.py` and commit, or raise `PEOPLE_STALE_DAYS` if 45 is too
tight. Unchanged for eleven nights.

**4. How this file should work — I ended an eleven-night deviation, please confirm.**
§2 rule 6 and the run prompt both say `docs/REVIEW.md` is *overwritten* each run. The runs
from 11-20 to 11-30 **prepended** instead, to avoid destroying the 2026-11-19 E8c review —
the written case for the diff you are being asked to commit — which is **not** in
`HEAD` (`HEAD`'s copy stops at 2026-11-17). The file had reached **2,192 lines** and
thirteen stacked reviews, which defeats the purpose of a two-minute read.

Tonight I followed the rule and overwrote, but copied the old file verbatim to
`docs/REVIEW-ARCHIVE-2026-11-30.md` first (`cmp`-verified identical), so nothing is lost.
Worth knowing: **the content task also appends to `REVIEW.md`** — the archive holds its
11-19 through 11-29 content-run sections, including open content-queue decisions you may
not have read. Those are now in the archive only, and the content run will append to the
fresh file from here.

Three ways to settle it, your call: (a) keep this — overwrite each night, archive when the
file matters; (b) go back to prepending and amend rule 6 to match; (c) split the file, so
engineering and content runs each own their own review file. (c) is the real fix, since two
tasks writing one overwritten file is the underlying problem.

**5. `docs/FIDELITY_AUDIT.md` is still behind** `docs/REVIEW.md` on date-fidelity
candidates (latest date it references is 2026-11-22). A `docs`-only transcription the gate
would not block, but it is neither a §5 item (rule 4) nor this run's one item (rule 5), so
I left it. Carried unchanged.
