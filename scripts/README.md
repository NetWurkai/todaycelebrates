# scripts/

## `holidays.json`

The canonical, Notion-independent source of truth for every holiday on the
site — currently ~2,439 entries (2,345 Annual, 94 Floating) covering a full
rolling year. Each entry has `slug`, `name`, `category`, `description`,
`recurrence` (`"Annual"` or `"Floating"`), and either a fixed `month`/`day`
(Annual) or a `floating_rule` (Floating) — plus a `display_order` used to
keep each day's holiday list in its original, deliberate order across
regenerations.

**This file is a build artifact, not something to hand-edit.** It is
regenerated from Notion by `export_from_notion.py` on every daily run;
Notion is the source of truth. (It was bootstrapped once in Phase 3 from
the live site's then-502 hand-reviewed pages, which is why older notes
describe it as site-derived.)

## `templates/`

Hand-editable source templates. Edit these, never the generated files in
`public/` — they are overwritten on every run.

| Template | Renders to |
| --- | --- |
| `index.html` | `public/index.html` (home: today's table, calendar, "coming up") |
| `holiday.html` | `public/holiday/<slug>/index.html` (was `PAGE_TEMPLATE` in `generate.py`) |
| `day.html` | `public/day/YYYY-MM-DD/index.html` |
| `page.html` | `/about/`, `/categories/`, `/category/<slug>/` |
| `partials/head.html` | shared `<head>` boilerplate: analytics, icons, stylesheets |
| `partials/header.html` | global header and navigation (`/styles/site.css` styles it) |
| `partials/footer.html` | footer and the "link copied" toast |
| `partials/icons.html` | the SVG icon sprite the buttons reference |
| `partials/scripts.html` | the script tags every page ends with |

Every page template pulls the partials in through `<!--TC:HEAD_COMMON-->`,
`SITE_HEADER`, `SITE_FOOTER` and `SITE_SCRIPTS`, so a navigation or footer
change is a one-file edit. The partials must never contain today's date: that is
what keeps the permanent `/day/` pages byte-identical from run to run.

All templates use `<!--TC:KEY-->` markers, substituted by `fill()`. That's
deliberate rather than `str.format()`: these files are full of CSS and JS
braces, and escaping every one would be a reliable source of bugs. An unfilled
marker raises instead of shipping a stray HTML comment to the live site, and
`<!--TC-ONLY ... -->` blocks are maintainer notes stripped from the output.

**Home page parity rule.** The home page ships today's list and calendar baked
into the HTML (so there is no layout shift and crawlers see real names), and its
inline script rebuilds the same markup when a visitor picks another day or
month. `obs_row()` and `calendar_html()` in `generate.py` and `obsRow()` /
`renderCalendar()` in `index.html` must stay identical; change one, change both.

## Site styling and behaviour

- `public/styles/site.css` — the whole design ("Almanac"): colour tokens in
  `:root`, header, tables, pills, buttons, layout. System fonts only. Colour is
  used as fill, never as thin text on white (contrast).
- `public/styles/ads.css` — ad slot sizes and reservations (unchanged rules,
  adapted to the new layout: the sidebar `rail` slot shows from 900px up).
- `public/js/site.js` — share (Web Share API, falling back to copy), copy link,
  add-to-calendar (an `.ics` built in the browser), search and jump-to-date.
  No dependencies; nothing in it changes layout on load.
- `public/styles/holiday.css` — no longer referenced by any page; safe to delete.
- Category pill colours and titles live in `CATEGORY_STYLE` in `generate.py`.

## Generated data

- `public/data/v2/YYYY-MM.json` — per-month calendar data, built from the same
  index as the `/day/` pages: `{ "2026-10-9": [[name, slug, category, yearly]] }`.
  The older `public/data/YYYY-MM.json` files are no longer written; they stay
  only so pages cached from before the redesign keep working and can be deleted
  a few days after launch.
- `public/data/search.json` — `[[name, slug], ...]` for the header search,
  fetched the first time the search box is focused.

## URL model — what owns what

Three layers, deliberately separated so they don't compete for the same
queries:

| URL | Owns | Lifetime |
| --- | --- | --- |
| `/` | **Today.** Always the current date, with today's real holiday names rendered into the HTML at build time, plus the interactive calendar. | Evergreen; content changes daily |
| `/day/YYYY-MM-DD/` | **One specific date.** Permanent dated record, with the weekday, the observance list, and the year-specific note about which entries moved. | Permanent once published |
| `/<month>-<day>/` | **One calendar date, any year** (`/october-8/`). The observances that fall on it *every* year, plus a note naming the years a rule-dated one lands there. The page for the recurring query. | Permanent; refreshed, not rewritten |
| `/holiday/<slug>/` | **One observance.** Always shows its *next* occurrence. | Evergreen; one URL forever |
| `/dates/` | **The hub for the 366.** Every date of the year grouped by month, with each date's fixed-date count. Linked from the header nav and the footer on every page. | Evergreen |
| `/holidays/<year>/` | **One year of the dated archive** (`/holidays/2027/`). Every date that year has a `/day/` page for, grouped by month, with each date's weekday and observance count. The index of the archive, not a page that competes for a query. | Evergreen; the current year's grows daily |
| `/<month>/` | **One calendar month** (`/november/`). The awareness months, weeks and seasons that run through it, each with the dates of its next occurrence, followed by every date in the month. The page for "what awareness month is it". | Evergreen; refreshed as spans roll |
| `/awareness/` | **The hub for the twelve month hubs.** Every awareness month, week and season on the calendar, grouped by the month it runs in. Linked from `/dates/` and from all twelve hubs. | Evergreen |
| `/category/<slug>/`, `/categories/`, `/about/` | Browse-by-theme lists and the About page. | Evergreen |
| `/occasions/<slug>/`, `/occasions/` | **Submitted occasions (E6).** Paid listings people buy a place for, each reviewed by a person before publication. Not observances, never under `/holiday/`, never in Event structured data, never in a calendar feed. | As long as the listing is approved |

Calendar feeds (`/calendar.ics`, `/category/<slug>/calendar.ics`,
`/holiday/<slug>/event.ics`) sit alongside these but are not pages and are not
in the sitemap — see "Calendar export (E5)".

Each page self-canonicalises. `/` is not canonicalised to today's dated page or
vice versa — they're different pages with different jobs, and collapsing them
would either stop `/` ranking for "what holiday is today" or stop the dated
archive being indexed at all. The same reasoning holds for `/october-8/` and
`/day/2026-10-08/`: the perennial page is the one meant to rank for "October 8
holidays", the dated page is the record of that one October 8, both are
self-canonical, and both stay in the sitemap. Neither carries a cross-domain
`rel=canonical` to the other.

Why the homepage is built at generate time: it used to render entirely
client-side, so the HTML a crawler received had a `—` where the date belonged
and empty containers where the holidays belonged. The baked markup must match
what `index.html`'s own `renderDay`/`renderCalendar` produce for the same day,
since that script re-renders the same elements the moment it loads — if you
change one side, change the other.

### `/day/` archive behaviour

`DAY_ARCHIVE_START` in `generate.py` is the archive's start line (currently
2026-10-08, the launch date). Every date from there through the end of the
forward window gets a page; dates with no observances get none.

Past pages are **regenerated every run and come out byte-identical**, because
`build_day_index()` derives a date's contents only from the holiday data and
the date itself — never from "today". That's what lets the archive stay in sync
with sitewide chrome changes (a new analytics tag, a footer edit) without
churning git or drifting. It also means a past page reflects the *current*
Notion data for that date, so adding an observance to a date retroactively
updates that date's historical page — correct for "the calendar for that date",
worth knowing if you'd expect a frozen snapshot instead.

Do not move `DAY_ARCHIVE_START` backwards casually: that backfills dated pages
for dates the site never covered, which is a content decision (and a
near-duplicate-content risk), not a tweak. Moving it forward orphans pages that
are already published and indexed.

## `generate.py`

Pure function: `holidays.json` + a site's `public/` directory + a "today"
date → regenerated `public/data/v2/YYYY-MM.json` month files, regenerated
`public/holiday/<slug>/index.html` pages, `public/day/YYYY-MM-DD/index.html`
dated pages, `public/index.html`, and a regenerated `sitemap.xml`.
No Notion dependency, no network calls — safe to run repeatedly and to
call from a future scheduled job (see roadmap.md's Phase 4 plan for a
daily GitHub Actions workflow).

Each run picks every holiday's *next* occurrence on or after "today" —
this year's date if it hasn't passed yet, otherwise next year's — so a
holiday quietly rolls forward a year once its date has passed, and
everything else regenerates byte-identical. That's the whole "auto-recur"
behavior: re-run this, `git diff` shows only what actually needs review
(holidays that just rolled to a new year), and Jay pushes when it looks
right.

```
python3 scripts/generate.py \
  --holidays scripts/holidays.json \
  --site public \
  --today 2026-09-13 \
  [--templates scripts/templates] [--dry-run] [--report report.json]
```

`--dry-run` computes and reports without writing anything — useful to see
the diff size before committing to it. The report's `occurrences` map
gives the computed date for every slug, which is worth spot-checking
after adding a new floating rule or extending a lookup table.

### If a holiday's date can't be resolved

A floating rule can stop producing a date — most commonly a `lookup_table`
that has run out of hand-confirmed years. When that happens the generator
**skips that one holiday and finishes the run** rather than aborting:

- its existing `public/holiday/<slug>/index.html` is left exactly as it is
  (a stale date on one page beats deleting it or publishing a dateless one),
- it drops out of the `public/data/YYYY-MM.json` calendar listings until the
  rule is fixed,
- its sitemap entry is kept, with its previous `lastmod`,
- the slug appears in the report's `unresolved_holidays` and `pages_skipped`,
  and `main()` prints a `WARNING:` line per holiday to stderr.

This matters because the generator runs unattended: if one expired lookup
table raised, the daily workflow would fail and the **whole site** would
silently stop rolling holidays forward. Degrading to one frozen holiday,
loudly, is the intended tradeoff. When `GITHUB_ACTIONS=true`, the generator
also emits a `::warning::` workflow command, so a skipped holiday shows up as
a visible annotation on the Actions run summary rather than only in the log —
no workflow YAML changes needed to pick that up.

### Which years `next_occurrence()` looks at

