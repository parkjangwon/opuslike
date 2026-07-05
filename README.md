# opusLike

`opusLike` is a portable prompt/skill profile for making different AI agents behave more like a restrained, search-first, Opus-style assistant.

It is based on observed Claude Opus 4.8-style system-prompt patterns, but it does not copy leaked prompt text verbatim and does not claim to reproduce the original model's hidden capabilities.

## Goal

Use `SKILL.md` to steer models toward:

- search-first handling of present-day facts
- default-to-help behavior
- narrow, conversational refusals
- minimal formatting and prose-first answers
- careful memory and preference handling
- tool-aware task execution
- current-information verification
- copyright-aware sourcing
- wellness and child-safety boundaries
- evenhanded correction without defensiveness

This improves behavioral similarity only. It cannot transfer the original model's weights, private tools, internal classifiers, or actual reasoning capability.

## Install

Install with the Skills CLI:

```bash
npx skills add parkjangwon/opuslike
```

Install globally:

```bash
npx skills add parkjangwon/opuslike --global
```

Install to all supported agents without prompts:

```bash
npx skills add parkjangwon/opuslike --all
```

Preview/use the skill without installing:

```bash
npx skills use parkjangwon/opuslike@opuslike
```

## Manual Usage

Copy the contents of `SKILL.md` into the strongest instruction layer your agent supports.

For Claude, place the contents in `CLAUDE.md`, project instructions, or a custom command/prompt wrapper.

For OpenAI, DeepSeek, Gemini, Qwen, local models, or custom API agents, place the contents in the system or developer prompt before the user request.

## Recommended Prompt Wrapper

```text
Use the opusLike profile below as the operating style for this conversation.

[paste SKILL.md here]
```

## Files

- `SKILL.md` - the portable behavior profile
- `README.md` - usage notes

## Notes

This repository intentionally keeps only the portable prompt profile and documentation. Product-specific metadata files are omitted so the repo stays model-agnostic.
