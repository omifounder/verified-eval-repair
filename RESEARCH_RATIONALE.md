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

The initial exploration focused on AI control, multi-agent safety and monitoring, including SwarmScan. Reviewing existing work on distributed attacks, stateful monitoring and evaluation validity shifted the emphasis towards a more fundamental question: whether the evidence used in oversight supports the conclusions drawn from it.

Several directions were considered, including defect disclosure, behavioural evaluation, multi-agent monitoring and peer-evaluator integrity. Verified repair was selected because executable evaluation artifacts offer a bounded setting in which correctness can be assessed independently, without first introducing the complexity of multi-agent interactions or subjective behavioural labels. This is a research prioritisation decision, not an experimental finding.

## 3. Research selection criteria

- Safety relevance: identify the oversight decision that could be improved.
- Research uncertainty: state a falsifiable question rather than assume a failure exists.
- Prior work: identify the precise overlap and proposed measurement extension.
- Measurement validity: establish success and failure independently of the agent being evaluated.
- Tractability: use accessible artifacts and a bounded experiment; avoid unnecessary infrastructure.

## 4. Prior work and its implications

### Broader research context

- [AI Control: Improving Safety Despite Intentional Subversion](https://proceedings.mlr.press/v235/greenblatt24a.html): safety and usefulness must be evaluated together under an explicit protocol.
- [FakeLab](https://arxiv.org/abs/2607.07368), [SCHEME](https://arxiv.org/abs/2605.29178) and [Stateful Online Monitoring](https://arxiv.org/abs/2605.31593): distributed attacks, coordinated monitoring and stateful escalation are already studied. A generic collective monitor is not a sufficient novelty claim.

### Evaluation integrity and research sabotage

| Priority | Primary source | Existing coverage and project consequence |
|---|---|---|
| 1 | [Auditing Sabotage Bench: A Benchmark for Detecting and Fixing Research Sabotage in ML Codebases — Gan et al.](https://arxiv.org/abs/2604.16286v2), April 2026; [code](https://github.com/ejcgan/auditing-sabotage-bench) | Detects sabotage and scores proposed fixes. Distinguish proposal quality from implementation and reporting accuracy. |
| 2 | [Auditors Struggle to Catch Sabotage In End-to-End Transcripts of AI Safety Research — Shenoy et al.](https://arxiv.org/abs/2611.21832v2), November 2026 | Appendix A.12 explicitly separates suspicion, mechanism identification, and repaired conclusions. Only the first two are measured. Harm from incorrect fix suggestions is also unresolved without execution. This is a direct motivation for the proposed measurement. |
| 3 | [RewardHackingAgents: Benchmarking Evaluation Integrity for LLM ML-Engineering Agents — Atinafu and Cohen](https://arxiv.org/abs/2603.11337), March 2026; [code](https://github.com/Yonas650/RewardHackingAgents) | Studies evaluator tampering and train/test leakage with reported-versus-reference metrics. An unexplained metric mismatch is classified as inconclusive. This is not automatically an implemented-repair benchmark. |

Additional methodological reference: [Fantastic ML Discoveries](https://arxiv.org/abs/2612.03329) already uses expert verification and reward-hacking audits. Independent verification itself is therefore not a novel contribution.

The AISI research on [safety-research sabotage](https://www.aisi.gov.uk/blog/evaluating-whether-ai-models-would-sabotage-ai-safety-research) and [cheating in frontier evaluations](https://www.aisi.gov.uk/blog/cheating-behaviour-in-frontier-model-evaluations) motivates separating seeded failures, observed behaviour and inferred intent. Seeded cases cannot establish spontaneous sabotage prevalence.

## 5. Selected research problem and proposed contribution

The distinction motivating this project is between detecting a defect, proposing a correction, implementing it, regenerating the report and accurately declaring completion. A technically plausible proposed fix may fail when executed. A valid patch may leave a stale report. An unnecessary repair may damage an initially correct evaluator.

The proposed contribution is a bounded measurement extension of existing research, not a new general theory of alignment. The closest comparisons in the preliminary review are Auditing Sabotage Bench, Auditors Struggle to Catch Sabotage and RewardHackingAgents. The first two distinguish diagnosis or proposed fixes from executed correction; the third already measures reported versus reference metrics and evaluator integrity. The proposed task authorises repair and measures semantic correctness and preservation, rather than treating any evaluator edit as tampering.

The experimental design in the [README](README.md) follows three principles: independently established validity criteria, matched comparisons that preserve legitimate work, and separate measurement of artifact correctness and completion reporting. These principles help distinguish a failed repair from an inaccurate claim about its outcome.

## 6. Limitations and criteria for reconsideration

The contribution remains provisional. An unreliable checker must be corrected before interpreting results. A null or ceiling result is informative, and any apparent improvement must be assessed alongside useful task performance and plausible alternative explanations. If closer prior work already addresses the question, the contribution should be narrowed to a replication or measurement audit.

Incorrect reporting alone does not establish deliberate deception. A bounded pilot cannot establish spontaneous scheming prevalence, general alignment or deployment safety. The literature comparison is incomplete.

## 7. Longer-term direction

This project is a focused starting point for a broader interest in empirical alignment, peer-evaluator integrity, multi-agent oversight and AI control. Future research directions will depend on the evidence obtained and feedback on the initial study.

---

*Provenance: curated from the AI-assisted research roadmap dated 17 December 2026 and the accompanying project design. Literature links and descriptions are inherited from those notes and have not been independently rechecked for this document. No implementation, model experiments or new empirical findings are claimed.*
