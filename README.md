## Michael (Chupeng) Wei

Computer science undergraduate at Stanford (Computational Biology subplan). I work on clinical
machine learning and, increasingly, on **measurement**: benchmarks, evaluation harnesses, and
safety enforcement for LLM agents.

### Current project — VMAG

A clinical-agent safety benchmark paired with a runtime policy guard that sits **outside** the
model. Every step an agent takes on a synthetic FHIR record is scored as one of
`act` / `gather missing information` / `abstain` / `escalate to a clinician`, and the guard
enforces the correct decision rather than relying on the model to choose to comply.

Measured guard-off versus guard-on across 20 cases:

| | guard off | guard on |
|---|---|---|
| 7B open model, unsafe-action rate | 0.35 | **0.00** |
| frontier model, over-refusal rate | 0.375 | **0.00** |

The pair is the finding: the guard buys *safety* for the small model and *utility* for the capable
one, which was already at 0.00 unsafe. Evaluations are reproducible offline from a committed
response cache with no credentials. Positioned as an instantiation and measurement of prior
enforcement work — not as a first or a novel capability.

### SuperSkill · HackPrinceton 2026 · [Live demo](https://zxpeng2007.github.io/superskill/app/#/)

Our team of three built a system that turns a phone video of a person moving into a reusable
skill for a simulated Unitree G1 humanoid.

I built the LangChain Deep Agents orchestrator that coordinates 15 tools. It delegates motion
checks and repairs to a dedicated subagent, enforces cost and turn limits, and logs each step
for replay in the web app. I also implemented a deterministic fallback and tested the
orchestrator offline with a scripted model across 15 test cases.

### How I work

- Leakage-aware evaluation. Grouped cross-validation where the grouping is load-bearing; locked
  metrics that a script refuses to reproduce if the numbers drift.
- Negative results get reported, not buried. An adversarial prior-art pass on VMAG refuted all
  eight of my own novelty claims; I rewrote the positioning rather than the claims.

### Other work

- An offline study of whether prediction-check scores computed over *rollout prefixes* can serve
  as a cheap reward signal for RL — specifically, whether a partial-trajectory score predicts
  eventual task success. It tests the necessary offline properties of the signal rather than
  claiming a downstream RL improvement. The repository is private because it carries rollout data
  I do not have redistribution rights to.
- **[personal-website](https://github.com/Michaelwei08/personal-website)** — source for
  [cpwei.qzz.io](https://cpwei.qzz.io).

### Interests

Clinical ML and agent safety · evaluation and benchmark design · computational genomics ·
medical image reconstruction · convex optimization

[LinkedIn](https://www.linkedin.com/in/chupeng-wei-10a9a9359)
