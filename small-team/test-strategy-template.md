# Test Strategy Template (Small Team)
> 适合 10 人以下团队的轻量化测试策略，填入括号内容即可直接使用

A lightweight, risk-based test strategy. Fill in the bracketed sections for your project.

---

## Project context
> 项目基本信息

- **Project:** [name]
- **Team size:** [number], QA coverage: [dedicated / shared with dev / dev-only]
- **Release cadence:** [weekly / bi-weekly / on-demand]
- **Stack:** [brief tech stack]

---

## Risk assessment
> 找出最高风险的 5 个区域——出问题损失最大的地方就是测试重点

List the top 5 areas where a bug would cause the most damage (data loss, revenue impact, user trust, compliance).

| Area | Risk level | Why |
|------|-----------|-----|
| [e.g. payment flow] | High | Direct revenue impact |
| | | |
| | | |

**Rule:** High-risk areas get automated regression tests. Medium-risk gets manual spot checks. Low-risk gets tested on change only.
> 原则：高风险自动化回归，中风险人工抽检，低风险改动时才测

---

## Test scope
> 明确边界：测什么、不测什么，避免隐性假设

### In scope
- [List what you will test]

### Out of scope
- [List what you won't test and why — e.g., "third-party payment SDK: covered by vendor"]

---

## Test layers
> 测试分层：每层的工具、负责人、触发时机

| Layer | Tool | Owner | When |
|-------|------|-------|------|
| Unit | [pytest / jest / etc.] | Dev | On every commit |
| API | [pytest + httpx / etc.] | QA/Dev | On every PR |
| E2E | [Playwright / etc.] | QA | Before release |
| Manual exploratory | — | QA | Per sprint |

**Target ratio:** 70% unit / 20% API / 10% E2E. Adjust based on your architecture — if you have no frontend, drop E2E.
> 参考比例：7:2:1，无前端则去掉 E2E 层

---

## Automation criteria
> 自动化决策标准：不是所有测试都值得自动化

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
> 发布前的测试完成标准，用于 PR review 或 sprint 结束检查

A feature is ready to ship when:
- [ ] Unit tests written for new logic
- [ ] API tests cover happy path + main failure cases
- [ ] High-risk E2E flows pass in CI
- [ ] Manual exploratory done for new UI flows
- [ ] No known P1/P2 bugs open

---

## Triage rules
> Bug 优先级定义和响应规则

| Priority | Definition | Response |
|----------|-----------|----------|
| P1 | System down or data loss | Fix before next deploy |
| P2 | Core feature broken, workaround exists | Fix in current sprint |
| P3 | Minor issue or edge case | Backlog, schedule next sprint |
