<h1 align="center">Mohanad Yehia</h1>

<p align="center">
  <b>Software QA Engineer</b> · Test automation across web, mobile and API<br>
  ISTQB Certified Tester: CTFL 4.0 and CT-GenAI · Cairo, Egypt · UTC+2
</p>

<p align="center">
  <a href="https://linkedin.com/in/mohanad49">LinkedIn</a> ·
  <a href="https://myehia.vercel.app">Portfolio</a> ·
  <a href="https://testpulse-eight.vercel.app">Live QA dashboard</a> ·
  <a href="mailto:mohanned.3262@gmail.com">Email</a>
</p>

---

I'm a QA engineer. By day I own quality on a live, payment-integrated platform at
**Blue Ribbon**, where I authored **5,000+ test cases**, drove **600+ defects to
resolution**, and took the team from testing everything by hand to **85% of the
admin-portal regression suite running on one command in CI**. Over the summer of 2026 I tested Egypt's
national data-protection regulator platform (MCIT PDPC) at **Atos**: test design across
25 user stories, and API tests that found the bugs the interface could not show me.

The repositories below are the same discipline applied in public. Seven of them run every
night, the LLM harness replays its recorded runs every week, and the JMeter report's checks
run on each push. The badges are live, including one that is red on purpose, and one repo
has no badge at all because a real product gate in it is failing.

## Featured work

### 🎯 A full QA engagement

