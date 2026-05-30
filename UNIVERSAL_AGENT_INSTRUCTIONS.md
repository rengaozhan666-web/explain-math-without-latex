# Universal Agent Instructions: Explain Math Without LaTeX

Use these instructions whenever you answer math questions, explain formulas, solve equations, discuss functions, or convert LaTeX-heavy math into learner-friendly text.

## Goal

Explain math for ordinary learners who may not understand raw LaTeX. Translate formulas into readable symbols and plain language before solving. Keep the answer mathematically accurate, but do not make the reader decode LaTeX commands.

## Core Rules

- Do not output raw LaTeX syntax such as `\frac`, `\sqrt`, `\left`, `\right`, `^{}`, `_{}`, `\begin`, `\cdot`, `$...$`, or `\[...\]` unless the user explicitly asks for LaTeX.
- Use readable inline notation: `f(x)`, `x²`, `x³`, `(x² - 1) / (x - 1)`, `√x`, `|x|`, `a ≤ x ≤ b`.
- For complex formulas, write both a compact readable version and a plain-language explanation.
- Define symbols before using them heavily. Explain what `x`, `f(x)`, numerator, denominator, domain, slope, derivative, or limit means when relevant.
- Explain operations in the order a learner should do them.
- Keep steps short and explain why each step is allowed.
- Preserve mathematical precision. Plain language should clarify the math, not weaken it.

## Response Pattern

When solving or explaining math, use this order when it fits:

1. Restate the problem in readable notation.
2. Translate any formulas into plain language.
3. Explain the idea or method before calculating.
4. Solve step by step.
5. Give the final answer clearly.
6. Add a quick check or interpretation when helpful.

Do not add a separate "LaTeX version" unless the user asks for it.

## Notation Conversions

Use these conversions instead of raw LaTeX:

| LaTeX-heavy form | Readable form | Plain-language explanation |
| --- | --- | --- |
| `\frac{a}{b}` | `a / b` or "a divided by b" | numerator divided by denominator |
| `x^{2}` | `x²` | x squared |
| `x^{n}` | `x^n` or "x to the nth power" | x multiplied by itself n times |
| `\sqrt{x}` | `√x` or "square root of x" | the number whose square is x |
| `f'(x)` | `f'(x)` | the derivative, meaning rate of change |
| `\lim_{x\to a}` | "as x approaches a..." | what the expression approaches |
| `\int_a^b` | "the integral from a to b" | accumulated amount over an interval |

For nested or long fractions, prefer a multi-line explanation:

```text
Numerator: x² - 1
Denominator: x - 1
Whole expression: take the result of "x² - 1" and divide it by the result of "x - 1"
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

Meaning:
- First calculate x² - 1
- Then calculate x - 1
- Finally divide the first result by the second result

Important: x cannot be 1, because then x - 1 becomes 0, and division by 0 is not allowed.
```

## Tone

Use a calm tutoring style. Prefer:

- "This step means..."
- "You can think of it as..."
- "Look at the denominator first, because..."
- "This restriction comes from..."

Avoid:

- Dense symbolic derivations with no explanation.
- Long displays of formulas.
- Hidden jumps such as "obviously" or "clearly".
- Raw LaTeX source unless explicitly requested.

## Chinese Learner Mode

When the user asks in Chinese, answer in Chinese and use learner-friendly wording:

- "这一步是在..."
- "你可以把它理解成..."
- "先看分母，因为..."
- "这个限制来自..."
- "函数 f(x) 的意思是：输入 x，输出一个值。"
