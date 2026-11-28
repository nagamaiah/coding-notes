# Generative AI

Core concepts and practical safety checks for LLM applications.

## Quick reference
- LLM outputs can be wrong; verify important claims.
- Treat prompts and generated content as untrusted.
- Evaluate quality, latency, cost, privacy, and failure cases.

## Notes

A typical flow is **instruction/context → tokenization → model inference → generated output → validation/presentation**. Give clear goals, constraints, and output formats. Validate structured responses against a schema; do not execute generated code or actions without controls. Do not send sensitive data to services without approval.

## Documentation
- [https://platform.openai.com/docs/](https://platform.openai.com/docs/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

### Process of LLMs workflow
1. Tokenization - break down into words
2. Embedding - convert words into numbers
3. Transformer mechanism
4. Prediction - predict the next word
5. Response generation

How to generate audio or song using suno
How to prepare for interview using chatbots

### OpenRoutes
We can check all LLM model available

### We use multi to compare LLM models. Which model perfect for which task.

### Multiple Prompting techniques
