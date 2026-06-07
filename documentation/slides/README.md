# SIA Lever Presentation

`sia_lever_presentation.pptx` — "Optimizing SIA" (Matt Krasnow). Research-track + framework-optimization deck.

## One takeaway

**SIA can be improved by training the meta agent.**

SIA (Self-Improving Agent) self-improves by editing its **harness (H)** and/or its **weights (W)**.
The open problem is *attribution*: which lever to pull on a failed run. The deck's thesis — turn the
meta agent's frozen H/W choice into a **learned policy trained on real traces**.

## Slide flow

1. **Title** — Optimizing SIA; research track + framework optimization.
2. **Takeaway** — SIA improves by training the meta agent.
3. **SIA Base** — baseline self-improvement loop.
4. **SIA Lever** — *what*: train the META AGENT from traces (failed-run trace → lever decision).
5. **New eval: group-theoretic symmetries** — verifiable, much faster iteration than an LLM task.
6. **SIA Lever applied to symmetries** — lever policy on the symmetry testbed.
7. **(visual)**
8. **Results.**
9. **Implications** — SIA can be improved by training the meta agent.
10. **Further research** — apply SIA-Lever to LawBench, GPU kernel optimization, etc.

## Why this matters

- **Attribution is the unsolved SIA problem.** SIA already proved H+W beats H-only; it does not solve
  *which* lever to pull. SIA-Lever makes lever selection a learned, measured policy instead of a
  frozen heuristic — directly on the paper's stated future-work direction.
- **Group-theoretic symmetries = a fast, verifiable testbed.** Symmetry tasks are cheaply checkable
  and iterate far faster than full LLM evals, so the meta-agent training loop can be validated
  without paying LLM-task cost per iteration.
- **Generalizes beyond the toy.** Same lever-policy machinery targets LawBench (W lane) and GPU
  kernel optimization (TriMul) — real workloads, not just the symmetry probe.

See repo root `README.md` for the GPT-OSS-120B selector pivot, honest-scope caveats, and run commands.
