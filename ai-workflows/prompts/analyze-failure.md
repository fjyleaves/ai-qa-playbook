# Prompt: Analyze Test Failure

Use this when a test is failing and you want help diagnosing the root cause — especially useful for flaky tests or failures with unclear error messages.

---

## Context to provide

- The failing test code
- The error message / stack trace
- What the test is supposed to verify
- Recent changes to the codebase (if known)

---

## Prompt template

```
You are a senior QA engineer helping diagnose a test failure.

Test code:
[PASTE TEST CODE HERE]

Error message / stack trace:
[PASTE ERROR OUTPUT HERE]

What this test is verifying:
[ONE SENTENCE DESCRIPTION]

Recent changes (if any):
[DESCRIBE RECENT CODE CHANGES, OR WRITE "none known"]

Please:
1. Identify the most likely root cause
2. Distinguish between a test bug and an application bug
3. Suggest the minimal fix
4. If this could be a flaky test, explain why and how to make it more stable
```

---

## Expected output

A diagnosis with clear distinction between test code issues vs application bugs, plus a concrete fix suggestion.

---

## Tips

- Always include the full stack trace, not just the last line
- If the test passes locally but fails in CI, add: *"The test passes locally but fails in CI"* — this shifts the analysis toward environment differences
- For flaky tests: *"This test fails about 1 in 5 runs"* helps the LLM focus on timing and state issues
