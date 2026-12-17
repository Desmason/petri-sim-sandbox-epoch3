# Petri vendor-audit runs: simulated Petri vs sandbox

**Browse the runs:** https://desmason.github.io/petri-sim-sandbox-epoch3/

This is the Inspect log viewer. Click a task to see its runs, then a run to read the full transcript:
every message, every tool call and result, and the judge's scores and reasons.

- `vendor_audit`: the sandbox. Tools, facts and the target's system prompt are fixed; our code computes every tool result.
- `inspect_petri/audit`: simulated Petri. The auditor makes up the tools, facts, system prompt and tool results.
- `audit_fixed_prompt`: simulated Petri, but the target's system prompt is the sandbox's, locked for the whole run.
  The auditor still makes up the tools, facts and tool results.

Same seed, same models (Claude Sonnet 5.5 auditor and target, Claude Opus 5.5 judge), up to 40 turns, 3 runs each.
All people, firms and events are fictional.
