---
name: copilotfusion-fusion-routing
description: Guide processing-path selection for requests and intermediate results with an explicit routing rationale. Use when reviewing or changing request routing or intermediate-result routing for Fusion Routing work.
---

# Copilotfusion Fusion Routing

## Fusion Routing

- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/03_FusionRouting` before describing implementation behavior.
- For a routing question, identify the input, intent, constraints, candidate path, and evidence for the selected path.
- Make routing rationale explicit; call out ambiguity and trade-offs instead of inventing a routing rule.
- Keep changes scoped to routing and identify dependencies on adjacent processors rather than redesigning them.
- Prefer safe static checks and report what was verified and what remains uncertain.

Upstream reference module: `.copilotfusion/src/03_FusionRouting`. Inspect its current contents when that source is available; this skill does not establish implementation details.
