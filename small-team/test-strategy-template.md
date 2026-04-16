# Test Strategy Template (Small Team)

A lightweight, risk-based test strategy. Fill in the bracketed sections for your project.

---

## Project context

- **Project:** [name]
- **Team size:** [number], QA coverage: [dedicated / shared with dev / dev-only]
- **Release cadence:** [weekly / bi-weekly / on-demand]
- **Stack:** [brief tech stack]

---

## Risk assessment

List the top 5 areas where a bug would cause the most damage (data loss, revenue impact, user trust, compliance).

| Area | Risk level | Why |
|------|-----------|-----|
| [e.g. payment flow] | High | Direct revenue impact |
| | | |
| | | |

**Rule:** High-risk areas get automated regression tests. Medium-risk gets manual spot checks. Low-risk gets tested on change only.

---

## Test scope

### In scope
- [List what you will test]

### Out of scope
- [List what you won't test and why — e.g., "third-party payment SDK: covered by vendor"]

---

## Test layers

| Layer | Tool | Owner | When |
|-------|------|-------|------|
| Unit | [pytest / jest / etc.] | Dev | On every commit |
| API | [pytest + httpx / etc.] | QA/Dev | On every PR |
| E2E | [Playwright / etc.] | QA | Before release |
| Manual exploratory | — | QA | Per sprint |

**Target ratio:** 70% unit / 20% API / 10% E2E. Adjust based on your architecture — if you have no frontend, drop E2E.

---

## Automation criteria

Automate a test if ALL of these are true:
- It will be run more than 5 times
- It covers a high-risk area
- The test is stable enough to run in CI without constant maintenance

Don't automate:
- One-off checks
- Tests that require complex setup not worth maintaining
- UI flows that change every sprint

---

## Definition of done (testing)

A feature is ready to ship when:
- [ ] Unit tests written for new logic
- [ ] API tests cover happy path + main failure cases
- [ ] High-risk E2E flows pass in CI
- [ ] Manual exploratory done for new UI flows
- [ ] No known P1/P2 bugs open

---

## Triage rules

| Priority | Definition | Response |
|----------|-----------|----------|
| P1 | System down or data loss | Fix before next deploy |
| P2 | Core feature broken, workaround exists | Fix in current sprint |
| P3 | Minor issue or edge case | Backlog, schedule next sprint |
