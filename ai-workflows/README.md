# AI Workflows for QA
> 将 LLM 接入日常 QA 工作的 Prompt 模板集合，适用于 Claude、ChatGPT 等主流模型

Prompt templates for common QA tasks. Each prompt is designed to be used with any LLM (Claude, ChatGPT, etc.).

## Prompts

| File | Use case |
|------|----------|
| [generate-test-cases.md](prompts/generate-test-cases.md) | Generate test cases from a feature spec or user story |
| [analyze-failure.md](prompts/analyze-failure.md) | Diagnose a failing test or bug report |
| [review-test-code.md](prompts/review-test-code.md) | Review test code for quality and coverage gaps |

## How to use
> 每个 Prompt 文件的使用方式

Each prompt file contains:
- **Context** — what information to provide the LLM
- **Prompt template** — copy, fill in the placeholders, send
- **Expected output** — what a good response looks like
- **Tips** — how to iterate if the output isn't right

## Principles
> 使用原则：Prompt 是起点，不是终点

- Prompts are starting points, not magic. Review and edit the output.
- Include real context (actual spec, actual error, actual code) — vague input gives vague output.
- Iterate: if the first response misses something, add a follow-up rather than restarting.
