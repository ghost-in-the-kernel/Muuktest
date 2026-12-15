<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-17: 2 pages have no description for search results

Filed from the crawl of 2026-12-15, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix:** Give each page a <meta name="description"> of a sentence or two saying what it offers.

**Where:**

- https://muuktest.com/our-story: no meta description
- https://muuktest.com/contact-us: no meta description

## Items expected open

- `SITE-17-9c972fe8` /contact-us: has no description for search results (since 2026-12-15)
- `SITE-17-e236f669` /our-story: has no description for search results (since 2026-12-15)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
