# Product Trio

Three Claude Code subagents (PM, designer, engineer) that review a product decision from different angles, critique each other, and hand the final call back to you.

Built for solo designers, founders and small teams who don't have a PM and an engineer to argue with.

> The agents advise. You decide. They are a way to pressure-test your thinking before you talk to real customers, not a replacement for it.

## What you get

| Agent | Lens | Always asks |
|---|---|---|
| `pm-agent` | Outcomes, metrics, viability, scope | Which metric does this move? What are we not doing? |
| `design-agent` | User needs, flows, usability, accessibility | Where would a first-time user hesitate? What are the edge cases? |
| `eng-agent` | Feasibility, effort, technical risk | What is the simplest buildable version? What could break? |

Plus shared context files they all read (`context/`) and a review loop defined in `CLAUDE.md`.

## How a review works

1. **Independent first pass:** all three agents answer the same question without seeing each other's answers, so they don't anchor on one another.
2. **Critique pass:** each agent reads the other two answers and responds with where it agrees, disagrees and what changed its mind.
3. **Synthesis:** Claude summarizes agreements, real conflicts, new Doubts and the smallest test to run before building.
4. **You decide.** Then you can log the decision and update your CSD matrix.

## Built-in rules

- Every claim is tagged **[Evidence]**, **[Assumption]** or **[Opinion]**.
- Agents must not invent customer quotes, metrics or research. Missing evidence becomes a Doubt in `context/csd-matrix.md`.
- Agents must not contradict a logged decision without saying so.

## Quick start

Requires [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).

```bash
git clone https://github.com/ericundisputed/product-trio.git
cd product-trio
claude
```

1. Fill in `context/product-context.md`. This is what makes the agents useful. Write "Unknown" instead of guessing.
2. Add what you currently know and believe to `context/csd-matrix.md`.
3. Run `/agents` inside Claude Code to confirm `pm-agent`, `design-agent` and `eng-agent` are listed.
4. Ask a decision-shaped question:

```
Run a trio review: should we add automated invoice reminders?
```

To use it inside an existing project, copy `.claude/agents/`, `CLAUDE.md` and `context/` into that project (merge `CLAUDE.md` if you already have one).

## Other ways to use it

- One lens only: `Ask the design agent how a first-time user would experience this.`
- Interview prep: `Ask the trio for the riskiest Doubts and draft 5 interview questions.`
- Challenge a consensus: `Ask each agent to argue against the trio's conclusion.`
- After deciding: `Log this decision and update the CSD matrix.`

## Examples

See [`examples/`](examples/) for a filled-in context file and an illustrative review for a fictional product. The review is a hand-written illustration of the format, not real model output.

## Customize it

- Edit the prompts in `.claude/agents/` to match your product, tone and domain.
- Add a fourth agent (research, data, legal) only if it earns its place.
- Tighten the output formats if you want shorter reviews.
- Models are set to `sonnet` in each agent's frontmatter. Change them if you want a different cost/depth trade-off.

## Limitations

- Agents can only reason from the context you give them. Thin context gives generic advice.
- They tend to agree too readily. If all three agree instantly, ask them to argue against the consensus.
- They can't talk to your customers. Treat their output as hypotheses and test the important ones.
- They don't see your codebase unless you tell them where to look, so engineering estimates are rough.

## Project structure

```
.claude/agents/     the three agent definitions
CLAUDE.md           the review loop and shared rules
context/            product context, CSD matrix, decision log
examples/           a filled-in example (fictional product)
```

## Contributing

Issues and pull requests are welcome. Useful contributions: better agent prompts, new example reviews from real use, and prompts for other roles. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
