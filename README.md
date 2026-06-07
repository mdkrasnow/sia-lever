# SIA-Lever / SIA-Lever-120B

**Train the meta-agent to choose the right self-improvement lever — harness, weights, or both.**

> 🏆 **1st place** at the SIA Emergency Hackathon hosted by AGI House and Nebius.

A self-improving agent (SIA) gets better by choosing the right update more often. SIA-Lever turns that
choice into a **learned, trace-trained policy** instead of a frozen heuristic.

## Demo

https://github.com/mdkrasnow/sia-lever/raw/main/media/sia_lever_demo.mp4

<video src="https://github.com/mdkrasnow/sia-lever/raw/main/media/sia_lever_demo.mp4" controls width="100%"></video>

Local file: [`media/sia_lever_demo.mp4`](media/sia_lever_demo.mp4) · Transcript: [`media/demo_transcript.md`](media/demo_transcript.md)

---

## The idea (from the demo)

A SIA self-improves by editing its **harness (H)**, its **weights (W)**, or **both**. The open problem
is *attribution* — **which lever to pull** on a failed run. SIA-Lever makes a **meta-agent** make that
decision, trained on real traces:

1. The **task-specific agent** runs and, when it fails, emits a **detailed trace**.
2. We **collect failure traces**, find the **ideal repair action** (H / W / H_THEN_W / PROMOTE / KILL),
   and keep the best one as the **training label**.
3. Those `(trace → best repair)` pairs are the training data for the meta-agent: **supervised
   fine-tuning of GPT-OSS-120B** (+ LoRA rank 32).
4. The meta-agent learns *when to update the harness vs the weights* — instead of guessing.

Result: a more efficient task-specific agent, trained only on the **correct** traces the meta-agent
selects. The LoRA closes the gap via a **self-recursive loop** that trains the meta-agent and the
task-specific agent together.

## Testbed: group-theoretic symmetries

The task-specific agent runs a **new eval based on group-theoretic symmetries**: rotate a point in space
according to specific rules; succeed without cheating. Why this testbed:

- **Easily verifiable** — pass/fail is mechanical, no LLM judge.
- **Cheap positive + negative controls** — by construction, so any meta-agent gain is real, not leakage.
- **Much faster iteration than an LLM task** — run the task-specific agent many times to mass-produce
  traces for SFT.

(Per project rule: a treatment number is only trusted inside the band set by its positive/negative
controls.)

## Layout

- `sia_task/` — SIA-Lever as an official SIA custom task (public traces, private measured outcomes,
  `evaluate.py` exposing `evaluate(submission_path)->dict`).
- `gpt_oss/` — GPT-OSS-120B lever selector: data builders, base/adapter rollouts, LoRA SFT/DPO/GRPO,
  eval, serve. Shared scoring in `gpt_oss/lever_io.py`.
- `methods/` — oracle-sandwich rule, learned selector, lever-aware W+H policy.
- `baselines/` — vendored official SIA (`vendor/sia`, pinned), paper-style `plateau_then_w`, runners.
- `paper_benchmarks/lawbench/` — LawBench W lane (stretch); `trimul`/`denoising` feasibility notes.
- `scripts/` — CPU regression, smoke, LoRA launchers, `run_gpu_comparison.sh` (one-command).
- `documentation/` — `gpt_oss_pivot.md`, `positioning_next_layer.md`, `gpu_runbook.md`,
  `slides/` (pitch deck + notes), `reproduction_limits.md`, `adversarial_review.md`.

## Run

CPU fallback (no GPU/endpoint) — runs now:
```bash
bash scripts/run_cpu_regression.sh                 # Phases 0-3 + data pipeline + policy table
python3 gpt_oss/eval/compare_policies.py           # measured rule/fixed/paper-style policy comparison
python3 scripts/make_demo_report.py                # assemble results/DEMO_REPORT.md
```

GPU run (H200 + endpoint):
```bash
python3 gpt_oss/check_env.py && python3 gpt_oss/smoke_infer.py --model "$GPT_OSS_MODEL"
bash scripts/run_gpu_comparison.sh                 # env->cpu->data->base eval->SFT LoRA->adapter eval->compare
```
Full command list: `documentation/gpu_runbook.md`.

## Honest scope (read before quoting numbers)

- The **LoRA base-vs-LoRA number is pending**, not measured, when GPU/endpoint is blocked. Do not state
  "LoRA improves over base" as a finished result unless a matched run exists.
- On the held-out eval, the strongest baseline `plateau_then_w` already reaches **0 regret** at the same
  W-call count as the rule. The selector's edge is *nominal* lever-accuracy (1.00 vs 0.67), and that gap
  is **outcome-neutral**. The real claim is "names the minimal correct lever," not "lower regret."
- Lever attribution is **near-deterministic from the trace** (the trace prints the decisive booleans);
  a 3-line rule scores 9/9 on the private eval. The GPT-OSS lane tests JSON-format/parse robustness, not
  discovery of the attribution. Framed as a prototype, not a generalization benchmark.
- Public SIA = **harness loop only** (0 weight-update files at the pinned commit `99db0e87…`); the W
  lever and the learned selector are **ours**. See `documentation/reproduction_limits.md`.

## Further research

Apply SIA-Lever to **LawBench**, **GPU kernel optimization** (TriMul), and other real workloads beyond
the symmetry probe.
