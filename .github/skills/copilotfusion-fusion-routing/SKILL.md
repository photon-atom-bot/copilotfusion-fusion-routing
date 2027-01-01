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

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