For an **Annual** row it scans **nine** calendar years from today, not two.
Two is enough for any date that exists every year, but Feb 29 exists only in
leap years: with a two-year scan, Leap Day raised in three years out of four,
`main()` caught that as "unresolved", and no page was built for a date we
know perfectly well. Nine covers the widest real gap between leap years (eight,
across a non-leap century year such as 2100).

For a **Floating** row it still looks at this year and next, but a year whose
rule can't resolve is now **skipped rather than fatal**. A `lookup_table` whose
first hand-confirmed year is *next* year — which is what any newly added
administratively-dated holiday looks like for the rest of the current year —
used to raise on this year and be reported as having no date at all.
`super-bowl-sunday` was exactly that case. If *no* year resolves, the error is
re-raised, so an **expired** table still fails as loudly as before.

### Perennial date pages (`/october-8/`)

One page per calendar date with no year in the URL, 366 of them, February 29
included. Three of the four leading competitors have this URL and we did not;
it is the page that answers "what is celebrated on October 8" rather than one
year's version of that question.

**What goes on it, and what deliberately does not.** `build_perennial_index()`
splits a date's observances in two:

- **fixed-date (`Annual`) rows** are on that date every year, so they are the
  page's own content: the numbered table, the count in the title, the
  `ItemList` structured data.
- **rule-dated (`Floating`) rows** are *not* October 8 observances — they are
  observances that fall on October 8 in 2027 and 2032. They appear in a note
  that names those years, never in the table, and never in the count.

The year-specific angle — the weekday, and where a moveable observance goes
*next* year — stays on `/day/YYYY-MM-DD/`. That split is the only thing keeping
the two page types from being near-duplicates, so don't move the floating rows
into the table "for completeness": it would make the perennial page a copy of
whichever year was generated, and make it wrong the following year.

**`PERENNIAL_YEARS`** (10) is how many calendar years from the current one the
wider index pass examines, and it only affects that note. A `lookup_table` rule
that runs out of confirmed years simply contributes the years it has and lands
in the report's `perennial_index_skipped` — the three administratively-dated
rows are there today. That list is informational: unlike `unresolved_holidays`
it is not a warning, because a rule not reaching 2035 is normal.

**`PERENNIAL_EMPTY_PAGES`** (True, **decided by Jay on 2026-10-11**) decides
what happens to a date with nothing on it. 25 month-days have no fixed-date
observance and 6 have nothing at all in the window (Jan 3, Jan 6, Jan 12,
Jun 11, Jul 10, Aug 31 on 2026-10-11 — it was 8 the day before; the list
shrinks as rows land, so it is not a fixed set). True publishes all 366, so no
date in the year 404s and the URL stays guessable; False publishes only the
dates that have something, the prev/next ring skips the rest, and `/dates/`
lists them as plain text instead of links. It is a content decision, not a code
change.

**Navigation is a closed ring.** Prev/next and the "Nearby dates" rail wrap at
December 31, so every one of the 366 is reachable from its neighbours no matter
which one a crawler lands on — that is what keeps a date with nothing on it from
being orphaned. The cross-link to the dated pages is in the note at the foot of
the content; the other half of it is `PERENNIAL_LINK` in `render_day_page()`.

**The one value on these pages that moves.** Each table row carries the next
date this month-day comes round, because that is what the "Add to calendar"
button needs. So on the day after a date passes, that one page's rows roll to
next year's ISO date: **exactly one perennial page changes per day**, which is
the churn to expect in the daily commit. Everything else on the page is derived
from the calendar and the holiday data alone.

**Cache headers.** These pages sit at the top level, so `public/_headers` has
one rule per month (`/january-*` … `/december-*`) rather than a single splat,
which would match the whole site.

**Where they sit in the navigation** (decided 2026-10-11). The header's
**Calendar** tab and the footer's Calendar link point at **`/dates/`**, not at
`/#calendar` as they did before. Three reasons:

1. A sitewide nav link pointing at a homepage fragment is spent on something no
   crawler can follow and no second page can be reached through. Pointing it at
   a real page puts all 366 one click from every page on the site, which is what
   actually keeps them out of orphan territory — the prev/next ring alone makes
   them reachable, not discoverable.
2. `chrome_for("CALENDAR")` was already the chrome handed to `/day/` and
   perennial pages, so those pages were marking a nav tab current for a URL they
   had no fragment of. Now the tab and the pages agree.
3. The homepage calendar widget is unchanged and still reachable: `/dates/`
   carries the one link to `/#calendar`, and the homepage is the Today tab.

The breadcrumb hierarchy follows from that, on both page types:
`Today / Calendar / October 8` on a perennial page, and
`Today / Calendar / October 8 / Halloween` on a holiday page.

**Holiday pages link to the perennial page, not the dated one** (decided
2026-10-11). A holiday page lives forever at one URL, so its parent should too —
the dated page's URL changes every year, which makes it a poor breadcrumb
ancestor and a poor back-link. So the breadcrumb's date crumb and the
`&larr; See everything October 31 celebrates` back-link both point at
`/october-31/`. The specific dated page did not lose its inbound links: it is
linked from the **Date row of the spec list** (the `<time>` element is wrapped in
a link to it, which is also the more honest place for it) and from
*All N on October 31* in the "Also on" sidebar. Every holiday page carries at
least one link to its dated page — there is an assertion for that, because the
sidebar link is conditional and the spec row is not.

### Year indexes (`/holidays/2027/`)

E3's fourth bullet. One page per year the dated archive touches, built in
`year_index_html()` and derived entirely from `day_dates` — there is nothing to
configure and no list of years to maintain. A year's page appears on the run
that creates its first dated page, and the newest year's page grows as the
forward horizon moves, so on the day the horizon crosses a New Year a new year
index appears holding one date.

**Why the site needed one.** The 351 dated pages were reachable only one day at
a time: prev/next, the week rail, the homepage calendar widget, the sitemap.
Nothing let a reader — or a crawler following links rather than the sitemap —
see a year of the archive at once.

**Not to be confused with `/dates/`**, which indexes the 366 *year-less* pages.
These index one year's *dated* pages. Different question, different set of URLs,
no overlap in what they link to.

**Both ends of the archive are partial**, because it opens at
`DAY_ARCHIVE_START` and ends at the derived horizon below. So each page states
the range it covers in a sentence rather than rendering twelve month headings
with nine of them empty, and it names the count of dates inside that range that
have no page at all (a date with nothing on the calendar gets none — 18 of them
in 2027 as of 2026-10-12). Someone who came looking for March 2026 has to be
told the record does not reach back that far, not handed an empty March.

**Reachability**, which is what E3's acceptance criteria care about: every
dated page links to its own year index from the note block above the share
row (`YEAR_LINK` in `render_day_page()`, derived from the date alone, so past
pages still regenerate byte-identically), and `/dates/` links to all of them.
No new nav item: the tab row is already tight at 760px, and the Calendar tab
reaches `/dates/`, which reaches these.

**No CSS of its own.** The page reuses the hub's markup exactly — the `.plain`
wrapper, the two-column `.cat-list`, the `.list-side` rail.

### The dated archive's forward horizon is derived, not configured

`day_end = max(occurrences.values())` — the `/day/` archive and the month data
files run from `DAY_ARCHIVE_START` to **the furthest next occurrence in the
whole dataset**. So one long-cycle row quietly moves the horizon for the entire
site: publishing a Feb 29 row in October 2026 pushes it from Oct 2027 to Feb
2028 and creates ~142 dated pages in one run. That is the same class of content
decision as moving `DAY_ARCHIVE_START` backwards (above), so it is worth
knowing before adding a row whose next occurrence is more than a year out.

### `sitemap.xml` and `lastmod`

`lastmod` reflects when a page's content actually changed, not when the
generator last ran. Each URL's `lastmod` is carried forward from the
sitemap already on disk, and only pages this run created or changed get
today's date (the homepage counts as changed whenever any month data file
did). A URL with no previous entry gets today.

Don't "simplify" this back to stamping every URL with today — that was the
original behavior, and it both rewrote all ~2,400 URLs in every daily
commit (a 4,880-line diff a day) and told crawlers the entire site changed
daily when roughly ten pages had.

## Born on this day (`build_people.py` -> `people.json`)

Every perennial page (`/october-10/`) and dated page (`/day/2026-10-10/`) carries
a "Born on <date>" block with two separate sub-blocks:

- **Historic figures** - deceased people, ranked by Wikipedia language-edition count
  (sitelinks). That ranking is stable, so the list rarely changes.
- **Celebrities & public figures** - living people, ranked by a blend:
  `0.5*z(log sitelinks) + 0.5*z(log median daily pageviews, last 60 days)`, z-scores
  taken across all 366 dates. Sitelinks alone surface old politicians; pageviews
  alone surface whoever was in the news last week; the blend gives recognisable names.

The perennial page shows up to 10 per list (`PEOPLE_PERENNIAL_LIMIT`), the dated
page 4 (`PEOPLE_DAY_LIMIT`) plus a link to the perennial page. 12 are kept per list
in the data.

**Pipeline** (separate from the Notion pipeline; people never go through Notion):

```
Wikipedia "on this day" births ----+
Wikidata (sitelinks, birth/death) -+--> scripts/build_people.py --> scripts/people.json --> generate.py
MediaWiki pageviews (living) ------+          ^
                                    scripts/people_overrides.json (hand-kept)
```

`people.json` is committed, so a normal `generate.py` run needs no network. The
feature is simply off if the file is missing, and `generate.py` warns (and, in
Actions, annotates) when the file is older than 45 days (`PEOPLE_STALE_DAYS`).

**Refresh (about monthly, by hand - workflow files are protected, so it is not
scheduled):**

```
python3 scripts/build_people.py            # full build, resumable; cache in scripts/.people_cache/ (git-ignored)
python3 scripts/build_people.py --assemble-only   # after editing people_overrides.json only
python3 scripts/build_people.py --dates 10-10     # one date; --refresh re-fetches it
python3 scripts/build_people.py --fix-views       # re-fetch pageviews only, for dates flagged views_ok=false
```

A full build is ~366 dates and takes a few minutes on an ordinary connection.
Shared cloud IPs get rate-limited by Wikimedia; the script honours `Retry-After`,
and `--budget SECONDS` stops cleanly so a long build can be run in slices. Writes
are atomic per date, so an interrupted run resumes where it stopped.

