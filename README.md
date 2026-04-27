# counsel-plugin

The 5-Skeptic Council — adversarial decision review for Claude Code.

When you're about to make a meaningful commit (launch, kill, raise prices, hire, rewrite, partner, big architectural choice), `/counsel` convenes five independent skeptics that attack from different angles **in parallel**:

| Skeptic | Attack angle |
|---|---|
| Technical | Will it actually work? What breaks under load, edge cases, in 6 months? |
| Market | Who actually wants this? Where's the demand evidence? |
| Resource | Is the cost/time honest? What's the real opportunity cost? |
| Premise | Is the framing wrong? What unstated assumption, if false, kills this? |
| Execution | Can *this team, right now* pull this off? |

Then synthesizes: where they agree, where they disagree, the strongest attack (quoted verbatim), and the cheapest test.

Not a consensus engine — a disagreement-surfacing engine.

## Install

In Claude Code (CLI or Cowork):

```
/plugin marketplace add bsnow98-cmyk/counsel-plugin
/plugin install counsel@counsel-plugin
```

## Use

```
/counsel should I raise Pro from $6.99 to $9.99/mo?
/counsel rewrite the Celery worker in Go?
/counsel hire a second eng before Series A?
```

## Differs from related skills

- `/autoplan` reviews a plan file sequentially with consensus-driven decisions.
- `/plan-ceo-review` etc. are one-advisor-at-a-time deep dives.
- `/codex` is a single second opinion from another model.
- **`/counsel` is parallel, adversarial, and surfaces disagreement instead of resolving it.**

## License

MIT
