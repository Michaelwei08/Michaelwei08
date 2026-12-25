## Chupeng (Michael) Wei

I'm a computer science undergraduate at Stanford specializing in AI. I build agents and
robotics tools, then test where they fail. A question I keep coming back to is **what
actually made the system succeed?**

[Website](https://cpwei.qzz.io/) · [LinkedIn](https://www.linkedin.com/in/chupeng-wei-10a9a9359)

### Robotics

**SuperSkill** · HackPrinceton 2026 · [Live demo](https://zxpeng2007.github.io/superskill/app/#/)

Our team of three turned a phone video of a human demonstration into a reusable skill for a
simulated Unitree G1 humanoid. I built the LangChain Deep Agents orchestrator that coordinates
**15 tools**, delegates motion checks and repairs, and records each step for replay. I added
cost and turn limits and a deterministic fallback, then ran 15 offline tests with a scripted model.

**Robot Recovery Audit** · LIBERO-90 · [Live Demo](https://cpwei.qzz.io/robot-recovery)

When a robot starts to fail, is there still time to recover? I replayed **3,120 simulation
branches** across 10 tasks. In a 276-trial confirmation run, maintaining contact rescued
four trials but lost three others, moving successes from **198 to 199**. Across all the
alternatives I tested at that decision point, only **7 of 78 failures** were recoverable.

### Agent safety

**[VMAG](https://github.com/Michaelwei08/medical-agent-safety)** · [Try the clinical sandbox](https://cpwei.qzz.io/clinical-agent) · [Browser implementation](https://github.com/Michaelwei08/agent-medicine)

I built a benchmark for agents working with synthetic health records. A random agent and a
frontier model scored identically with the guard enabled. The guard replaced their decisions,
so those scores measured enforcement. I ported the evaluator to the browser and verified that
it matched the Python implementation on **112 of 112 episodes**.

**Countersign** · Cal Hacks 13.0 · Hyphenate track prize

I built the vendor, invoice, bank account, and lookalike domain checks for our team's payment
agent. In 39 simulated scenarios, the system **blocked all 26 scams** and correctly paid or
escalated **all 13 legitimate requests**.

### Machine learning evaluation

**[Raman Split Audit](https://github.com/Michaelwei08/raman-split-audit)** · Spectroscopy

I audited 93 public datasets. Of the 50 that loaded, only **7** included usable group IDs
and at least two groups per class. On one dataset, keeping each Raman map in a single fold
lowered balanced accuracy **from 83–87% to 76–80%** with the same model and data.

**MOPA** · Video popularity prediction · Co-first author

I combined ordinal prediction with pairwise preference training to rank short videos.
On 399 validation videos, our model raised **Recall@5% from 22% to 38%** and reduced
normalized mean squared error **from 0.6691 to 0.4989** against the strongest baseline
for each metric.