**Rules the build applies** (all in `build_people.py`, constants at the top):

- A person is kept only if Wikipedia and Wikidata agree on the month-day *and* the
  Wikidata date has day precision. Julian-calendar dates after 1582 are dropped as
  ambiguous; pre-1583 dates tolerate the Julian-to-Gregorian shift. Conflicts are
  logged in `.people_cache/report.json`.
- Minimum notability: 25 sitelinks (historic), 20 sitelinks and 150 median daily
  views (living).
- Anyone with a recorded criminal conviction on Wikidata (P1399) is dropped
  (`EXCLUDE_CONVICTED`). This is blunt: it also drops fraud and tax convictions.
- Occupation deny-list: serial killers (`DENY_OCCUPATIONS`, label-checked at run time).
- `people_overrides.json` -> `exclude` removes a person by Wikipedia title or QID
  (currently 11 people: Nazi leadership, Stalin, Mussolini, jihadist leaders, an
  ICTY indictee); `include` adds one the build would not.
- A person who lands on more than one date (e.g. a disputed birth date) is dropped
  from all of them rather than guessed.
- Descriptors come from Wikipedia's own one-line summary, trimmed to ~70 characters;
  for living people only the lead clause is kept, because office-holder text goes
  stale ("current president of ...").

**Deliberately not done:** no `Event`/`Person` JSON-LD (a birthday is not an event
people attend, and it would put 8,800 entities into structured data); nothing
written to Notion; the homepage does not show people; people never appear in the
sitemap or on `/holiday/` pages. Removing the `<!--TC:PEOPLE_BLOCK-->` marker or
running with `--people /nonexistent` produces output byte-identical to before the
feature.

**Attribution:** each block ends with "Birth dates from Wikidata; names link to
Wikipedia." Wikidata is CC0. Descriptor text is paraphrased from Wikipedia
(CC BY-SA); it is short and every name links back to the article.

## `export_from_notion.py`

Pulls every `Published` row from the "Today Celebrates — Holidays" Notion
database and writes `holidays.json` in the exact shape `generate.py`
expects — this is the piece that replaces the Phase 3 site-scrape
bootstrap now that Notion is the actual source of truth going forward.

```
NOTION_TOKEN=secret_xxx python3 scripts/export_from_notion.py scripts/holidays.json
```

Requires a Notion **internal integration token** with access to the
database (one-time setup, see below). For each published row it reads
`Holiday`, `Date`, `Category`, `Description`, `Recurrence`, and `Order`
(used as `display_order` — falls back to sorting last if a row has no
Order set, so it's worth eyeballing that Order is actually populated
across the database if per-day ordering matters to you). Floating
holidays' actual date rules live in this script's `FLOATING_RULES` dict,
not in Notion — Notion only has an Annual/Floating switch, not "which
rule." Adding a new Floating holiday means adding its rule here by hand,
or `export_from_notion.py` skips the row with a warning.

### `FLOATING_RULES` — 102 entries, and which ones expire