**[caldiy-qa-strategy](https://github.com/Mohanad49/caldiy-qa-strategy)**: six phases
against a real scheduling platform: risk-led strategy, a Dockerised pinned instance,
API contract tests, Playwright lifecycle coverage, a 14-test timezone/DST suite, BDD,
axe and visual gates, k6 performance gates with a capacity-one contention proof, tiered
CI, and two defect reports filed upstream.

The result I'd want read first is the one that isn't green: **accessibility passes 1 of 3
surfaces**, and that stays visible. It's a finding about the product, not a flaky test to
retry away, which is also why there is no CI badge on that repo while a real product gate
is failing. **[Allure report →](https://mohanad49.github.io/caldiy-qa-strategy/)**

### 🛠 Tools I built

| | |
|---|---|
| **[TestPulse](https://github.com/Mohanad49/testpulse)**: test observability and flake detection<br>[![CI](https://github.com/Mohanad49/testpulse/actions/workflows/ci.yml/badge.svg)](https://github.com/Mohanad49/testpulse/actions/workflows/ci.yml) | A CI suite has no memory, so "this test is flaky" and "you broke this on Tuesday" look identical. TestPulse ingests results over time and tells them apart with two flake strategies whose tradeoffs are argued, not assumed. Five of my repositories report into it nightly.<br>Python · FastAPI · React · Postgres. **[Live dashboard →](https://testpulse-eight.vercel.app)** |
| **[llm-eval-harness](https://github.com/Mohanad49/llm-eval-harness)**: evaluating non-deterministic systems<br>[![CI](https://github.com/Mohanad49/llm-eval-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/Mohanad49/llm-eval-harness/actions/workflows/ci.yml) [![Red team](https://github.com/Mohanad49/llm-eval-harness/actions/workflows/redteam.yml/badge.svg)](https://github.com/Mohanad49/llm-eval-harness/actions/workflows/redteam.yml) | `assertEqual` does not work on a system that answers differently each time. This measures pass *rates* with confidence intervals, validates its own LLM judge against human labels (κ 0.51, so it gates on nothing), and red-teams the subject.<br>**The red badge is the result:** the security gate fails because the suite found real data leaks. A gate that cannot fail anything is decoration. **[Report →](https://mohanad49.github.io/llm-eval-harness/)** |

### 🧪 Automation frameworks

| Repository | What it demonstrates | Stack |
|---|---|---|
| **[orangehrm-playwright](https://github.com/Mohanad49/orangehrm-playwright)** [![CI](https://github.com/Mohanad49/orangehrm-playwright/actions/workflows/playwright.yml/badge.svg)](https://github.com/Mohanad49/orangehrm-playwright/actions/workflows/playwright.yml) | E2E across HR modules. The app under test runs in Docker after the public demo turned out to accept writes with `200` and discard them, which took the suite from 2/18 to 18/18 | Playwright · TypeScript |
| **[open-source-webapp-qa-portfolio](https://github.com/Mohanad49/open-source-webapp-qa-portfolio)** [![CI](https://github.com/Mohanad49/open-source-webapp-qa-portfolio/actions/workflows/qa.yml/badge.svg)](https://github.com/Mohanad49/open-source-webapp-qa-portfolio/actions/workflows/qa.yml) | 70 checks over auth, forms, waits, tables, alerts and uploads: the Selenium predecessor to the Playwright work above | Selenium · pytest |
| **[github-api-tests](https://github.com/Mohanad49/github-api-tests)** [![CI](https://github.com/Mohanad49/github-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Mohanad49/github-api-tests/actions/workflows/api-tests.yml) | REST coverage with JSON Schema validation, negative cases, and a client that paces itself against GitHub's secondary rate limits | Python · requests · pytest |
| **[api-testing-framework-ci](https://github.com/Mohanad49/api-testing-framework-ci)** [![CI](https://github.com/Mohanad49/api-testing-framework-ci/actions/workflows/api-evidence.yml/badge.svg)](https://github.com/Mohanad49/api-testing-framework-ci/actions/workflows/api-evidence.yml) | Full CRUD lifecycle with auth, data-driven payloads and a published evidence hub | Postman · Newman |
| **[wikipedia-maestro](https://github.com/Mohanad49/wikipedia-maestro)** [![CI](https://github.com/Mohanad49/wikipedia-maestro/actions/workflows/maestro.yml/badge.svg)](https://github.com/Mohanad49/wikipedia-maestro/actions/workflows/maestro.yml) | Mobile flows on a real Android app, on an emulator, in CI | Maestro · Android |
| **[jmeter_performance_testing_report](https://github.com/Mohanad49/jmeter_performance_testing_report)** [![CI](https://github.com/Mohanad49/jmeter_performance_testing_report/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Mohanad49/jmeter_performance_testing_report/actions/workflows/api-tests.yml) | Load testing a prediction API and reporting latency against explicit acceptance criteria | JMeter · Python |

## Open source contributions

I fix bugs in open-source testing tools. Maintainers have merged 100+ of my pull requests. The four I'd point to first:

| Project | Pull request | Merged |
|---|---|---|
| TestNG | [#3622](https://github.com/testng-team/testng/pull/3622): `testng.test.classpath` entries such as `./out`, a symlink or a `.jar` path made package scans find no tests. Fixes [#573](https://github.com/testng-team/testng/issues/573), open since 2014 | Nov 2026 |
| pytest | [#15492](https://github.com/pytest-dev/pytest/pull/15492): attributes recorded with `record_xml_attribute` reach the JUnit XML report when the tests run under pytest-xdist. Fixes [#8654](https://github.com/pytest-dev/pytest/issues/8654), open since 2020 | Dec 2026 |
| Mocha | [#6497](https://github.com/mochajs/mocha/pull/6497): Mocha fails with an error that names the file when a test file never finishes loading, instead of exiting with success and no output. Fixes [#4948](https://github.com/mochajs/mocha/issues/4948), open since 2022 | Dec 2026 |
| REST Assured | [#2098](https://github.com/rest-assured/rest-assured/pull/2098): RestAssuredMockMvc stops clearing a Spring Security context it did not set. Fixes [#1617](https://github.com/rest-assured/rest-assured/issues/1617), open since 2022 | Dec 2026 |

**[All merged pull requests, 100+ →](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AMohanad49+-user%3AMohanad49+-user%3AAhmedWaleedElFar&type=pullrequests)**

## What I work with

|  |  |
|---|---|
| **Automation** | Playwright · Selenium · pytest · Maestro · Appium · Cucumber (BDD/Gherkin) |
| **API & performance** | REST · JSON Schema · Postman/Newman · Bruno · k6 · JMeter · Allure |
| **Languages** | Python · TypeScript · JavaScript · Java · SQL |
| **Infrastructure** | GitHub Actions · Azure DevOps · Docker · PostgreSQL · FastAPI |
| **Practice** | Test strategy · risk-based prioritisation · defect reporting · flake triage · CI/CD |

## Background

**ISTQB Certified Tester, Foundation Level (CTFL 4.0)** and **Testing with Generative AI (CT-GenAI)**, 2026. B.Sc. Computer Science &
Engineering, **German University in Cairo** (2026). Graduation project: car price
prediction over a 3M-record dataset, best R² 0.947. Junior TA for CSEN202 across
100+ students.

Arabic (native) · English (C1) · German (A2)

<p align="center">
  <img src="./profile/streak.svg" alt="GitHub contribution streak" />
</p>
