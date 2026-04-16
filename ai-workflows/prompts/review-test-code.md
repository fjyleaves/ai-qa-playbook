# Prompt: Review Test Code
> 用途：对测试文件做结构化 review，找出覆盖盲区和反模式

Use this to get a structured review of a test file or test suite — coverage gaps, maintainability issues, and anti-patterns.

---

## Context to provide
> 提供被测代码可以让 review 更精准，但非必须

- The test code to review
- What the tests are covering (brief description)
- The application code being tested (optional but helpful)

---

## Prompt template
> 复制以下 Prompt，填入 [] 占位符后发给 LLM

```
You are a senior QA engineer reviewing test code for quality.

Test code:
[PASTE TEST CODE HERE]

What this covers:
[BRIEF DESCRIPTION OF THE FEATURE OR MODULE BEING TESTED]

Application code (optional):
[PASTE RELEVANT APPLICATION CODE, OR OMIT]

Review for:
1. Coverage gaps — what important scenarios are not tested?
2. Anti-patterns — brittle assertions, hardcoded data, missing teardown, over-mocking, etc.
3. Maintainability — are tests readable and independently runnable?
4. Test isolation — do tests depend on each other or on external state?

For each issue found: describe the problem, show the problematic code, and suggest the fix.
```

---

## Expected output
> 期望输出：按严重程度分级的问题列表（critical / warning / suggestion），每条附改进代码

A structured list of issues with severity (critical / warning / suggestion), problematic code snippets, and concrete fixes.

---

## Tips
> 想聚焦特定维度时的变体用法

- Ask for a severity rating if you want to prioritize fixes: *"Rate each issue as critical, warning, or suggestion"*
- If you want to focus only on automation quality (not coverage): *"Focus only on code quality and anti-patterns, skip coverage analysis"*
- Follow up with: *"Rewrite the worst test in this file applying your suggestions"*
