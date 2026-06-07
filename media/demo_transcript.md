# SIA-Lever Demo — Transcript

Auto-transcribed (ElevenLabs STT) from `media/sia_lever_demo.mp4`. Lightly cleaned; speech-to-text artifacts remain.

---

...better by choosing the right update more often. In the SIA-based model, we're trying to choose whether to update the **harness**, the **weights**, or **both** — and the **meta-agent** makes that decision. We could then have a more efficient task-specific agent that is better trained, trained only using the correct traces.

The task-specific agent performs, then creates traces when it fails. The meta-agent takes those and learns from them — whether the meta-agent is acting properly or just randomly guessing.

The task-specific agent I chose here is a **new evaluation based on group-theoretic symmetries**. Without getting into the weeds: you can rotate a point in space according to specific rules, and without cheating, if you do that you've succeeded at the task. This makes it easy to produce **negative controls and positive controls**, create very detailed traces, run the task-specific agent many times to reduce/produce traces, then format it so we can do **supervised fine-tuning on GPT-OSS-120B**, which is the trained meta-agent.

So: collect the failure traces, find the ideal repair action, find the best one, and use that as the training data for the meta-agent — so the meta-agent can actually learn when to update the harness or the weights.

[It would] be concerning, because it's an LLM and we'd assume it would provide much higher results. However, this is a difficult task — it's tricky to decide whether to update the harness or the weights, and how to discern between the two. That's why we need the **LoRA**. The LoRA was able to [improve results] by creating a **self-recursive loop** that trains the meta-agent as well as the task-specific agent.

The idea, for further research...
