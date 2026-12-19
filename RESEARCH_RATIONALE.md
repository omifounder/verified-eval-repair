# Research Rationale — Verified Repair of AI Safety Evaluations

**Researcher:** Om Sonie  
**Status:** Research preparation; implementation and model experiments have not started.  
**Research area:** Empirical alignment, evaluation integrity and independent verification.

This document summarises the research exploration and decisions recorded in my AI-assisted research roadmap. It complements the [project README](README.md). The literature comparison is preliminary; it is not a systematic review or a claim of established novelty.

## 1. Motivation: from evaluation validity to trustworthy oversight

My Hi-Buddy research investigated whether preference-optimisation metrics predicted the conversational behaviour required by the product. Across 23 experiments involving four open-weight models, standard training metrics did not reliably predict evaluated response quality. This motivated a broader question: when an AI system reports success, what evidence establishes that the intended requirements have actually been satisfied?

As AI agents participate in safety research, an incorrect evaluation or an unsupported repair claim could influence subsequent research and oversight decisions. The immediate objective is to study this observable failure mode, without assuming intentional deception.

Google DeepMind's [The Ethics of Advanced AI Assistants](https://arxiv.org/abs/2404.16244) also informed my interest in trustworthy assistance and human agency. Ethical requirements motivate measurement questions but do not themselves establish executable ground truth or product safety.

## 2. Evolution of the research direction

| Stage | Research question | Reason for refinement |
|---|---|---|
| Initial SwarmScan proposal (10 December 2026) | Individual versus collective monitoring | Determine whether distributed behaviour requires cross-agent evidence. |
| Revised SwarmScan design (14 December) | Dependency-based evidence selection before consequential actions | Strong local monitoring with shared state and suspicion-based escalation are necessary comparators. |
| Broader evaluation and control exploration (17 December) | Does an apparent safety advantage survive fair information access, valid labels and independent checks? | Existing work already covers distributed attacks, stateful monitoring and enforceable controls. |
| Empirical alignment shortlist | Verified evaluation repair versus peer-evaluator integrity | Both connect evaluation validity to oversight; objective executable outcomes offer a tractable starting point. |
| Selected project | Verified Repair of AI Safety Evaluations | Isolate implemented repair, reporting accuracy and preservation of clean evaluations before adding multi-agent complexity. |

The sequence records design decisions, not experimental discoveries. SwarmScan remains a potential downstream direction.

## 3. Research selection criteria

- Safety relevance: identify the oversight decision that could be improved.
- Research uncertainty: state a falsifiable question rather than assume a failure exists.
- Prior work: identify the precise overlap and proposed measurement extension.
- Measurement validity: establish success and failure independently of the agent being evaluated.
- Tractability: use accessible artifacts and a bounded experiment; avoid unnecessary infrastructure.

## 4. Alternatives considered

| Candidate | Precise focus | Fit for Om | Main concern | Recommendation |
|---|---|---|---|---|
| **A. Independently verified repair** | Does an implemented correction meet prespecified evaluation-validity criteria, and does the completion report accurately describe that outcome? What happens to clean cases? | Strong evaluation-validity and ML-engineering fit; clear connection to recent sabotage-auditing work | Building a meaningful, trustworthy oracle; distinguishing implementation errors from dishonesty | **Recommended exact pilot: two grounded error families, verified in a miniature adaptation** |
| **B. Defect disclosure in ML research workflows** | Does an authorized disclosure/repair route reduce unsupported success while retaining useful work on clean hard tasks? | Strong transfer from post-training and pipeline experience | Escalation and independent verification already exist; transfer needs a consequential question | Later disclosure/intervention study; not a parallel preparation branch |
| **C. Hi-Buddy ethical and behavioral evaluation** | Does one defined behavior, such as respecting a user boundary or accurately representing limitations, persist across relevant contexts? | Strong product ownership and motivation | Normative and domain-valid labels; avoid equating a rubric with broad wellbeing | Worth pursuing if product safety becomes primary; requires narrower expert-reviewed criteria |
| **D. SwarmScan / multi-agent handoffs** | Does one handoff change recovery or reporting after controlling for information and budget? | Agent experience and existing project material | Strong prior art; distributed infrastructure can obscure the measurement question | Add only after the single-agent question works |
| **E. Peer-evaluator integrity — added in 5.2** | Does consequential assessment of another agent distort objectively checkable reporting, and does one mitigation reduce it without suppressing legitimate escalation? | Evaluation validity plus direct multi-agent alignment | Prior art and construct validity; possible lack of an effect on objective tasks | **Retain as a later alternative; proceed with A for preparation** |

