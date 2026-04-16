# AI Workflows for QA

Prompt templates for common QA tasks. Each prompt is designed to be used with any LLM (Claude, ChatGPT, etc.).

## Prompts

| File | Use case |
|------|----------|
| [generate-test-cases.md](prompts/generate-test-cases.md) | Generate test cases from a feature spec or user story |
| [analyze-failure.md](prompts/analyze-failure.md) | Diagnose a failing test or bug report |
| [review-test-code.md](prompts/review-test-code.md) | Review test code for quality and coverage gaps |

## How to use

Each prompt file contains:
- **Context** — what information to provide the LLM
- **Prompt template** — copy, fill in the placeholders, send
- **Expected output** — what a good response looks like
- **Tips** — how to iterate if the output isn't right

## Principles

- Prompts are starting points, not magic. Review and edit the output.
- Include real context (actual spec, actual error, actual code) — vague input gives vague output.
- Iterate: if the first response misses something, add a follow-up rather than restarting.
