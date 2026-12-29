# Usif Zac

I build small tools that solve problems I run into myself, and I write them up the way I'd want to find them: what it does, how to run it, and what the testing actually showed.

## Testing and QA

| Project | What it is |
| --- | --- |
| [api-testing-postman](https://github.com/Gsj0/api-testing-postman) | A Postman collection with automated assertions against the Restful Booker public API. 14 requests, 35 assertions, 0 failures on the last local run, and a GitHub Actions workflow that runs the same suite on every push. |
| [manual-testing-portfolio](https://github.com/Gsj0/manual-testing-portfolio) | A test plan, 20 executed test cases, 7 defect reports and an exploratory charter, all against the Swag Labs demo storefront. 13 cases passed and 7 failed, and every failure has reproduction steps. |
| [ui-testing-playwright](https://github.com/Gsj0/ui-testing-playwright) | A Playwright UI regression suite against the Swag Labs storefront: 23 tests over login, catalogue sorting, cart and checkout. 20 pass, and 3 are expected failures that track known defects, so the suite turns red the day one is fixed. GitHub Actions runs it on every push. |
| [api-testing-pytest](https://github.com/Gsj0/api-testing-pytest) | A pytest contract suite against the DummyJSON public API: 31 tests with JSON schema validation, cart arithmetic, auth and negative cases. One test is marked expected-to-fail for unrounded money, and GitHub Actions runs it nightly with a JUnit report. |
| [load-testing-k6](https://github.com/Gsj0/load-testing-k6) | Four k6 scenarios (smoke, load, stress, spike) with thresholds written into the scripts, run against a small practice API in the repo. Last run: 16,605 requests at 300 virtual users, 0% errors, p95 8.3ms, with the raw output committed. |
| [api-security-checklist](https://github.com/Gsj0/api-security-checklist) | A defensive OWASP API Top 10 checklist with ten checks that prove each one detects something, run against a deliberately weak lab API on loopback. 10 passed in 1.5s. |
| [accessibility-audit](https://github.com/Gsj0/accessibility-audit) | An accessibility audit of the Swag Labs demo storefront: axe-core on five pages plus manual keyboard checks, a WCAG 2.2 AA checklist, and five findings with evidence. The cart control cannot be reached with a keyboard. |
| [mobile-testing](https://github.com/Gsj0/mobile-testing) | A mobile testing checklist and test cases: 14 mobile web cases executed on iPhone 12 and Pixel 5 profiles with measured touch targets, plus 10 native cases written and not executed. |
| [data-driven-api-testing](https://github.com/Gsj0/data-driven-api-testing) | Data-driven API tests with Postman and Newman: one booking request, ten rows of CSV, per-row echo assertions, and a summary of the eight rows the practice API handled differently than asked. |
| [test-data-generator](https://github.com/Gsj0/test-data-generator) | A seeded test data generator with seven invariants over its own output, and the report from the run where three of them caught failures in the generator itself. |
| [regression-test-design](https://github.com/Gsj0/regression-test-design) | Risk-based regression test selection over a 24-test suite, measured against direct-only selection on 14 changes and 49 known failures, with the finding that area-level reachability saturates. |
| [bug-severity-toolkit](https://github.com/Gsj0/bug-severity-toolkit) | Severity and priority triage for bug reports with a lint for unreproducible ones, nine tests, and the two rules the first model failed: severity is a floor by impact class, priority is never looser than its severity. |
| [exploratory-sessions](https://github.com/Gsj0/exploratory-sessions) | Session-based exploratory testing: six charter sheets with a validator, and a debrief that counts kinds of exploration rather than sessions, naming the areas nobody touched. |
| [sql-for-testers](https://github.com/Gsj0/sql-for-testers) | SQL data checks that prove they can fail: eight checks against a database with eight planted defects, and the three wrong versions that missed them. |
| [gh-actions-test-matrix](https://github.com/Gsj0/gh-actions-test-matrix) | A GitHub Actions test matrix that plans its shards from measured durations, with the numbers showing why the plan bought 3 0x0p+0nd where the startup floor sits. |
| [contract-mock-api](https://github.com/Gsj0/contract-mock-api) | A mock API that validates requests against the contract: five broken clients that a lenient mock passed and a strict one caught. |
| [test-metrics-dashboard](https://github.com/Gsj0/test-metrics-dashboard) | Test metrics from 20 real JUnit runs: pass rate, failures by test, flake detection and runtime share, with the 99.5 0x0p+0t hid both. |
| [e2e-api-ui](https://github.com/Gsj0/e2e-api-ui) | An end-to-end suite that drives a form flow like a browser (token, cookies, 303) and the bug it found: an API creating two orders from one request. |
| [qa-portfolio](https://github.com/Gsj0/qa-portfolio) | The index of all 18 QA projects: repo, what each one proves, and the write-up, kept honest by a link checker in CI. |

## Other work

| Project | What it is |
| --- | --- |
| [B-80](https://github.com/Gsj0/B-80) | Smart access dashboard for my building's main door. Opens the entrance from a phone, shows the live door state, keeps an open history in the database, and has a cancel path for a press that should not go through. Running and in daily use. |

## How I test

- Read the value, not the label. A dropdown that says "Price (low to high)" is not a sorted list, and an image that loads is not the right image.
- Check the arithmetic by hand. Item totals, tax and order totals should add up, and when they do not, that is the bug.
- Break the required fields on purpose: submit empty, then submit with one field missing at a time.
- Report what happened, what should have happened, and the shortest set of steps that shows it again.

Every result in the projects above comes from a run I did, with the numbers included.