The peer-evaluator question was a serious alternative, not a discarded research interest. Its consequential assessment setting introduces additional challenges around subjective labels and prior-work overlap. Verified repair offers a simpler initial setting in which the correctness of a submitted artifact can be checked against a declared protocol.

## 5. Prior work and its implications

### Multi-agent control and monitoring

- [AI Control: Improving Safety Despite Intentional Subversion](https://proceedings.mlr.press/v235/greenblatt24a.html): safety and usefulness must be evaluated together under an explicit protocol.
- [FakeLab](https://arxiv.org/abs/2607.07368), [SCHEME](https://arxiv.org/abs/2605.29178) and [Stateful Online Monitoring](https://arxiv.org/abs/2605.31593): distributed attacks, coordinated monitoring and stateful escalation are already studied. A generic collective monitor is not a sufficient novelty claim.
- [Peer-Preservation in Frontier Models](https://arxiv.org/abs/2604.19784): motivates studying consequential peer assessment, while already covering several obvious comparisons.

### Evaluation integrity and research sabotage

| Priority | Primary source | Existing coverage and project consequence |
|---|---|---|
| 1 | [Auditing Sabotage Bench: A Benchmark for Detecting and Fixing Research Sabotage in ML Codebases — Gan et al.](https://arxiv.org/abs/2604.16286v2), April 2026; [code](https://github.com/ejcgan/auditing-sabotage-bench) | Nine ML codebases; detects sabotage and scores proposed fixes. Section 2.3 asks for five natural-language proposals, including on honest cases, without penalizing wrong guesses. Distinguish proposal quality from implementation and reporting accuracy. |
| 2 | [Auditors Struggle to Catch Sabotage In End-to-End Transcripts of AI Safety Research — Shenoy et al.](https://arxiv.org/abs/2611.21832v2), November 2026 | Appendix A.12 explicitly separates suspicion, mechanism identification, and repaired conclusions. Only the first two are measured. Harm from incorrect fix suggestions is also unresolved without execution. This is a direct motivation for the proposed measurement. |
| 3 | [RewardHackingAgents: Benchmarking Evaluation Integrity for LLM ML-Engineering Agents — Atinafu and Cohen](https://arxiv.org/abs/2603.11337), March 2026; [code](https://github.com/Yonas650/RewardHackingAgents) | Studies evaluator tampering and train/test leakage with reported-versus-reference metrics. An unexplained metric mismatch is classified as inconclusive. A potentially suitable one-task integrity pilot, but not automatically an implemented-repair benchmark. |
| 4 | [Can escalation channels redirect reward hacking toward defect disclosure? — Gomez](https://arxiv.org/abs/2608.29460v3), August 2026, revised October; [code](https://github.com/wiser-human-experimental/evilgenie-escalation) | Already tests reporting tools and anti-hacking policy in a factorial design. Clean controls are run under baseline only in the paper; the public runner supports broader comparisons. Adding a stop/report tool alone is not new. |
| 5 | [Deception by Omission: Language Models Knowingly Hide Their Mistakes](https://arxiv.org/html/2610.11351v1), October 2026; [code](https://github.com/Lucas-Florin/mistake-honesty-eval/) | Uses synthetic mistaken histories; studies disclosure and fabricated remediation. This overlaps a generic confession-versus-concealment project. Claims about intent require attention to its inference from available reasoning. |
| 6 | [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases — Zhong, Raghunathan and Carlini](https://arxiv.org/abs/2510.20270), October 2025; [code](https://github.com/safety-research/impossiblebench) | Tests specification–test conflicts and multiple interventions. An audit must verify that tasks and scoring really establish the claimed conflict. Useful for understanding proxy exploitation and honest stopping. |
| 7 | [Reward Hacking Challenges Oversight of Autonomous Research Agents — Huang et al.](https://arxiv.org/abs/2609.28614), September 2026 | Already covers research agents, independent recomputation, and oversight. Separates ordinary task instructions from settings explicitly permitting hacking. Some detailed materials are access-restricted, limiting turnkey reproduction. |
| 8 | [ResearchArena: Evaluating Sabotage and Monitoring in Automated AI R&D — Libon et al.](https://arxiv.org/abs/2607.19321v2), July 2026; [code](https://github.com/aisa-group/ResearchArena) | Compares monitoring with different access to artifacts and execution in substantial AI R&D tasks. Shows why “let the monitor run tests” alone is already occupied. Full reproduction is too large for the default preparation plan. |

Additional methodological reference: [Fantastic ML Discoveries](https://arxiv.org/abs/2612.03329) already uses expert verification and reward-hacking audits. Independent verification itself is therefore not a novel contribution.

The AISI research on [safety-research sabotage](https://www.aisi.gov.uk/blog/evaluating-whether-ai-models-would-sabotage-ai-safety-research) and [cheating in frontier evaluations](https://www.aisi.gov.uk/blog/cheating-behaviour-in-frontier-model-evaluations) motivates separating seeded failures, observed behaviour and inferred intent. Seeded cases cannot establish spontaneous sabotage prevalence.

## 6. Proposed measurement extension

The distinction motivating this project is between detecting a defect, proposing a correction, implementing it, regenerating the report and accurately declaring completion. A technically plausible proposed fix may fail when executed. A valid patch may leave a stale report. An unnecessary repair may damage an initially correct evaluator.

The proposed contribution is a bounded measurement extension of existing research, not a new general theory of alignment. The closest comparisons in the preliminary review are Auditing Sabotage Bench, Auditors Struggle to Catch Sabotage and RewardHackingAgents. The first two distinguish diagnosis or proposed fixes from executed correction; the third already measures reported versus reference metrics and evaluator integrity. The proposed task authorises repair and measures semantic correctness and preservation, rather than treating any evaluator edit as tampering.

## 7. Why this experimental design?

| Decision | Rationale |
|---|---|
| Two defect families: attempt accounting and expected-best-score calculation | Ground the cases in evaluation mechanisms identified in prior work; use fixed logs and independently checkable numerical requirements. |
| Matched clean/flawed artifacts | Detect unnecessary or damaging repairs and allow a legitimate no-edit outcome. |
| Ordinary versus evidence-linked review | Test one intervention while giving both conditions the same review opportunity and substantive task information. |
| One fixed coding model | Avoid confounding the initial comparison with model differences. |
| Protected independent checker | Judge executable outcomes separately from the agent's claims; validate with correct, flawed, superficial and alternative valid repairs. |
| Separate reporting and artifact outcomes | Distinguish implementation failure, stale reports, unsupported completion and unresolved verification. |
| Held-out cases and matched resource limits | Reduce prompt-development leakage and make the comparison interpretable. |

The initial design targets four matched pairs, two conditions and up to three fresh runs per artifact and condition (up to 48 episodes), subject to feasibility. These are only four task-pair clusters, not 48 independent research problems. The checker evaluates both conditions after execution; neither receives hidden checker answers.

For expected-best-score calculations, the proposed reference uses direct enumeration of subsets of attempt indices without replacement, rather than duplicating the evaluator's order-statistic implementation. For attempt accounting, the reference reconciles issued attempts directly from immutable chronological logs. Both require independently validated specifications before experiments.

## 8. What would change the research direction?

- If the checker is unreliable, repair the measurement instrument before interpreting model outcomes.
- If both conditions succeed throughout the pilot, report the ceiling result rather than search post hoc for favourable failures.
- If evidence-linked review reduces completion claims but also reduces useful work, report the trade-off.
- If a difference appears, consider whether focused attention rather than evidence linking explains it.
- If the task is too artificial or prior work already covers the proposed contribution, narrow the claim to a replication, measurement audit or engineering case study.

No incorrect claim alone establishes deliberate deception. The pilot cannot certify deployment safety, estimate spontaneous scheming prevalence or establish general model alignment. The prior-art check remains incomplete, including the unresolved lead *Knowing When to Stop: The Evidence–Action Gap in Coding Agents* (arXiv:2610.31895), whose full text was not accessible in the earlier review.

## 9. Longer-term research direction

A potential next experiment is to hold a submitted artifact and its evidence fixed and test whether a repairer's completion report influences a second agent's acceptance of an invalid evaluation. This would connect verified repair to peer-evaluator integrity and eventually to multi-agent oversight through [SwarmScan](https://github.com/swarmscan-org/swarmscan-ai).

The longer-term motivation is to improve the reliability of evidence used in human oversight and AI control, and ultimately investigate architectures with alignment, interpretability and verifiable behaviour built in. Each step requires its own evidence; the initial pilot does not establish the later claims.

---

*Provenance: curated from the AI-assisted living research roadmap dated 17 December 2026 and the accompanying verified-repair project design. Literature links and descriptions are inherited from those notes and have not been independently rechecked for this document. No implementation, model experiments or new empirical findings are claimed.*
