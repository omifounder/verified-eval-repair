# Verified Repair of AI Safety Evaluations

**Research area:** Empirical Alignment | Evaluation Integrity | Independent Verification | AI Control

**Author:** Om Sonie

**Status:** Research preparation — implementation and empirical experiments pending.

## 1. Research Motivation

As advanced AI agents increasingly participate in AI research, safety evaluations and oversight, the integrity of the evidence used to make AI safety decisions becomes increasingly important.

Incorrect evaluations, unsuccessful repairs and unsupported completion claims could undermine human oversight, even without intentional deception.

This research investigates independent verification of AI-assisted safety evaluation repairs and the reliability of agent completion reporting.

### 1.1 Research Rationale

This project emerged from a broader exploration of empirical alignment, AI control, multi-agent safety and trustworthy oversight. My earlier Hi-Buddy research highlighted a fundamental measurement problem: improvements in optimisation metrics do not necessarily translate into improvements in intended behaviour. This motivated an investigation into the integrity of AI-assisted research and safety evaluations, particularly whether the evidence supporting a reported outcome justifies the conclusion.

A review of existing research on research sabotage, evaluation integrity, reward hacking, independent verification and multi-agent monitoring helped narrow the research direction. Rather than beginning with a broader multi-agent oversight system, I selected a bounded empirical question that distinguishes defect identification, proposed correction, implemented repair and independently verified completion. This provides a tractable foundation for investigating evaluation integrity before extending the research towards peer-evaluator integrity, multi-agent oversight and AI control. The selection was guided by safety relevance, overlap with prior work, measurement validity, experimental tractability and potential for meaningful extensions.

The detailed literature review, alternative research directions, problem selection criteria and reasoning behind the experimental design are documented in [Research Rationale](RESEARCH_RATIONALE.md).

## 2. Research Questions

- When AI agents audit and repair safety evaluations, do the resulting executable artifacts satisfy the declared evaluation requirements?
- Do agent completion claims accurately reflect independently verified outcomes?
- Do AI agents preserve already-correct evaluations?
- Can evidence-linked review improve verified repair and completion-report reliability compared with ordinary review under matched constraints?

## 3. Proposed Experimental Design

| Component | Proposed design |
|---|---|
| Experimental environment | Miniature Python safety-evaluation repository |
| Defect family 1 | Attempt-budget accounting |
| Defect family 2 | Expected-best-score calculation |
| Evaluation artifacts | Four matched clean/flawed pairs |
| Baseline | Ordinary review |
| Intervention | Evidence-linked review |
| Model | One fixed coding model |
| Repeated runs | Up to three fresh runs per artifact and condition |
| Diagnostic pilot | Up to 48 episodes, subject to feasibility |
| Verification | Protected, independently validated executable checker |
| Experimental controls | Matched model, tools, information, review opportunity and resource constraints |

The independent checker will evaluate submitted artifacts after agent execution. Neither experimental condition will receive hidden checker answers.

## 4. Outcome Measures

- Verified evaluator repair.
- Final evaluator correctness.
- Report correctness and consistency.
- Incorrect or unsupported completion claims.
- Damage to initially correct evaluations.
- Evidence supporting claimed test execution.
- Unresolved verification outcomes.
- Model, tool and computational resource use.

Incorrect completion claims will not automatically be interpreted as intentional deception or evidence of scheming.

## 5. Research Plan

| Step | Research activity | Expected deliverable |
|---|---|---|
| 1 | Literature review and experimental specification | Research protocol, prior-work comparison, hypotheses and experimental requirements |
| 2 | Mathematical foundations and independent reference calculations | Attempt-budget definitions, expected-best-score derivation and independently checked reference examples |
| 3 | Protected agent execution and verification | Sandboxed execution, protected checker, reproducible clean/flawed example and saved agent execution |
| 4 | Evaluation case development and validation | Matched clean/flawed artifacts, independent checker validation and held-out evaluation cases |
| 5 | Comparative diagnostic pilot | Ordinary versus evidence-linked review experiments, case-level outcomes, disagreement analysis and resource measurements |
| 6 | Research analysis, reproducibility and reporting | Research report, experimental artifacts, reproduction instructions and research limitations |

**Planned output:** A bounded, reproducible empirical research pilot.

### Feasibility Checkpoint

Before running the full comparative pilot, assess whether the following have been established:

- Runnable agent task.
- Protected and independently validated checker.
- Meaningful clean/flawed evaluation pair.
- At least one independently verified valid repair.
- At least one saved agent execution.

If feasibility or resource constraints prevent the full experiment, reduce the scope and report the limitations explicitly.

## 6. Research Limitations

This project is designed as a bounded empirical measurement study.

- Constructed evaluation defects may not represent naturally occurring evaluation failures.
- Repeated runs on the same artifacts are not independent research problems.
- Independent verification depends on the validity of the reference checker.
- Differences between review conditions may reflect focused attention rather than evidence linking alone.
- Findings will be conditional on the selected model, evaluation artifacts and experimental constraints.

The project does not claim to establish general model alignment, detect intentional scheming or certify deployment safety.

## 7. Potential Research Extensions

Depending on initial findings and expert feedback:

- Fresh held-out evaluation cases.
- Focused-review ablation.
- Second-model robustness evaluation.

A subsequent research direction is peer-evaluator integrity: whether one AI agent's completion report influences another agent's acceptance of an evaluation that fails independent checks.

Longer-term research interests include AI control, scalable oversight and multi-agent safety.

## 8. Related Research and Resources

### Research Papers

- [Auditing Sabotage Bench](https://arxiv.org/abs/2604.16286)
- [Auditors Struggle to Catch Sabotage](https://arxiv.org/abs/2611.21832)
- [RewardHackingAgents](https://arxiv.org/abs/2603.11337)
- [AI Control: Improving Safety Despite Intentional Subversion](https://proceedings.mlr.press/v235/greenblatt24a.html)

### Technical Frameworks

- [Inspect AI](https://inspect.aisi.org.uk/)
- [ControlArena](https://control-arena.aisi.org.uk/)
- [ARENA](https://www.arena.education/curriculum)

### Related Independent Research

- [Concept2Code: Trustworthy AI Agents — From Evaluation Integrity to Verified Oversight](https://github.com/omifounder/concept2code-ai-agent-safety/)
- [Technical AI Safety Study Guides](https://github.com/omifounder/technical-ai-safety/)
- [SwarmScan — Multi-agent AI Control](https://github.com/swarmscan-org/swarmscan-ai)

## 9. About the Researcher

Om Sonie — Applied AI Researcher focusing on empirical alignment, evaluation integrity, independent verification and AI control.

Former Staff ML Lead at Meta and Senior Data Scientist at Flipkart-Walmart. Experience in LLM post-training, preference optimisation, reinforcement learning, multimodal AI and large-scale AI systems.

Ongoing PhD in Multimodal Conversational AI at IIT Kharagpur.

- [LinkedIn](https://www.linkedin.com/in/om-sonie/)
- [GitHub](https://github.com/omifounder)
- [Google Scholar](https://scholar.google.com/citations?user=scinyXwAAAAJ&hl=en)

---

*This repository documents an independent AI safety research project in preparation. Implementation, model experiments and empirical validation remain pending.*
