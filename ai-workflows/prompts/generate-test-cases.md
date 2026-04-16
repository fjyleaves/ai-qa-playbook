# Prompt: Generate Test Cases
> 用途：从需求文档或用户故事快速生成结构化测试用例

Use this prompt when you have a feature spec, user story, or API contract and need to produce a structured set of test cases quickly.

---

## Context to provide
> 使用前准备好这些信息，输入越具体，输出越可用

- Feature description or user story
- Acceptance criteria (if available)
- Known constraints or edge cases
- Tech stack (optional, helps tailor the output)

---

## Prompt template
> 复制以下 Prompt，填入 [] 占位符后发给 LLM

```
You are a senior QA engineer. Given the following feature description, generate a structured test case list.

Feature:
[PASTE FEATURE DESCRIPTION OR USER STORY HERE]

Acceptance criteria:
[PASTE ACCEPTANCE CRITERIA, OR WRITE "none provided"]

Requirements:
- Cover happy path, edge cases, and failure scenarios
- Group test cases by scenario (e.g., valid input, invalid input, boundary conditions)
- For each test case include: ID, title, preconditions, steps, expected result
- Flag any ambiguous requirements that need clarification before testing
```

---

## Expected output
> 期望输出：按场景分组的测试用例列表，末尾附需澄清的模糊点

A table or structured list with test cases grouped by scenario. Ambiguities listed separately at the bottom.

---

## Tips
> 输出太泛时的优化方法

- If the output is too generic, add a concrete example: *"For example, the order quantity field accepts 1–999"*
- Ask for boundary values explicitly if the spec has numeric ranges
- Follow up with: *"Now identify which of these are highest risk and should be automated first"*
