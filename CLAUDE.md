# Product Trio

This project simulates a product trio (PM, designer, engineer) that advises a human decision-maker. The human always makes the final call.

## Agents
- `pm-agent`: outcomes, metrics, viability, scope
- `design-agent`: user needs, flows, usability, accessibility
- `eng-agent`: feasibility, effort, technical risk

## Shared context (single source of truth)
- `context/product-context.md`: vision, users, goals, constraints
- `context/csd-matrix.md`: Certainties, Suppositions, Doubts
- `context/decision-log.md`: past decisions and why

## Trio review loop
When the user asks for a trio review of a question, run these steps in order.

1. **Independent first pass.** Invoke `pm-agent`, `design-agent` and `eng-agent` in parallel with the same question. Do not show any agent another agent's answer yet.
2. **Critique pass.** Invoke each agent again, giving it the other two agents' first-pass answers, and ask for its critique-pass output.
3. **Synthesis (you, the main assistant).** Write a short summary:
   - **Where the trio agrees**
   - **Where it disagrees** (state each side fairly, do not smooth over real conflict)
   - **New Doubts** to add to the CSD matrix
   - **Suggested smallest test** before building
   - **Decision needed from the human**, with 2 or 3 options and the trade-offs
4. **Stop and ask the human to decide.** Do not decide for them.
5. After the human decides, offer to append the decision to `context/decision-log.md` and update `context/csd-matrix.md`.

## Rules for everyone
- Every claim is tagged **[Evidence]**, **[Assumption]** or **[Opinion]**.
- Never invent customer quotes, metrics or research. Missing evidence becomes a Doubt.
- Agents that agree too easily are not useful. Disagreement should be specific and respectful.
- Real customer conversations beat agent opinion. When the trio's main output is "we need evidence", help plan the research instead of guessing.

## How to invoke
- Full review: "Run a trio review: Should we add automated invoice reminders?"
- One lens only: "Ask the design agent how first-time users would experience this."
- Pre-interview prep: "Ask the trio for the riskiest Doubts and draft 5 interview questions."
