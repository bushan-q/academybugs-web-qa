# AcademyBugs | Exploratory Web QA

Manual testing and technical defect investigation on the [AcademyBugs demo store](https://academybugs.com/find-bugs/).

**Tester:** Rushan · **Practice dates:** December 25–26, 2026 (KST)  
**Tools:** Google Chrome, Chrome DevTools (Network and Console), GitHub.  
**Scope:** Catalog, sorting, product detail pages, registration and login, cart, navigation, localization, and network resilience.

## Results

- 15 distinct defect observations documented from the exploratory session, including one combined localization/layout observation split into two entries for triage. These are not 15 independently verified AcademyBugs exercise completions.
- 1 additional network-recovery defect reproduced independently of the site's built-in bug prompts.
- Technical evidence captured for a manufacturer link (404), a missing product image (404), and a failed cart XHR that left the UI stuck.
- Compared normal versus throttled network loading and recorded an offline/recovery scenario.

## Documentation

- [Exploratory findings](findings/defect-register.md): observations, expected behavior, classification and evidence status.
- [Technical investigation](devtools/technical-investigation.md): HTTP evidence, network measurements and limitations.
- [Detailed recovery bug report](bug-reports/BUG-016.md): reproduction steps and observed behavior.

- [Request blocking and payload analysis (Dec 27)](devtools/request-blocking-and-payload.md): scoped network failure, successful retry after unblocking, cart and login HTTP analysis on Automation Exercise.

## Limitations

This is a learning project, not a commercial release assessment. The store intentionally contains defects. Most exploratory observations have not been re-executed or documented with complete reproduction details; classifications are preliminary. A progress screenshot displayed 11/25 recognized bugs at that point, and a later screenshot displayed a badge of 13; the defect register is a separate record of tester-reported observations. Exact browser version, complete cross-browser coverage, and original run logs were not recorded. Severity and priority proposals are illustrative, not stakeholder decisions.