Rule kinds (all computed in `generate.py`'s `compute_floating_date`):

| kind | means |
| --- | --- |
| `nth_weekday` | Nth given weekday of a month (Thanksgiving = 4th Thursday of Nov) |
| `last_weekday` | last given weekday of a month (Memorial Day, Earth Hour) |
| `nth_weekday_offset` | Nth given weekday of a month, then a day offset. This is how "weekday of the first full week" is expressed: the first full (Sun–Sat) week of a month begins on its first Sunday, so National Teacher Appreciation Day is 1st Sunday of May + 2. The offset may cross a month boundary on purpose — Oktoberfest opens 15 days before the first Sunday in October, which always lands in September. |
| `last_weekday_offset` | last given weekday, then a day offset (Administrative Professionals Day) |
| `last_weekday_before_date` | last given weekday strictly before a fixed date (Super Saturday) |
| `nearest_weekday_to_date` | given weekday nearest a fixed date (Advent Sunday ≈ Nov 30) |
| `after_labor_day_sunday` | the Sunday after Labor Day (National Grandparents Day) |
| `us_election_day` | Tuesday after the first Monday in November |
| `easter_offset` | signed day offset from Western Easter, computed via the Computus algorithm — no table needed, valid for any year |
| `offset_from_slug` | signed day offset from **another holiday in the dataset** (Black Friday = `thanksgiving-day` + 1), resolved recursively with memoization and cycle detection |
| `last_weekday_before_slug` | last given weekday on/before another holiday's date (World Sleep Day ≈ Friday before the spring equinox) |
| `next_friday_13` | special-cased in `next_occurrence` — a year can hold 0–3 Friday-the-13ths, so it scans forward from today rather than resolving "for a year" |
| `lookup_table` | hand-confirmed `{year: "MM-DD"}` — **the only kind that expires** |

**`lookup_table` holidays need periodic extension. Don't guess a date —
check an almanac or the organizing body, then add the year.**

Populated through **2036** (astronomical and lunar/lunisolar — equinoxes,
solstices, Chinese New Year, Diwali, Hanukkah, Tu BiShvat, Purim, Passover,
Ramadan, Eid al-Fitr, Islamic New Year, Naw-Rúz, Rosh Hashanah).

`yom-kippur` deliberately has **no table of its own**: it is 10 Tishrei, always
exactly nine days after the first day of Rosh Hashanah, so it is an
`offset_from_slug` off `rosh-hashanah` (checked against Hebcal for all eleven
years — identical in every one). One table to extend instead of two, and the
two can never drift apart.

Populated only through **2027**, because these have no formula at all
— the date is set administratively each year and has to be looked up:

- `national-teach-your-children-to-save-day` — the ABA sets it; **expires
  after 2027-04-27**
- `preakness-stakes` — the Maryland Jockey Club moved the 2027 race to
  May 23 and has not committed to a new permanent rule; **expires after
  2027-05-23**
- `belmont-stakes` — NYRA sets it each year, and the venue has been in flux;
  **expires after 2027-06-05**
- `super-bowl-sunday` — the NFL schedules the game each season. It has fallen
  on the second Sunday in February since 2022, but the league has not committed
  to that as a rule and has publicly discussed moving it if the season
  lengthens, so only announced dates go in the table. Holds **2027 only**
  (Feb 14, Super Bowl LXI) and **expires after 2027-02-14**. Add each later
  year from the NFL's own announcement; don't extrapolate "second Sunday"

Once one of those dates passes, that holiday is skipped with a loud warning
on every daily run (see `generate.py` above) until its table gains the next
year. The site keeps updating in the meantime.

Rows missing a required field (Category, Description, a valid Recurrence,
etc.) are skipped with a warning printed to stderr rather than failing
the whole run — one bad row shouldn't take down the daily site update.
As a safety net against a Notion outage or auth failure silently
returning an empty/partial result, the script refuses to write
`holidays.json` if the resulting holiday count would be zero, or would
drop by more than 20% from the previous run's count.

## Phase 4: daily automation

`.github/workflows/daily-regenerate.yml` runs `export_from_notion.py` →
`generate.py` → commits and pushes to `main` once a day (~08:00 UTC,
early morning US Eastern), reusing the existing Cloudflare Workers Build
auto-deploy on push. Also runnable on demand from the repo's Actions tab
(`workflow_dispatch`).

**Status: live since 2026-09-14** — the one-time setup below is done and the
workflow has been committing a regeneration every day. Occasionally GitHub
drops a scheduled cron run (it happened 2026-10-02); the next day's run
catches up automatically, so no intervention is needed.

**One-time setup, for reference / if the token ever needs rotating** (neither
of these can be done from a Claude session — both require signing in as the
account owner):

1. **Create a Notion integration:** go to
   [notion.so/my-integrations](https://www.notion.so/my-integrations) →
   "New integration" → give it a name (e.g. "Today Celebrates site sync")
   → under the workspace this database lives in → copy the "Internal
   Integration Secret" it gives you (starts with `secret_` or `ntn_`).
2. **Share the database with it:** open the "Today Celebrates — Holidays"
   database in Notion → `...` menu (or "Connections") → Connect to →
   select the integration you just created. Without this step the
   integration can authenticate but the query will return zero rows.
3. **Add it as a GitHub secret:** in the `NetWurkai/todaycelebrates` repo
   on GitHub → Settings → Secrets and variables → Actions → "New
   repository secret" → name it exactly `NOTION_TOKEN` → paste the
   integration secret from step 1.

After that, trigger the workflow once manually (Actions tab → "Daily site
regeneration" → "Run workflow") to confirm it runs clean before trusting
the schedule — check the run's logs for the generation report and any
`WARNING:` lines from the export step.


## Display ad slots

Self-served house ads — no ad network. Standard IAB units in conventional
positions, currently running placeholder creatives.

| Slot | Unit | Homepage | `/holiday/` | `/day/` | Loading |
| --- | --- | --- | --- | --- | --- |
| `leaderboard` | 728x90 desktop / 320x50 mobile | yes | yes | yes | eager |
| `incontent` | 300x250 | — | yes | yes (lists of 8+, after item 5) | lazy |
| `footer` | 300x250 | yes | yes | yes | lazy |
| `rail` | 300x600 | — | yes | yes | lazy |

The leaderboard sits *below* the hero, not above it: the hero image is the
likely Largest Contentful Paint element on these pages, and pushing it down to
make room for an ad would directly damage that metric.

The `rail` only appears at 1200px and wider, where there's genuinely room beside
the 760px reading column. Below that `.page-grid` stays `display:block`, so the
content column is pixel-identical to what it was before ads existed — verified
in Chromium at 1000px, ads on and off.

### What's running now

PodIQ house banners, HTML5 creative, one folder per size under
`public/ads/podiq/`:

| Slot | Creative |
| --- | --- |
| `leaderboard` | `/ads/podiq/728x90/`, with `/ads/podiq/320x50/` below 768px |
| `incontent` | `/ads/podiq/300x250/` |
| `footer` | `/ads/podiq/300x250/` |
| `rail` | `/ads/podiq/300x600/` |

The supplied set also includes 160x600 and 970x250, which no slot currently
uses. The original per-size zips are the master copies — keep them, they're
what an ad server or DSP wants.

**Shared assets.** Each size shipped self-contained, which meant four copies of
the same fonts and logo — 73% of the asset weight was duplicates, and a desktop
page showing three different sizes would download the same 24KB font three
times over. The repo copies are rewritten to point at `/ads/podiq/shared/`
instead, so one download serves every slot on the page. If you re-export the
banners, redo that rewrite (it's just `fonts/` → `../shared/fonts/` and the two
PNG paths in each `index.html`).

**Click-through** lives in each banner's own `index.html`, in the `clickTag`
variable near the top. It is not set in `house.js`.

### Changing what runs

**Edit `public/ads/house.js`. That is the only file involved.** It takes two
kinds of creative:

- **HTML5 banner** — `type: "html"` plus `src` pointing at the folder. Served
  in an iframe; it does its own click handling via its clickTag, so it never
  gets wrapped in a link.
- **Image** — `img` plus an optional `href`. Wrapped in a link with
  `rel="sponsored noopener"` when `href` is set, which is what search engines
  expect on a paid placement.

Either way `width` and `height` must be the creative's real pixel size — those
are what stop the page jumping as it loads. Drop a new banner folder into
`public/ads/<campaign>/<size>/` (or an image into `public/images/ads/`), point
the entry at it, commit. No template edits, no regeneration of ~2,800 pages.

- More than one creative in a slot and one is picked at random per page view.
- A slot set to `[]` collapses to nothing.
- `mobile` supplies a small variant served below 768px, so what's delivered
  matches the height the stylesheet reserved.

Set `SHOW_LABEL = true` here **and** `ADS_LABELLED = True` in `generate.py`
when third-party paid creative runs. It's off for house ads.

### Why HTML5 creative is sandboxed

The iframes carry `sandbox="allow-scripts allow-popups
allow-popups-to-escape-sandbox"`. The creative can run its own animation and
open its click-through, but cannot reach this page's DOM, cookies or storage —
worth having even for first-party creative, and essential if third-party
creative ever runs here.

The cost is that the iframe gets an opaque origin, which makes its own font
files cross-origin. `public/_headers` therefore sends
`Access-Control-Allow-Origin: *` for `/ads/*/shared/fonts/*`. **This is load
bearing** — verified by serving the same pages without it, where every custom
face fails with a CORS error and the banners drop to system fonts. Remove the
header and the creative silently degrades.

### Why the slots bleed into the column padding

Creatives are wider than the reading column's inner width: 728px against
712px on desktop, and on a 320px phone a 300px rectangle against 272px. Each
in-flow slot therefore reclaims its container's horizontal padding, and has its
`max-width` lifted (otherwise that caps the box straight back and clips the
banner). Verified from 1440px down to 320px: every creative renders at full
size with no horizontal page overflow.

### Why the on/off switch lives in generate.py

`ADS_ENABLED` and `ADS_LABELLED` in `generate.py` bake `class="ads-enabled"`
onto `<html>` at build time, and `public/styles/ads.css` keys every dimension
off that class.

This was originally done in JavaScript, and it was wrong: `slots.js` is
deferred, so the class landed *after* first paint, every slot appeared at once
and shoved the page down — a measured 0.09 CLS. A static class costs nothing and
measures 0.0000. If you ever move this back into script, that regression comes
back with it.

`ADS_ENABLED` has to agree with `house.js`: the flag reserves the space, that
file fills it. Setting it `False` removes all ad space from the site.

### How the slot machinery works

`public/ads/slots.js` finds every `[data-ad-slot]`, decides when it loads, and
hands it to whatever provider is defined on `window.TC_ADS` (that's `house.js`).
Lazy slots load via IntersectionObserver with a 300px margin, so they're ready
before they scroll into view but cost nothing to a visitor who never gets there.
A slot whose provider calls `setFilled(false)` collapses instead of leaving a
hole. An exception inside a provider is caught — an ad failure never takes the
page down.

Keeping the provider separate from the machinery means switching to a network
later (Google Ad Manager, AdSense, anything else) is a matter of replacing
`house.js` with a file that defines `window.TC_ADS.fill(mount, slot)` the same
way. `slot` carries the position name and its standard IAB sizes. Nothing in
the templates or the generator changes.

Note: the site sends no Content-Security-Policy, so third-party ad scripts are
not blocked today. If a CSP is ever added, any ad host needs allowing there.

## Observance type (E4)

Every row can carry a `Type` — a Notion select with seven options — and the
day lists sort and style by it. The point is that a flat list gives
Thanksgiving and National Pumpkin Day the same weight, which tells the reader
the site does not know which one matters.

| Notion property | `holidays.json` key | Holds |
|---|---|---|
| `Type` (select) | `type` | One of the seven below, or absent |

**The seven, in priority order** — this is `TYPE_ORDER` in `generate.py` and
the order the lists sort in:

`Federal` · `State` · `Religious` · `Cultural` · `Observance` ·
`Season & Clock` · `Fun`

`Federal` means the eleven holidays in **5 U.S.C. § 6103** and nothing else.
It is a statutory list, so it is the one tier with no judgment in it.

### How it sorts

`obs_sort_key()` is `(type rank, Order, name)`. **`Order` is still the
tiebreaker inside a type**, so the hand-curation already in Notion decides
between two Fun days; the taxonomy only overrules it between two rows of
different kinds. One sort function feeds the dated pages, the perennial
pages, the home page and the month data files, so the four can never disagree.

A row with **no** `Type` sorts after every typed row, and an unknown `Type`
(an option added in Notion that `TYPE_ORDER` does not list) sorts just above
untyped and renders as untyped — the run prints a `WARNING` and the report
carries `unknown_types`, rather than inventing a tier.

### Why an untyped row renders byte-identically

The same rule as E1, for the same reason. `export_from_notion.py` leaves the
`type` key **out** of the entry when the select is empty, and `obs_row()`
emits no `data-t`, no `t-` class and no chip for such a row. ~2,450 rows get
typed over several runs, and this is what stops each of those runs from
producing a whole-site diff: a date with nothing typed on it regenerates
exactly as before.

The month data files follow the same principle. An entry is
`[name, slug, category, yearly]` as it always was, with a **fifth element, the
type, appended only on rows that have one**. A four-element entry is therefore
the bytes it was before E4, and old cached copies on either side keep working:
the home page's script reads `it[4]` as `undefined` and renders an untyped row.

### Styling

The chip after the name is `.tg` plus `.tg-<slug>` in `public/styles/site.css`,
filled like the category pills (colour as fill, never as text — the whole
palette fails contrast as text). The chip **replaces** the `Lead` label on row
one: the type says more than "Lead" does, and one chip per row keeps the table
quiet.

Which tiers read as "major" is **one CSS rule**, deliberately not a Python
constant:

```css
.obs tr.t-federal td.nm a,.obs tr.t-state td.nm a,.obs tr.t-religious td.nm a{font-size:17px}
```

Move the line by editing that selector. Each type also needs a `.tg-<slug>`
rule; adding a `Type` option in Notion without one is what the `WARNING`
above is for.

`obs_row()` in `generate.py` and `obsRow()` in `templates/index.html` must
produce identical markup — the home page re-renders its table in the browser
when a visitor picks another date. They were changed together; change them
together.

## Calendar export (E5)

Three kinds of iCalendar file, all written by `generate()` on the same run that
writes the pages, all static, none of them in `sitemap.xml` (a sitemap lists
indexable pages; these are downloads).

| URL | Holds |
|---|---|
| `/calendar.ics` | Every observance on the site |
| `/category/<slug>/calendar.ics` | One category, one feed each (14 today) |
| `/holiday/<slug>/event.ics` | One observance (~2,450 files) |

Each is offered two ways on the pages that link it: the `https` URL downloads
the file, and the same path under `webcal://` subscribes to it. Observance
pages carry the line above the back-link, category pages under the intro, and
`/about/` has a section. `public/llms.txt` names all three.

### The recurrence model, and why it is not symmetrical

**Fixed-date (`Annual`) rows: one VEVENT with `RRULE:FREQ=YEARLY`.** That is
exactly what the page already claims ("Every year on March 14"), it recurs
forever, and it costs one event. `DTSTART` is the row's *next* occurrence — the
same date the page shows — so a feed never carries a date that has already
passed. A February 29 row gets a leap-year `DTSTART`, and RFC 5545's yearly
rule then only produces leap years, which is correct and needs no special case.

**Rule-dated (`Floating`) rows: one VEVENT per date, enumerated.** They are
*not* translated into RRULEs. `BYDAY` could express "third Sunday in June", but
nothing in RFC 5545 expresses an Easter offset, an almanac lookup table, "the
day after Thanksgiving" or "the next Friday the 13th" — so an RRULE translation
would cover some rules and not others, and would be a second implementation of
the recurrence engine, free to drift out of agreement with the site. Instead
the dates come straight out of `wide_index`, the same index pass the perennial
date pages are built from: **a date in a feed is a date the site shows, by
construction.** The window is therefore `PERENNIAL_YEARS` wide (ten years) and
rolls forward on every daily regeneration, so a subscriber is never near its
end.

A row whose `lookup_table` has run out of hand-confirmed years simply
contributes fewer events (today: Belmont, Preakness,
teach-your-children-to-save and Super Bowl Sunday, which is why those four
appear in `perennial_index_skipped`). A short feed is honest; an extrapolated
date is not. See "FLOATING_RULES — which ones expire".

### Why there is no VTIMEZONE

All-day events are `DATE`-valued, so they carry no time and no timezone, and
the file needs no `VTIMEZONE` block. This is the correct reading of the item in
the plan, not a shortcut: attaching a timezone to these would shift every
holiday by a day for any subscriber far enough east or west of whichever zone
was picked. Christmas is December 25 wherever you are. `DTEND` is the following
day, because `DATE` ends are exclusive.

### Stability — UIDs and DTSTAMP

`UID` is `<slug>@todaycelebrates.com` for a fixed-date row (one event, one
identity, forever) and `<slug>-YYYYMMDD@todaycelebrates.com` for an enumerated
occurrence, so if a date is corrected or a lookup table gains a year, exactly
that occurrence is replaced in a subscriber's calendar and nothing else moves.

`ICS_DTSTAMP` is a **fixed build stamp**, not the time of the run, for the same
reason the sitemap carries each URL's `lastmod` forward: ~2,470 files whose only
daily change was a timestamp would churn the repo and the CDN every night and
tell every subscriber everything had been revised when nothing had. Bump
`ICS_DTSTAMP` (and `ICS_SEQUENCE` with it) when the output's shape changes in a
way clients should notice. With it fixed, a regeneration that changes no dates
rewrites no feed files at all — verified by running the generator twice.

The feeds are compared and written as **bytes** (`write_bytes_if_changed`),
not text. Read back in text mode, Python translates their CRLFs to LF, every
comparison reports a change, and all ~2,470 files get rewritten every run.

### Line folding and escaping

`ics_fold()` folds to RFC 5545's **75 octets** — the limit is octets, not
characters, and the fold must never land inside a multi-byte UTF-8 sequence, so
it measures bytes and breaks only between characters. Continuation lines begin
with one space, which itself counts toward the 75.

`ics_text()` escapes backslash, semicolon, comma and newline, and nothing else.
Colons and quotes are legal in a TEXT value; over-escaping them shows up as
literal backslashes in the event title, which is how you can spot a hand-rolled
feed.

### Verified against the deployed feeds (2026-10-28)

E5's acceptance criterion -- "feeds validate and subscribe cleanly in Apple
Calendar and Google Calendar, and UIDs are stable run to run" -- was held open
from 2026-10-14 for want of a deploy. The deploy exists, so it was measured.
`validate_ics.py` is not in the repo: it was a throwaway stdlib checker, and
what it checked is listed here so the next run need not guess.

**Structure.** All 2,465 committed feeds and 29 feeds re-downloaded from
todaycelebrates.com parse with **zero failures and zero warnings** against RFC
5545: UTF-8 with no BOM, CRLF throughout including the final line, no folded
line over 75 octets, balanced components, `VERSION:2.0` / `PRODID` /
`CALSCALE:GREGORIAN`, every VEVENT carrying `UID` + `DTSTAMP` + `DTSTART`, every
`DTSTART` a `VALUE=DATE` with `DTEND` exactly one day later, valid `TRANSP` /
`CLASS` / `SEQUENCE`, only `FREQ=YEARLY` RRULEs, TEXT escaping with no
unescaped comma or semicolon and no stray escape, no `VTIMEZONE` and no `TZID`
anywhere, and no duplicate UID inside any feed.

**Counts tie out three ways.** 3,264 events in `/calendar.ics`; the 14 category
feeds partition that set exactly (same UID+DTSTART multiset, nothing in two
categories); the 2,450 per-holiday feeds carry the same set again. 4,915 `.ics`
links across the observance, category and `/about/` pages all resolve to a file
that exists -- no dangling `webcal://`.

**Transport.** All three shapes return 200 over HTTP/2 with
`Content-Type: text/calendar; charset=utf-8`, no redirect, no auth, and plain
`http://` works too (some older clients map `webcal://` to http). Two findings
worth knowing: the feeds are served **uncompressed** -- Cloudflare is not
compressing `text/calendar`, so `/calendar.ics` costs a subscriber 1.98 MB on
every daily refresh where gzip would make it 177 KB (an 8.9% ratio) -- and the
`Cache-Control` header arrives **doubled** on the category and per-holiday
feeds, because `_headers` applies every matching rule rather than the most
specific one. Harmless here (identical values); see the comment in
`public/_headers` for the case where it is not.

**UIDs are stable run to run**, by two independent comparisons. Committed build
(`--today 2026-10-26`) against the live build (`data-today="2026-10-27"`), and
again against a fresh local `--today 2026-10-28`: 3,264 UIDs present in both
every time, the recurring UID set **identical**, the enumerated set identical
with **zero added and zero dropped**, and no UID ever carrying a different
`SUMMARY`.

**What a date roll does cost**, measured by generating 2026-10-27 and
2026-10-28 and comparing: **11 of 2,465 feed files change** -- the 7 observances
whose date rolled from 2026 into 2027, the 3 category feeds holding them, and
the all-feed. Those 7 are fixed-date rows, and the change is `DTSTART` moving a
year forward under an unchanged UID, which is the documented model above
(`DTSTART` is the *next* occurrence). The consequence, which the model note does
not spell out: a subscriber's calendar holds no **past** instance of a
fixed-date observance -- the day after Black Cat Day, the event's `DTSTART` is
2027 and October 27 2026 is empty in their calendar, while the site's dated
archive still shows it. Anchoring `DTSTART` to a fixed past year would keep the
history and stop the nightly rewrite, at the cost of rewriting every
subscriber's copy of all 2,348 fixed-date events once. That is a published-model
change, so it was left alone -- see docs/REVIEW.md, 2026-10-28.

**Not verifiable from an unattended run:** actually subscribing in Apple
Calendar and Google Calendar. Everything mechanical that makes a subscription
fail has been ruled out above, including the invitation-shaped properties that
make a client treat a feed as a meeting request rather than a subscription
(`METHOD`, `ORGANIZER`, `ATTENDEE`, `RECURRENCE-ID`, `EXDATE`, `VALARM`,
`STATUS:CANCELLED` -- none present). The remaining risk is Google's handling of
a 1.98 MB uncompressed feed; the per-category and per-holiday feeds are 10 KB
to 626 KB and are not exposed to it.

### Content types

`public/_headers` states `Content-Type: text/calendar; charset=utf-8` for all
three patterns rather than leaving it to be inferred. A feed served as
`text/plain` opens in a text editor instead of a calendar app and the subscribe
flow fails with no error.

### Size

On the 2026-10-14 dataset: `/calendar.ics` is 3,265 events, 1.9 MB raw and
~164 KB gzipped (the edge compresses `text/*`); the largest category feed
(food, 530 rows) is 352 KB; an observance file is ~1 KB. Nearly all of the
bulk is the per-event `DESCRIPTION`. If the all-observances feed ever needs to
be smaller, dropping `DESCRIPTION` from that one feed takes roughly 60% off it
and leaves the per-observance and per-category feeds untouched.

### The in-browser button is still there

`public/js/site.js`'s `addToCalendar()` still builds a one-event file in the
browser for the "Add to calendar" button in the `.tool` row, independently of
these files. It is now redundant with `/holiday/<slug>/event.ics`, which works
without JavaScript and can be linked and subscribed to. Collapsing the two is
a design call, not a bug — see `docs/REVIEW.md` for 2026-10-14.

## Submitted occasions (E6)

Paid listings. The pipeline is: submission form -> Stripe Checkout -> a
Cloudflare Worker -> a row in the **"Today Celebrates — Submitted Occasions"**
Notion database at `Review Status = Pending` -> Jay approves -> the next daily
regeneration publishes it. **Only the last two steps of that exist so far** —
see "What is not built yet" at the end of this section.

### Why it is a second database

Database id `7c9d328c-0360-4feb-aabf-998f6402eed9`, exported by
`export_occasions_from_notion.py` to `scripts/occasions.json`. It is separate
from the Holidays database on purpose, and the separation *is* the safety
argument rather than a tidiness preference:

E6's acceptance criteria say a paid occasion must not be able to appear in
Event structured data **even if misconfigured**. If occasions were rows in the
Holidays database behind a checkbox, "misconfigured" would be one wrong click.
Because they are a different database feeding a different file that is never
merged into `holidays`, a paid listing cannot reach the observance list, a
`/holiday/` URL, the month data files, `search.json`, any `.ics` feed or any
`Event` JSON-LD at all — there is no code path from one to the other.

On top of that structural separation there are four more guards:

| Guard | What it stops |
| --- | --- |
| Occasion pages render from `templates/page.html` | That template has **no JSON-LD slot**, so an occasion page cannot carry structured data of any kind |
| `occasion_page_html()` greps its own output for `"@type": "Event"` and refuses to write the page if it finds one | A future template or code change silently reintroducing it |
| `validate_occasions()` re-checks everything the exporter checked | A hand-edited `occasions.json` |
| A slug that already belongs to a holiday is dropped, in both the exporter and the generator | A paid listing passing itself off as a real observance by name |

### The review gate

`Review Status` is the gate: the exporter carries **`Approved` only**. `Pending`
is where a new row lands, and `Rejected` / `Withdrawn` are terminal. Setting an
approved row back to `Pending` is the revert — the listing leaves the date pages
and the sitemap at the next regeneration.

Unlike `export_from_notion.py`, this exporter has **no empty-file guard and no
shrink guard**. Zero approved occasions is the normal state of the database, and
a withdrawn listing *should* disappear at once; refusing to write a short file
here would keep a withdrawn paid listing live.

One thing the generator cannot do on its own: it never deletes generated
output, so `public/occasions/<slug>/index.html` for a withdrawn listing stays on
disk even after it leaves every list and the sitemap. The run **warns** for each
such directory (`occasions_stale_pages` in the report) and the fix is to delete
the directory. For a paid listing that someone asked to have taken down, that
warning is the thing to act on.

### Where a listing appears

- `/occasions/<slug>/` — its own page: the disclosure line, the date, the blurb,
  the optional body (same Markdown subset as a holiday `Body`), and its link.
- `/occasions/` — the directory of every approved listing. Not generated at all
  when there are none, so the site gains no empty page.
- On its dated `/day/YYYY-MM-DD/` page, in a labelled `.occ` block **below**
  everything else on the page. Never interleaved with the observance table and
  never in that page's `ItemList` JSON-LD.
- On the year-less `/<month>-<day>/` page **only if `Recurs Yearly` is ticked**.
  Which of the two the Listed tier actually sells is a pricing decision; the
  field records it per row rather than the code assuming it.

An occasion contributes **no** date to the archive horizon. `day_end` is still
`max(occurrences)` over holidays alone, so a listing dated years out cannot
backfill hundreds of `/day/` pages (see the note in docs/EXECUTION_PLAN.md §7).
The cost is that a non-recurring listing dated outside the published archive is
reachable only from `/occasions/` and its own URL — the run warns
(`occasions_unlisted`) when that happens.

The submitter's own link is rendered `rel="sponsored nofollow noopener"`.
It was paid for; declaring that is Google's documented requirement, and passing
ranking signals to whoever bought a listing is the business this site is not in.

### Disclosure

Two sentences, in `OCCASIONS_LIST_NOTICE` and `OCCASIONS_PAGE_NOTICE` at the top
of `generate.py`, and a paragraph in `llms.txt`. They say in plain words that
these are paid listings, reviewed before publication, and not national,
international or official observances. The `.occ` styling is deliberately
quieter than the observance table above it: neutral outline, no category pills,
no hero weight.

### What is not built yet

Everything upstream of the Notion row:

1. The public submission form (`/submit/`).
2. The Stripe Checkout session — which needs a price and a product, i.e. a
   decision about what the Listed tier costs and what it includes.
3. The Cloudflare Worker that takes the Stripe webhook and creates the Notion
   row. Note that `wrangler.jsonc` currently declares **assets only** (no
   `main`), so adding a Worker changes how the site deploys; that is not a
   change to make without a deliberate decision.
4. A daily-workflow step running `export_occasions_from_notion.py`. The
   integration token also has to be shared with the new database in Notion
   (database -> ... -> Connections), exactly as it was for the Holidays one.

Until (4) is done the feature is dormant: no `occasions.json`, so every page
the generator writes is byte-identical to what it wrote before E6.

## Asset versioning

Every `<link>`/`<script>` to a file under `/styles/`, `/js/` or `/ads/` in the
shared head and scripts partials is written as `/styles/site.css?v=41bc4d17`:
the first 8 hex characters of the file's SHA-256 (`asset_versions()` /
`version_assets()` in `generate.py`). The URL changes exactly when the file
does, so a CSS or JS change reaches every browser on the next page view while
an unchanged file keeps its day-long cache (`public/_headers`). The hash comes
from bytes, not a timestamp, so a run with nothing changed stays byte-identical.
Editing `site.css` therefore rewrites every page (the link changes); that is
the intended cost and the daily action absorbs it.

## Hero poster band

Every home, observance, dated and perennial page opens with a hero band:
the category's fill, a ghost numeral, the date tile and the four-colour
stripe, drawn from text and CSS only (`.hero` in `public/styles/site.css`).
No image is requested, so a page gains about 500 bytes and nothing can shift
after first paint. Dated and perennial pages use the ink variant
(`.hero.f-ink`) so the archive reads as its own layer. On the home page the
band replaced the yellow "Leading celebration" box and keeps its ids
(`leadBox`, `leadName`, `leadOpen`, `leadShareLabel`), which `index.html`'s
inline script still updates when the visitor picks another day.

**Phase 2 hook (posters).** A holiday row with a `poster` value, a
site-relative path to an image committed under `public/` (for example
`/images/posters/halloween.jpg`), renders that image behind the type in the
band's `.hero-art` layer and uses it as the page's `og:image`. The export
reads it from an optional Notion property called **Poster** (URL or text; a
Notion-hosted file is refused because its signed URL expires). No row has
one today, so every page is the typographic band and the output is identical
to a build before the field existed. Keep a poster under ~80 KB at 1600 px
wide (AVIF/WebP preferred); the band crops it with `object-fit: cover`.

## Share cards (E7)

A build-time PNG beside each page it belongs to, 1200x630, used as that
page's `og:image` and `twitter:image` (and, on an observance page, the `image`
in its Event JSON-LD). **Off by default.** Turn it on with `--cards` on the
command line, or by setting `SHARE_CARDS = True` in `generate.py`.

Five page types carry one, each at `card.png` inside the page's own directory,
the same convention `event.ics` uses:

| Page | Card | Count today |
|---|---|---|
| `/holiday/<slug>/` | the observance's name | 2,450 |
| `/day/YYYY-MM-DD/` | that date's count and lead names | 356 |
| `/<month>-<day>/` | the same, year-less | 366 |
| `/holidays/<year>/` | the year | 2 |
| `/category/<slug>/` | the category | 14 |

3,188 cards in all. The pages still on the stock hero are the home page,
`/dates/`, `/categories/`, `/about/` and the occasion pages.

### Why

Every holiday page currently shares one of fourteen stock hero photographs
keyed to its category, so a link to National Pizza Day and a link to
Thanksgiving look identical when someone pastes either into Slack, iMessage,
Facebook or X. The card carries the observance's name, its next date and the
wordmark, drawn in the site's own palette -- it is the part of the page that
actually travels.

### What a card is

White paper, the header's four-colour band across the top, the coral `.mark`
square and the wordmark, a pill filled in the subject's own category colour,
a headline set as large as it fits, one muted line, a hard rule and the
domain. No photograph, no gradient, nothing that needs a designer in the loop
to add an observance. Four checked-in examples are in `docs/card-samples/`,
which is source, not generated -- they are there so the design can be reviewed
without running anything.

One grammar, five sets of contents. `card_render()` draws the frame and knows
nothing about what kind of page it is drawing for; the five
`*_card_png_bytes()` callers fill the slots:

| | pill | headline | muted line |
|---|---|---|---|
| observance | `SATURDAY, MARCH 14, 2027` | the name | `Category - Every year on March 14` |
| dated | `THURSDAY, OCTOBER 8, 2026` | `12 Holidays & Observances` | the first three names |
| perennial | `EVERY OCTOBER 8` | `12 Holidays & Observances` | the first three names |
| year | `THE 2027 CALENDAR` | `Holidays and observances in 2027` | what the index is |
| category | `FOOD` | `Food holidays and observances` | `214 observances in this category, A to Z` |

Two of those choices are load-bearing rather than cosmetic:

- **A dated page's headline is its count, not its lead observance's name.** A
  card reading *Halloween* on `/day/2026-10-31/` would be indistinguishable
  from Halloween's own card and would promise a reader the wrong page. The
  names go on the muted line, where they inform without impersonating.
- **The year card carries no count and no coverage range**, though the page
  states both. Both move every time the archive's forward horizon rolls, which
  is most nights, so putting them on the card would mean rewriting it nightly
  for nothing. Measured: rolling `--today` forward one day creates the one new
  dated card at the horizon and rewrites **zero** cards of any kind.

Sizing: the headline is set at the largest of 92 / 82 / 74 / 66 / 58 / 52 /
46 px that wraps into at most three lines inside the box. Across the current
2,450 observance names that is 92 px for 2,314 of them, and no name is
clipped; across the 738 other headlines it is 92 px for all but one, two lines
each, none clipped, and no pill is too wide for the card.

### What it costs, which is why it is a switch and not a default

- **A dependency.** The cards are drawn with Pillow, which the daily GitHub
  Action does not install. Turning cards on means adding one step to
  `.github/workflows/daily-regenerate.yml` (`python3 -m pip install Pillow`
  before the regenerate step) and the `--cards` flag to the generator call.
  That workflow is how the live site deploys, so it is a deliberate change,
  not a tweak.
- **Repo weight.** 3,188 cards is **~45 MB** of PNG -- 33.0 MB for the 2,450
  observance cards (median 13 KB, max 18 KB) and 11.9 MB for the other 738
  (median 16 KB, max 18 KB) -- committed, and the daily workflow commits what
  changes. A card is rewritten only when its own subject changes, so the
  steady-state daily churn is one new dated card and nothing else -- but the
  first run that turns this on is a ~45 MB commit, and a change to the card
  *design* rewrites all of them.
- **Build time.** Drawing 3,188 cards takes about 2.5 minutes on this machine
  (~22 cards/second), against a few seconds for the whole site without them.

### How it stays safe to leave off

`card_fonts()` is the gate. With `SHARE_CARDS` off, Pillow missing, or neither
pinned font file present, no card is written, every page keeps the stock
category hero, and every file the generator writes is byte-identical to a
build without the feature -- verified by `diff -r` over all 5,672 files.
Asking for `--cards` and not getting them prints a WARNING (and a GitHub
Actions annotation) rather than failing quietly, because the half-failure --
pages keeping the stock image -- is invisible otherwise.

### The pinned font

`CARD_FONT_FILES` names DejaVu Sans and DejaVu Sans Bold by absolute path
rather than asking the system for "a sans". A PNG's bytes depend on the exact
font file, so a machine with a different face would rewrite all 2,450 cards
and churn the repo; if neither candidate path exists the feature disables
itself rather than substituting a face. DejaVu ships on `ubuntu-latest`, which
is where the daily workflow runs. Every one of the current 2,450 names is
fully covered by its glyph set (checked, not assumed). **Vendoring a font into
the repo instead** would make the output independent of the build box, at the
cost of a binary and a licence file -- open question, see `docs/REVIEW.md`.

### What is not built

E7's other two halves: the **9:16 feed-native card**, which needs somewhere on
the page for a reader to get it from, and the **Featured tier**, which is a
pricing decision and blocked on the same answer E6's Listed tier is waiting
for.

## Long-form holiday content (E1)

A holiday page has two shapes. Without long-form content it is the short page
it has always been: hero, category tag, the one-paragraph `Description`, and
the back-link. With long-form content it additionally renders History, a
Timeline, How to observe, an FAQ, a five-year dates table, and Sources.

**A row with no long-form content renders byte-identically to the pre-E1
page.** That is a hard requirement, not a nicety — it is what makes it safe to
land the renderer before any content exists, and what keeps the daily
regeneration from producing a 2,439-page diff. Every piece of
`render_longform()` returns `""` when its field is absent, and the two template
slots (`{longform}`, `{extra_ld}`) collapse to nothing.

### The five Notion fields

| Notion property | `holidays.json` key | Holds |
|---|---|---|
| `Body` (rich text) | `body` | History / origin and How to observe, as `###` sections |
| `Timeline` (rich text) | `timeline` | 4–6 dated entries, one per line |
| `FAQ` (rich text) | `faq` | 3–5 question/answer pairs |
| `Sources` (rich text) | `sources` | One bullet per claim group, with URLs |
| `Content Status` (select) | `content_status` | Draft / Reviewed / Live — editorial only |

All five are optional. An absent or empty one is **left out of the JSON
entirely** rather than written as `""`, so `holidays.json` stays byte-identical
for rows that have no long-form content.

`Content Status` is editorial metadata and nothing else. The publish gate is
still the `Published` checkbox, exactly as before — a row with
`Content Status = Live` and `Published` unchecked does not reach the site. See
`docs/EXECUTION_PLAN.md` §4.

There is also a pre-existing `Source` (text) property, unrelated and still
unread by the exporter. It predates `Sources` and the two have not been
reconciled — see `docs/REVIEW.md`.

### The Markdown subset

These fields hold plain text in a deliberately tiny subset. Not general
Markdown, and **not** HTML:

```
### Heading          a section heading inside Body (rendered as <h2>, because
                     the page's <h1> is the holiday name in the hero)
blank line           paragraph break; single newlines are soft wraps
- item               list item
**bold**  *italic*   inline emphasis
[text](https://...)  link
```

Everything is HTML-escaped *before* those patterns are applied, so anything
else in a Notion field — a `<script>` tag, a stray `&` — ships as literal text
rather than as live HTML. Content comes from Notion rather than from the repo,
so the renderer treats it as data, not markup.

**Emphasis and links do not survive the round trip — don't rely on them.**
Typing `**bold**`, `*italic*` or `[text](url)` into a Notion field (by hand or
through the API) makes Notion store *rich-text annotations*, not those
characters. `export_from_notion.py` reads `plain_text`, which drops
annotations, so what reaches `holidays.json` has no markers at all. Every
long-form row written so far arrives this way. Practical consequences:

- **FAQ questions need no bolding.** `parse_faq()` takes the first line of a
  blank-line-separated block as the question (bolded or not). Before
  2026-10-10 it required `**bold**`, so every FAQ written parsed to zero
  pairs and both the FAQ section and the FAQPage structured data silently
  vanished from the page — on Halloween and Thanksgiving Day among others.
- **Write links as bare URLs**, which `md_inline()` auto-links. A
  `[text](url)` link loses its URL entirely on the way out of Notion, which
  for a `Sources` field means losing the citation.
- Bold years in `Timeline` and italic titles in `Body` are cosmetic and simply
  won't appear. Timeline entries still render: the parser keys on the `- `
  bullet, not the bold.

The markers are still honored when they *are* present, so a field edited
directly in the repo or pasted as literal text behaves as the table says.

Section order on the page follows `docs/EXECUTION_PLAN.md` §4: the Timeline is
slotted in **ahead of** the `How to observe` heading inside `Body`. If `Body`
has no such heading, the Timeline goes after the body instead.

### Dates table

`next_five_occurrences()` computes the next five dates straight off the same
rule engine the rest of the site uses — never typed by hand. It never raises:
a rule that runs out of resolvable years (a `lookup_table` past its last
hand-confirmed year) simply yields a shorter table, and a fixed Feb 29 skips
the years it doesn't land in. A four-row table is honest; a guessed fifth row
is not.

### FAQPage structured data

When `FAQ` is populated the page emits a **second** `application/ld+json`
block holding FAQPage, alongside the existing Event block rather than merged
into it. Keeping them separate is what lets a page without an FAQ keep its
exact pre-E1 head markup. Answers are flattened to plain text for the JSON-LD
and kept as HTML on the page.

### One fix that came out of this

`next_friday_the_13th()` scanned forward 400 days. The longest real gap between
two Friday the 13ths is 427 days (next instance: 2027-08-13 → 2028-10-13), so
every daily regeneration between 2027-08-14 and 2028-10-13 would have failed to
resolve `friday-the-13th`, dropping it out of the calendar with a WARNING for
fourteen months. The bound is now 460.

## Awareness spans (E8)

Awareness months, weeks and other multi-day observances ("spans") live in the
same Notion Holidays database as every day, marked by the **Span** property.
Blank or `Day` is a single-day row, which covers all 2,450 rows that existed
before E8. `Week`, `Month` and `Range` make the row a span. Plan:
https://claude.ai/artifact/ShvwtSQeToHxBX7wiph3dB

| Notion | What it does |
| --- | --- |
| `Span` | Day · Week · Month · Range |
| `Date` | Annual spans: start–end of the reference occurrence. `Month` uses only the start month; a `Week` with no end runs 7 days |
| `Sponsor` | Who designates it or sets the dates |
| `Verified Through` | Last year the dates were confirmed. The generator warns once a span's next occurrence starts after it |
| `Part Of` / `Includes` | Links a day to its span (World Diabetes Day → National Diabetes Month) |

**Annual spans need no code.** A **Floating** span needs an entry in
`SPAN_RULES` in `export_from_notion.py`, keyed by slug, the same way a floating
day needs `FLOATING_RULES`. Its `start` and `end` can be `{"month", "day"}` or
any floating rule, so `nth_weekday`, `easter_offset`, `offset_from_slug` (off a
*day* row such as `thanksgiving-day`), `lookup_table` and the rest all work.

In `holidays.json` a span carries a `span` object instead of `month`/`day` or
`floating_rule`:

```json
{"kind": "month", "month": 2, "label": "Month"}
{"kind": "range", "start": {"month": 5, "day": 6}, "end": {"month": 5, "day": 12}, "label": "Range"}
{"kind": "days", "start": {"rule": "nth_weekday", "month": 10, "weekday": 6, "n": 1}, "length": 7, "label": "Week"}
```

A range whose end comes before its start (Kwanzaa, Dec 26 – Jan 1) ends in the
next year.

### E8e: migrating a day row to a span

`national-teacher-appreciation-week` is the first **Floating Week** span. Its
`SPAN_RULES` entry is `{"kind": "days", "start": <1st Sunday of May + 1>,
"length": 5}` — Monday through Friday, not seven days, because the NEA, which
sets the dates, publishes the week as May 4–8, 2026 and the row's own
Description says Monday through Friday. The day row's `FLOATING_RULES` entry
is left in place: the exporter never reads it while `Span` is `Week`, and it is
the fallback if the `Span` property is ever cleared.

**The order matters, the same way it did for Kwanzaa (E8b).** `build_span()`
*skips the row entirely* when a Floating span has no `SPAN_RULES` entry, so
setting `Span` in Notion before the matching entry is committed takes the live
page out of the site, the sitemap, `search.json` and every feed at the next
export. **Commit the rule first, convert the Notion row second.**

One knock-on to expect when the row converts: a date whose *only* observance was
that row no longer has a `/day/YYYY-MM-DD/` page, because dated pages are
derived from day rows alone. For this row that is `/day/2027-05-03/`, currently
live and in the sitemap.

### Why spans never touch the day pipeline

`generate()` calls `partition_spans()` before anything else. Span rows never
enter `holidays`, `by_slug`, `occurrences` or the day index, and
`resolve_spans()` uses its own memo. A month therefore can't appear on thirty
day pages, push out the archive horizon, or reach a feed unless span-specific
code puts it there.

### E8a: resolved, not rendered

`SPANS_RENDER = False`. Each span's next occurrence went into the generation
report (`spans_total`, `span_occurrences`, `span_problems`), and problems were
warned about the same way unresolved holidays are. Nothing was written for a
span. Verified on 2026-11-13: the old and new generators produce
byte-identical output across every file in `public/`, with or without span rows
in `holidays.json`.

### E8b: span pages, feeds and structured data

`SPANS_RENDER = True`. A resolved span now gets:

| What | Where |
| --- | --- |
| A page | `/holiday/<slug>/`, from `templates/holiday.html` |
| A feed | `/holiday/<slug>/event.ics`, plus its events in `/calendar.ics` and `/category/<slug>/calendar.ics` |
| An index entry | `sitemap.xml` and `data/search.json` |

**Rendered by its own function.** `render_span_page()` is a sibling of
`render_page()`, not a set of branches inside it, so a day page is
byte-identical to the pre-E8b build by construction. `holiday.html` gained
three markers — `HERO_TAG`, `CAL_BUTTON`, `ASIDE_LABEL` — each filled with
exactly the literal that used to be hard-coded there, so a day page's bytes do
not move.

**What a span page says differently.** The hero pill reads Week / Month /
Season (a `Range` shows as "Season"; nobody calls Lent a range). The date line
is `All of February 2027`, `May 6–12, 2027`, `Feb 10 – Mar 25, 2027`, or both
years when the span crosses New Year. The spec list's Date row carries
`<time datetime="YYYY-MM">` for a whole month and two `<time>` elements
otherwise, because HTML has no range-valued time element. The dates table
lists ranges and lengths instead of single dates. The aside becomes "Days
inside this month / week / season", listing the day rows whose Notion
**Part Of** points at this span, and rendering nothing at all when none do; a
member whose own next date falls outside the span is reported as a span problem
rather than hidden, because that is a mis-set relation, not a display case.
Breadcrumbs are `Today / Calendar / <Name>` and the back-link points at the
start month's block on `/dates/` — E8d replaces both with the month hub.

**`Event` JSON-LD carries `startDate` and `endDate`.** `startDate` alone would
tell a search engine that Black History Month happens on February 1 and is
over. The long-form fields and `FAQPage` JSON-LD work exactly as they do for a
day.

**Feeds: enumerated, never an RRULE.** A month's last day moves in a leap year
(Black History Month ends Feb 28 in 2027 and Feb 29 in 2028) and a floating
span has no `BYDAY` form, so a recurrence rule would be a second date engine
free to disagree with the site. One all-day `VEVENT` per occurrence, over the
same ten-year window (`PERENNIAL_YEARS`) the perennial pass covers, with
`DTEND` = last day + 1 (the exclusive end iCalendar requires) and the existing
`<slug>-YYYYMMDD@` UID scheme. A span whose rule runs out part way through the
window contributes fewer events rather than an extrapolated date.

**No in-browser Add-to-calendar button on a span page.** `/js/site.js` builds a
one-day event out of `data-d`, which is wrong for a month, and that script is
shared chrome that must not change for every other page on the site. The
downloadable `.ics` is correct and stays.

**Two counts deliberately left alone until E8c.** `/about/` and `/categories/`
advertised the number of single-day observances, which is what their
per-category lists added up to. **E8c moves both**, because the per-category
lists now include spans and a reader can add the category counts up.

**Verified 2026-11-14**, generator run into throwaway directories, `public/`
never written. With no span rows the new generator reproduces the committed
generator's output across all **5,733** files with **0 differences**. The
committed generator gives **0 differences** with span rows present or absent —
which is why span rows can be published in Notion before E8b is committed. With
10 span rows (the 7 real Notion rows plus 3 fixtures for the shapes they do not
cover: a fixed week inside one month, a year-crossing range, a floating
seven-day week) exactly **six** existing files change — `calendar.ics`, three
category feeds, `data/search.json`, `sitemap.xml` — and 10 page-and-feed pairs
are added. **136,182 structural checks, 0 failures**: RFC 5545 shape, `DTEND`
exclusive, no `RRULE` / `VTIMEZONE` / `TZID` / `METHOD`, UIDs unique, every span
event present exactly once in the whole-site and category feeds, both JSON-LD
dates present and distinct, every internal link on a span page resolving, no
unfilled template marker, sitemap free of duplicates and of feed URLs,
`search.json` sorted and unique. Two runs byte-identical; a one-day roll changes
no span feed; `--today 2027-03-26` rolls Lent to 2028-03-01–2028-04-13 and
Black History Month to a 29-day February.

E8d–E8e (see `docs/EXECUTION_PLAN.md` §5) add the month hubs and migrate the
remaining multi-day rows.

### E8c: spans on the dated, perennial and category pages

E8b gave every span a page and a feed and nothing that linked to it: all eight
span pages were reachable only from `search.json` and the sitemap. E8c puts
them back on the pages readers browse. **The home-page strip and the
`data/v2/YYYY-MM.json` month files are deliberately not in this half** — that
bullet links to the `/<month>/` hub, which E8d builds; see the open question in
`docs/REVIEW.md`.

| Page | What a span does there |
| --- | --- |
| `/day/YYYY-MM-DD/` | **Starts** that day: a row of the main table, after the day rows, with a Week / Month / Season chip. **Continues** that day: the "This week & this month" side block, as "Day 12" |
| `/<month>-<day>/` | **Fixed-date** span: the "Months & weeks" side block. **Rule-dated**: the existing "moves" note, with the years named |
| `/category/<slug>/` | Its own group above the A-to-Z list, with the dates of the occurrence its page is showing |
| `/about/`, `/categories/` | Counted in the totals, which now match what the category pages list |

**One enumeration, four consumers.** `span_windows()` resolves a span's
occurrences once, early in `generate()`, and the dated pages, the perennial
pages and the calendar feeds all slice that one list. The feeds used to
enumerate their own window; they no longer do, which is what stops a subscriber
and a date page disagreeing about when a span runs.

**A span is never a day's hero, by construction.** Span rows are appended after
the day rows, so index 0 — the one that carries `hot` and the `Lead` label — is
always a day row. `Order` cannot reach them. A date with only a span has no day
page at all, because `day_index` is built from day rows alone.

**A continuing span counts for nothing.** It is in the side block only: not in
the table, not in the hero count, not in the title, not in the `ItemList`. A
month is not one of the things that happen on the 12th (decision 3 of the E8
plan). A span that *starts* that day is counted and is in the `ItemList`,
because it is listed.

**`span_obs_row()` is a sibling of `obs_row()`, not a branch inside it** —
`obs_row()` also runs in the home page's inline script and its bytes must not
move. The span row carries no `data-d` / `data-y` and no Add-to-calendar
button: `/js/site.js` builds a one-day event out of those, which is wrong for a
month. Same reasoning as the button E8b leaves off a span page.

**Fixed vs rule-dated on a perennial page.** `span_is_fixed()` is the whole
test: a whole month, or a range whose two ends are plain month/day pairs,
covers the same dates in every year and belongs in the side block.
`span_month_days()` walks it in a leap year so a February span covers Feb 29.
Anything with a rule in either end covers the date only in some years — which
is exactly what the "moves" note already says about rule-dated days, so it goes
there, with the years spelled out.

**Verified 2026-11-19**, generator run into throwaway directories, `public/`
never written. With **no span rows** the new generator reproduces the committed
generator across all 5,733 files with **0 differences**. With the 7 committed
span rows exactly **266 files** differ and all are accounted for: 110 dated
pages, 140 perennial pages, 14 category pages, `/categories/` and `/about/`.
**No feed, no `.ics` file (2,472 compared), no `sitemap.xml`, no `search.json`,
no `/holiday/` page, no `data/v2/` month file and not the home page changed** —
E8c adds no URL and no feed event. Against a fixture carrying the live Notion
state (8 spans, Kwanzaa converted, 5 `Part Of` relations): exit 0, **zero
WARNINGs**, stderr 0 bytes, `span_problems` empty, **40,951 structural checks
with 0 failures** — table rows == `ItemList` `numberOfItems` == title == hero ==
intro on every dated page; the right spans in the table and only on their start
day; no span in row one; no `data-d` / `data-y` / ics button on a span row; the
right day number in every side block; no continuing span in a table or
`ItemList`; the right fixed spans on all 366 perennial pages; category group,
intro, description and sidebar counts tying out; 27,635 link checks, 0 dead.
Two runs byte-identical. Rolled through `--today` 2026-12-01 / 12-26 /
2027-01-01 / 02-10 / 03-26: a span moves from the table to the side block on
the right day, and the year-crossing Kwanzaa range reads "Day 7" on Jan 1. CLS
**0.0000, zero shifts, no horizontal overflow** at 1280px and 390px on a dated
page with and without a side block, a perennial page and a category page.

### E8d: month hubs and the awareness index

E8c put spans back on the pages readers browse but left one question
unanswered: by decision 3 of the E8 plan an awareness month is listed in the
main table of exactly **one** dated page, the day it starts. So the only way
to find what runs through November was to land on November 1. "What awareness
month is it" is a real query and a month is the unit it is asked in, so it
needed a page of its own.

**`/<month>/` — twelve hubs, one per calendar month.** Top level, like the
perennial date pages, decided in the E8 plan. `month_hub_path()` builds it;
there is no collision with `/november-12/` (that needs a hyphen after the
month name) or with `/holiday/<slug>/` (a segment deeper). Each hub carries,
in this order:

1. **Awareness months**, then **awareness weeks** in date order, then
   **seasons and longer observances** — `span_hub_groups()`, which emits a
   heading only for a group that has members, the rule `span_group_label()`
   already follows on the category pages.
2. **Every date in the month** as a link grid to the perennial pages. The
   per-date markup moved out of `dates_hub_html()` into
   `perennial_date_li()`, which both pages now call, so `/dates/` and a hub
   can never describe the same date differently.
3. `ItemList` JSON-LD of the spans — in the page **body**, not the head,
   because `page.html` deliberately has no JSON-LD slot (E6: the template the
   paid occasion pages render from must have no way to emit structured data).
   `span_item_list_ld()` is built from span rows and emits `ListItem` members
   only, so nothing on this path can produce an `"@type": "Event"`.
4. A rail of all twelve months with their span counts, the current one marked
   `aria-current="page"`.

**A span appears on every month its current occurrence touches**, so Kwanzaa
(Dec 26 – Jan 1) is on both `/december/` and `/january/`, and Lent 2027
(Feb 10 – Mar 25) is on `/february/` and `/march/`. The dates a hub prints are
the dates the span's own page prints — both read `span_date_line()` off
`span_occurrences`.

**A month with no spans yet is a real page, not a placeholder.** It still
answers the date question, and it says plainly that nothing is on record for
the month as a whole rather than rendering an empty heading. Eight of the
twelve are in that state today; Tier S of the content queue is still seeding
span rows and they fill in with no code change.

**`/awareness/`** lists all twelve months, one block each, including the empty
ones — a reader scanning the year for "is there an awareness month for this"
is owed the whole year. Group headings are left off here because a whole-month
span reads "All of February 2027" in its own date line, but the order is still
`span_hub_groups()`', so the index and the hubs rank spans the same way.

**Breadcrumbs.** The perennial pages gained the month hub as the parent they
now have: `Today / Calendar / November / November 12`. One hierarchy, the one
E3 settled on, with one crumb inserted.

**No new CSS, verified not asserted.** The hubs reuse `.plain`, `.cat-list`,
`.list-side` and `.note`. All 34 classes the 13 new pages use are already
defined in `site.css` / `ads.css`, and the only one `/dates/` does not already
use is `.note`, which the year indexes use.

**Everything is behind `SPANS_RENDER`** — the hubs, the perennial month crumb
and the `/awareness/` paragraph on `/dates/`. Gated on the switch and *not* on
whether any span row exists, because the twelve hubs are a permanent part of
the URL model from here. With the switch off the build is byte-identical to a
pre-E8 one.

**Not in this half: the `/awareness/` link in the main nav**, which E8d's
second bullet asks for. A fifth header tab was rejected on 2026-10-11 because
the tab row is already tight at 760px, and the header and footer are partials
on every page, so either change rewrites the whole site. It is a visual
decision on a live site — see `docs/REVIEW.md`. `/awareness/` is reachable
meanwhile from `/dates/` (which *is* in the main nav), from all twelve hubs,
and the hubs from all 366 perennial breadcrumbs.

**Verified** (`--today 2026-12-02`, both generators into throwaway dirs):
exit 0, zero stdout WARNINGs, stderr byte-identical to the committed
generator; **5,791 → 5,804 files, +13, 0 removed**; **exactly 368 files
differ** — the 366 perennial pages, `/dates/` and `sitemap.xml`, and nothing
else: 0 of 2,457 `/holiday/` pages, 0 of 2,472 `.ics`, 0 of 30 `data/`
files, the home page, `/day/**`, `/holidays/**`, `/categories/` and `/about/`
all byte-identical. Each of the 366 perennial pages differs by **exactly** the
one inserted month crumb (checked by applying the expected single-string
substitution to the committed output and comparing byte for byte, all 366
pass); `/dates/` by exactly the one added paragraph. Sitemap +13 locs, 0
removed, no duplicates. With `SPANS_RENDER = False` on both generators:
**0 differences across all 5,791 files**. Idempotent (0 of 5,804 hashes
changed on a second run). **5,081 structural checks, 0 failures** — canonical,
og:url, one `<h1>`, no unfilled template marker, every date in every month
linked exactly once, no dead internal link, every span on the right hub
against an independently recomputed month set, `ItemList` parsing with correct
`numberOfItems` and positions 1..n, no `"@type": "Event"` on any hub, all 366
perennial crumbs, and every sitemap `<loc>` resolving to a file. Rolled
through `--today` 2026-12-27 / 2027-03-26 / 2027-07-01: `span_problems` empty
each time, and at 2027-03-26 Lent rolls to 2028-03-01 – 04-13, so `/february/`
drops 3 → 2 and `/april/` gains its first span.

**Not measured: CLS and phone width on the new pages.** Nothing is deployed
and there is no browser on this machine. The classes are the ones already
measured at 1280px and 390px on `/dates/` and the year indexes (2026-10-27,
CLS 0.0000, zero shifts, no overflow) and no stylesheet changed this run, so
the result should carry over by construction — but that is an inference, not a
measurement. Worth a look on the live site.
