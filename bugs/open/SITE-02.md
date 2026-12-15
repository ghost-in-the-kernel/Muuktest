<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-02: 4 broken links: the site links to addresses that answer an error

Filed from the crawl of 2026-12-15, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix:** Point each link at a page that exists, or bring the page back (or redirect its old address to where it went).

**Where:**

- https://muuktest.com/v2: answered 404; linked from /qa-guides, /amikoo-ai-qa-agents, /pricing, /case-studies, /our-story and 24 more; in the menu Home: 59 pages link / from it, 29 link this one: a stale menu on /qa-guides, /amikoo-ai-qa-agents, /pricing, /case-studies, /our-story and 24 more
- https://muuktest.com/blog/microservices-testing: answered 404; linked from /v2, /customers/groweriq, /blog/software-testing-life-cycle
- https://muuktest.com/blog/software-testing-life-cycle: answered 404; linked from /blog/software-test-life-cycle, /blog/software-testing-automation
- https://muuktest.com/customers/groweriq: answered 404; linked from /blog/advantages-of-automation-testing

## Items expected open

- `SITE-02-0117ed5e` /customers/groweriq: answers 404 (linked from /blog/advantages-of-automation-testing) (since 2026-12-15)
- `SITE-02-0536e198` /blog/software-testing-life-cycle: answers 404 (linked from /blog/software-test-life-cycle, /blog/software-testing-automation) (since 2026-12-15)
- `SITE-02-21285706` /v2: answers 404 (linked from /qa-guides, /amikoo-ai-qa-agents, /pricing, /case-studies, /our-story and 24 more) (since 2026-12-15)
- `SITE-02-fb59f292` /blog/microservices-testing: answers 404 (linked from /v2, /customers/groweriq, /blog/software-testing-life-cycle) (since 2026-12-15)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
