# Prompt: Generate Test Cases

Use this prompt when you have a feature spec, user story, or API contract and need to produce a structured set of test cases quickly.

---

## Context to provide

- Feature description or user story
- Acceptance criteria (if available)
- Known constraints or edge cases
- Tech stack (optional, helps tailor the output)

---

## Prompt template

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

A table or structured list with test cases grouped by scenario. Ambiguities listed separately at the bottom.

---

## Tips

- If the output is too generic, add a concrete example: *"For example, the order quantity field accepts 1–999"*
- Ask for boundary values explicitly if the spec has numeric ranges
- Follow up with: *"Now identify which of these are highest risk and should be automated first"*
