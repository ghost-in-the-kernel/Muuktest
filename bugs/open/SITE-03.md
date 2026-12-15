<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 13 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-15, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://muuktest.com/customers: 301 to /case-studies
- https://muuktest.com/test-automation-services: 301, 301 to /
- https://muuktest.com/quickstart: 301 to /pricing
- https://muuktest.com/customers/pienso: 301 to /case-studies/pienso
- https://muuktest.com/customers/slope: 301 to /case-studies/slope
- https://muuktest.com/cs/c/?cta_guid=e132f1e4-6d87-4d72-b893-528cdf614b40&signature=secret-removed&portal_id=6035238&pageId=155742969701&placement_guid=43b3a3d7-0db5-4699-9a75-11bf4a591436&click=59aef909-b700-4832-bed3-dd839bb33891&redirect_url=APefjpF3oWX8k5kMfRypdBo7tXHu2t_0zCwn84PzevhrFNgiFffnFNh0TJDQvc2g6uJPvMYo4ZqlpYp6wiAKrSIYSb-TOYJO0x8WTrrOPjxtA2-lGusuqv3IKRBnkkDpP87xpgzWuJkPoszcUml8jh513CxPueu_nt2SsGCswJ2ZeAmoaTxSyrztIe4q1dJNUGRZZ3aIGxPlMVXHIA_H1biuAutQPEuxe3MgVm9XczYUtaq9DIjqxdUv37mAMMq1OG62iva0KUEsDeX5IhNgfcwTBEHy-hp6GQ&hsutk=43f9be3bc25406fbb8ff20ae1632bbbc&canon=https%3A%2F%2Fmuuktest.com%2Fblog%2Fadvantages-of-automation-testing&ts=1797295163248&contentType=blog-post: 301 to /book-a-demo
- https://muuktest.com/blog/api-testing-tool: 301 to /blog/api-automation-testing-tools
- https://muuktest.com/lp/api-testing-guide: 301, 301 to /blog/api-automation-testing-tools
- https://muuktest.com/qa-testing-services/: 301 to /
- https://muuktest.com/blog/test-cases-in-software-testing: 301 to /blog/how-to-write-test-cases
- https://muuktest.com/customers/counter-tools: 301 to /case-studies/counter-tools
- https://muuktest.com/customers/spiffy: 301 to /case-studies/spiffy
- https://muuktest.com/blog/end-to-end-test-coverage/: 301 to /blog/end-to-end-test-coverage

## Items expected open

- `SITE-03-2d7d540e` /lp/api-testing-guide: redirects (301) to https://muuktest.com/blog/api-automation-testing-tools (since 2026-12-15)
- `SITE-03-362b0775` /customers: redirects (301) to https://muuktest.com/case-studies (since 2026-12-15)
- `SITE-03-58b52c36` /customers/slope: redirects (301) to https://muuktest.com/case-studies/slope (since 2026-12-15)
- `SITE-03-62f6f7bc` /blog/end-to-end-test-coverage/: redirects (301) to https://muuktest.com/blog/end-to-end-test-coverage (since 2026-12-15)
- `SITE-03-6fae9b1f` /test-automation-services: redirects (301) to https://muuktest.com/ (since 2026-12-15)
- `SITE-03-78804604` /quickstart: redirects (301) to https://muuktest.com/pricing (since 2026-12-15)
- `SITE-03-85c7d319` /customers/counter-tools: redirects (301) to https://muuktest.com/case-studies/counter-tools (since 2026-12-15)
- `SITE-03-8976c1fd` /blog/test-cases-in-software-testing: redirects (301) to https://muuktest.com/blog/how-to-write-test-cases (since 2026-12-15)
- `SITE-03-9313c8eb` /cs/c/?cta_guid=e132f1e4-6d87-4d72-b893-528cdf614b40&signature=secret-removed&portal_id=6035238&pageId=155742969701&placement_guid=43b3a3d7-0db5-4699-9a75-11bf4a591436&click=59aef909-b700-4832-bed3-dd839bb33891&redirect_url=APefjpF3oWX8k5kMfRypdBo7tXHu2t_0zCwn84PzevhrFNgiFffnFNh0TJDQvc2g6uJPvMYo4ZqlpYp6wiAKrSIYSb-TOYJO0x8WTrrOPjxtA2-lGusuqv3IKRBnkkDpP87xpgzWuJkPoszcUml8jh513CxPueu_nt2SsGCswJ2ZeAmoaTxSyrztIe4q1dJNUGRZZ3aIGxPlMVXHIA_H1biuAutQPEuxe3MgVm9XczYUtaq9DIjqxdUv37mAMMq1OG62iva0KUEsDeX5IhNgfcwTBEHy-hp6GQ&hsutk=43f9be3bc25406fbb8ff20ae1632bbbc&canon=https%3A%2F%2Fmuuktest.com%2Fblog%2Fadvantages-of-automation-testing&ts=1797295163248&contentType=blog-post: redirects (301) to https://muuktest.com/book-a-demo?hsCtaTracking=43b3a3d7-0db5-4699-9a75-11bf4a591436%7Ce132f1e4-6d87-4d72-b893-528cdf614b40 (since 2026-12-15)
- `SITE-03-9e0bdf37` /customers/pienso: redirects (301) to https://muuktest.com/case-studies/pienso (since 2026-12-15)
- `SITE-03-ad381bbf` /customers/spiffy: redirects (301) to https://muuktest.com/case-studies/spiffy (since 2026-12-15)
- `SITE-03-c22233ff` /blog/api-testing-tool: redirects (301) to https://muuktest.com/blog/api-automation-testing-tools (since 2026-12-15)
- `SITE-03-e844d163` /qa-testing-services/: redirects (301) to https://muuktest.com/ (since 2026-12-15)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
