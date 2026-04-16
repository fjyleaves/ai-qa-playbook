# Contributing

## Adding a new prompt

1. Create a file in `ai-workflows/prompts/`
2. Use this structure:
   - **Context to provide** — what input the LLM needs
   - **Prompt template** — the actual prompt with `[PLACEHOLDERS]`
   - **Expected output** — what a good response looks like
   - **Tips** — how to iterate
3. Add an entry to `ai-workflows/README.md`

## Adding small-team content

- Keep it practical and opinionated — avoid "it depends" without a concrete recommendation
- Templates should be fillable in under 30 minutes
- If something requires a large team or dedicated tooling, it doesn't belong here

## General guidelines

- English only
- No vendor lock-in — prompts should work with any LLM
- Real examples over abstract advice
