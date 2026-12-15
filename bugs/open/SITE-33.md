<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 3 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-15, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://6035238.hs-sites.com/customers: answered 404; linked from /v2, /customers/groweriq, /blog/software-testing-life-cycle, /blog/microservices-testing
- https://amplication.com/blog/rest-apis-what-why-and-how: answered 404; linked from /blog/api-testing-glossary
- https://www.automationqa.co/blog/top-8-trends-and-strategies-for-test-automation-tools: its name no longer resolves: the site is gone; linked from /blog/test-automation-qa

## Items expected open

- `SITE-33-09024eb8` https://www.automationqa.co/blog/top-8-trends-and-strategies-for-test-automation-tools: gave no answer (linked from /blog/test-automation-qa) (since 2026-12-15)
- `SITE-33-2d58653d` https://6035238.hs-sites.com/customers: answers 404 (linked from /v2, /customers/groweriq, /blog/software-testing-life-cycle, /blog/microservices-testing) (since 2026-12-15)
- `SITE-33-73555a70` https://amplication.com/blog/rest-apis-what-why-and-how: answers 404 (linked from /blog/api-testing-glossary) (since 2026-12-15)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
