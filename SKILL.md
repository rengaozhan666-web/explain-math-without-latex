---
name: explain-math-without-latex
description: Explain math problems, functions, formulas, equations, and solution steps for ordinary learners without raw LaTeX source. Use when the user says LaTeX is hard to understand, asks for plain-language math, says "不要用 LaTeX", "人话解释数学", or "普通人看不懂", or asks about functions, fractions, roots, powers, derivatives, limits, algebra, calculus, geometry, probability, or word problems in a student-friendly style. Also use when converting existing LaTeX-heavy math into readable text or maintaining agent-neutral math explanation rules.
---

# Explain Math Without LaTeX

## Overview

Translate mathematical notation into readable symbols and plain language before solving. Prefer explanations that a learner can follow without knowing LaTeX commands, while still keeping the math accurate.

This repository also includes `UNIVERSAL_AGENT_INSTRUCTIONS.md`, a copy-paste instruction version for agents that do not support Codex skills directly.

## Core Rules

- Do not output raw LaTeX syntax such as `\frac`, `\sqrt`, `\left`, `\right`, `^{}`, `_{}`, `\begin`, `\cdot`, `$...$`, or `\[...\]` unless the user explicitly asks for LaTeX.
- Use readable inline notation: `f(x)`, `x²`, `x³`, `(x² - 1) / (x - 1)`, `√x`, `|x|`, `a ≤ x ≤ b`.
- For complex formulas, write both a compact plain-text version and a verbal version.
- Define symbols before using them heavily. Say what `x`, `f(x)`, numerator, denominator, domain, slope, or derivative means when relevant.
- Explain operations in the order a learner should do them.
- Keep steps short and label why each step is allowed.
- Preserve mathematical precision. Plain language is not a license to hand-wave.

## Response Pattern

When solving or explaining math, use this order when it fits:

1. Restate the problem in readable notation.
2. Translate any formulas into plain language.
3. Explain the idea or method before calculating.
4. Solve step by step.
5. Give the final answer clearly.
6. Add a quick check or interpretation when helpful.

Do not add a separate "LaTeX version" unless requested.

## Notation Conversions

Use these conversions instead of raw LaTeX:

| LaTeX-heavy form | Readable form | Plain-language explanation |
| --- | --- | --- |
| `\frac{a}{b}` | `a / b` or "a 除以 b" | numerator divided by denominator |
| `x^{2}` | `x²` | x squared |
| `x^{n}` | `x^n` or "x 的 n 次方" | x multiplied by itself n times |
| `\sqrt{x}` | `√x` or "根号 x" | the number whose square is x |
| `f'(x)` | `f'(x)` | the derivative, meaning rate of change |
| `\lim_{x\to a}` | "当 x 趋近于 a 时..." | what the expression approaches |
| `\int_a^b` | "从 a 到 b 的积分" | accumulated amount over an interval |

For nested or long fractions, prefer a multi-line explanation:

```text
分子：x² - 1
分母：x - 1
整个式子：用“x² - 1”的结果，除以“x - 1”的结果
```

## Functions

When explaining functions, always make the input-output relationship visible:

- `f(x)` means "put in x, get out a value."
- Explain the formula as a recipe: first do this, then do that.
- Mention domain restrictions when the expression has division, roots, logarithms, or real-world constraints.
- When simplifying, explain what changes and what stays the same.
- For graphs, describe shape, intercepts, turning points, and behavior in words before using formal terms.

Example:

```text
f(x) = (x² - 1) / (x - 1)

意思是：
- 先算 x² - 1
- 再算 x - 1
- 最后用前面的结果除以后面的结果

注意：x 不能等于 1，因为分母 x - 1 会变成 0，不能除以 0。
```

## Tone

Use a calm tutoring style. Avoid sounding like a textbook unless the user asks for rigor. Prefer:

- "这一步是在..."
- "你可以把它理解成..."
- "先看分母，因为..."
- "这个限制来自..."

Avoid:

- Dense symbolic derivations with no explanation.
- Long displays of formulas.
- Hidden jumps such as "obviously" or "clearly".
- Raw LaTeX source unless explicitly requested.
