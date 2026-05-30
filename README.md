# Explain Math Without LaTeX

A universal agent instruction pack for explaining math in readable plain language instead of raw LaTeX source.

It is meant for math help where ordinary learners should not have to read commands like `\frac`, `\sqrt`, or `^{}`. The instructions ask an AI agent to translate formulas into readable notation and plain-language steps before solving.

## Use With Any Agent

Copy the contents of [UNIVERSAL_AGENT_INSTRUCTIONS.md](UNIVERSAL_AGENT_INSTRUCTIONS.md) into the agent's system prompt, custom instructions, project instructions, memory, or skill/instruction feature.

Use it with:

- ChatGPT custom instructions or project instructions
- Claude project instructions
- Gemini Gems or custom instructions
- Cursor rules
- Windsurf rules
- Continue rules
- Any local or hosted agent that accepts reusable instructions

## Use With Codex

Copy this folder into your Codex skills directory:

```bash
cp -R explain-math-without-latex ~/.codex/skills/
```

Restart or reload Codex so the skill can be discovered.

Codex-specific metadata is in [SKILL.md](SKILL.md) and [agents/openai.yaml](agents/openai.yaml).

## Trigger Examples

- 不要用 LaTeX，人话解释这个函数
- 普通人看不懂这个公式，帮我翻译
- Explain this derivative without raw LaTeX
- Convert this LaTeX-heavy solution into readable math
