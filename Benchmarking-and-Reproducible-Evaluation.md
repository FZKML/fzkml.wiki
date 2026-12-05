# Benchmarking and Reproducible Evaluation

> **Scope:** An evaluation framework proposed for FZKML research and engineering. No measurements on this page are claimed as FZKML results. Numerical examples are hypothetical. Research references were checked on 6 December 2026.

A useful FZKML benchmark answers three connected questions: does the model solve its learning task; does the implementation enforce its stated computation and privacy properties; and can the entire distributed system finish within a practical resource budget? Reporting only proof verification time leaves most of the system unmeasured.

FedScale explicitly studies federated model and system performance under realistic datasets and execution conditions. LEAF supplies federated tasks and partitions that make client heterogeneity visible. Their lesson for a proposed FZKML evaluation is to measure the learning process and execution environment together. [1,2](#references)

## 1. Write the claim before choosing the benchmark

Begin every experiment with a falsifiable statement. Examples include:

- Under a fixed client population and participation policy, validating clipped updates changes time to a predefined accuracy target by a measured amount.
- The integer reference model and proved computation agree exactly for all supported test vectors, including negative values and range boundaries.
- An update cannot be included when its proof belongs to a different round, model, or commitment.
- The complete privacy mechanism achieves a stated accounting bound under a specified adjacency relation and sampling model.

Do not combine these into “the system is secure and fast.” Each claim needs different evidence. A performance experiment does not prove soundness; passing attack tests does not establish differential privacy; high accuracy does not establish honest data provenance.

The following sections are proposed experiment designs. They are not summaries of measured performance in the cited literature.

## 2. Use an honest baseline ladder

| Configuration | Question it helps answer | Interpretation limit |
|---|---|---|
| Local-only learning | What utility exists without collaboration? | Different data access and objective |
| Centralized training, where data use is authorized | What reference utility can pooled training reach? | Different trust and deployment model |
| Floating-point federated training | What cost comes from federation and participation? | Individual updates may be exposed |
| Integer or quantized federated training | What changes because of numerical representation? | No cryptographic verification yet |
| Same training plus secure aggregation | What is the aggregation privacy overhead? | Aggregate outputs can still reveal information |
| Same protocol plus update-validation proofs | What does enforcing this precise predicate cost? | Bound checks are not full training proofs |
| Same protocol plus specified differential privacy | What privacy–utility–cost tradeoff results? | Guarantees depend on mechanism and accounting assumptions |

For each adjacent comparison, hold the data split, model, cohort schedule, learning rate, local steps, and stopping rule constant where meaningful. If a component forces a change, publish it as part of the result. A faster system with a weaker predicate, different cohort size, or lower numerical precision is a different configuration, not an unconditional speedup.

FedAvg is a useful algorithmic reference for iterative model averaging; it is not a complete privacy mechanism. [3](#references)

## 3. Separate the workload dimensions

Record the number of clients eligible, selected, admitted, and included. These populations can differ. Describe client example counts, class imbalance, feature distribution, temporal drift, and train–validation–test partitioning. Avoid splitting records from the same person or institution across evaluation boundaries when doing so invalidates the intended generalization claim.

Use both controlled synthetic partitions and suitable real federated partitions. Synthetic IID data isolates implementation effects; non-IID data exposes statistical heterogeneity; real partitions reveal structure that a single synthetic distribution may omit. Preserve dataset licenses and access conditions.

Vary model size, update dimension, local step count, proof predicate, bit width, cohort size, dropout rate, bandwidth, latency, and participant compute capacity. Do not change all of them simultaneously. Prefer a small, interpretable matrix followed by a few realistic combined scenarios.

Distinguish simulation from deployment. Ten thousand virtual clients on one server can test scheduling logic, but it does not demonstrate ten thousand independent networked devices or their collective memory and energy use.

## 4. Measure the complete critical path

Instrument these stages separately: model download; local preprocessing and training; quantization and witness preparation; proving; upload; verifier queue; verification; secure-aggregation exchanges; aggregation; evaluation; and artifact publication. Record setup or compilation separately from reusable steady-state work.

For a simplified synchronous design in which accepted clients work concurrently and finalization starts after all required contributions are ready,

$$
T_{\mathrm{round}} \approx T_{\mathrm{admission}}
+\max_{i\in S}\bigl(T_{\mathrm{download},i}+T_{\mathrm{train},i}
+T_{\mathrm{witness},i}+T_{\mathrm{prove},i}+T_{\mathrm{upload},i}\bigr)
+T_{\mathrm{remaining\ finalization}}.
$$

This is an accounting model, not a universal latency equation. Verification may overlap arrivals; secure aggregation may have multiple barriers; shared accelerators introduce queues. Use timestamped traces to identify the actual critical path rather than summing overlapping intervals.

Report wall-clock latency alongside total client and server compute. One hundred concurrent clients can finish quickly while consuming much more aggregate compute than a smaller cohort. Include median and tail latency, peak resident memory, accelerator memory, proof and key sizes, transmitted bytes, failures, retries, and energy where directly measured. Do not infer energy from runtime alone.

For hypothetical illustration, if proving takes 12 seconds and verification 0.02 seconds, quoting only 0.02 seconds conceals the dominant cost. These figures are explanatory placeholders, not measurements of any implementation.

## 5. Measure progress toward a useful model

Report accuracy or a task-appropriate metric against wall-clock time, number of rounds, and communication volume. State the target in advance, and show runs that never reached it. Include calibration, error by relevant subgroup, and client-level distributions when these are relevant and can be reported safely.

Oort studies participant selection in terms of time to accuracy, showing why the choice of clients connects statistical usefulness and execution speed. [4](#references) For FZKML, a proposed extension is to include proof cost in this analysis: always favoring fast provers may systematically exclude low-resource participants. Publish participation coverage and utility by client group alongside aggregate speed.

Use several independent runs where stochastic variation matters. Report the number of runs, variability, stopping conditions, and excluded failures. Pair schedules and seeds between comparisons when practical. Never present the fastest successful run as the expected deployment experience.

## 6. Separate numerical error from proof correctness

Compare three objects: the original floating-point model, an explicit integer reference implementation, and the computation accepted by the proof verifier. The integer reference and proved computation should agree under the declared semantics; the floating-point model may differ because of quantization, approximations, and rounding.

Measure prediction disagreement, maximum and average output error, task utility, and overflow or clipping incidence. Cover negative values, zero denominators, boundary values, unsupported operations, malformed tensors, and largest supported dimensions. A circuit that faithfully proves a poor approximation is computationally correct but may be unsuitable for the task.

See [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) for the underlying arithmetic contract.

## 7. Evaluate privacy and robustness without overstating evidence

For differential privacy, publish the protected unit, adjacency relation, clipping policy, sampling assumptions, noise multiplier, number of compositions, accountant implementation and version, and the resulting $(\varepsilon,\delta)$ values. Rényi differential privacy provides a framework for composition analysis; selecting a valid accountant still requires matching its assumptions to the actual mechanism. [5](#references)

Attack experiments can identify failures but cannot establish the mathematical guarantee. Membership-inference or reconstruction success should be reported with the attacker's access, auxiliary information, and baseline. A failed attack means only that this attack failed under these conditions.

For robustness, measure the effect of targeted and untargeted malicious contributions within the accepted constraints. RoFL studies why restricting update norms can mitigate classes of attacks while robustness remains more complicated than enforcing one bound. [6](#references) A norm-valid update can still be malicious. Proof verification rate and poisoning resistance therefore need separate results.

## 8. Proposed failure-injection and CI matrix

These are suggested gates for future implementation, not descriptions of existing CI.

| Test family | Injected condition | Required evidence |
|---|---|---|
| Binding | Valid proof paired with another update or model | Rejection before inclusion |
| Freshness | Replay across round, attempt, or federation | Rejection; no additional weight |
| Idempotency | Duplicate delivery after a timeout | Exactly one admission outcome |
| Numerical semantics | Overflow, noncanonical encoding, boundary inputs | Deterministic specified handling |
| Protocol liveness | Dropout before and after each protocol phase | Documented recovery or safe abort |
| Privacy threshold | Insufficient participants or disallowed recovery request | No forbidden unmasking or fallback |
| Availability | Invalid-proof flood or oversized message | Bounded resources and useful error reporting |
| Release integrity | Model artifact differs from verified digest | Release rejected |

Fast pull-request checks can cover deterministic vectors, malformed inputs, binding, and state transitions. A scheduled suite can run end-to-end rounds and heterogeneous-client scenarios. Expensive benchmark runs should be triggered when they resolve a concrete performance risk, with a stable environment and comparison protocol.

## 9. Publish a reproducibility packet

Include the source revision, dependency locks, build instructions, hardware and operating-system details, circuit and key identifiers, dataset and partition manifests, full configuration, nonsecret experiment seeds, raw timing summaries, and analysis scripts. Explain nondeterminism and inaccessible data. Publish enough evidence to reproduce the claim without exposing private records, cryptographic secrets, or production privacy-noise seeds.

Pineau and colleagues describe reproducibility practices intended to make machine-learning findings inspectable and repeatable. [7](#references) For FZKML, extend that discipline to the proof statement and artifact chain: two experiments with the same model name but different circuit semantics are not the same experiment.

A useful report ends with the supported claim and its boundary: the tested workload, hardware, privacy assumptions, accepted predicate, failures observed, and conditions not evaluated. The report should let another engineer decide whether the result applies to their federation.

## References

1. Lai et al. (2022), [FedScale: Benchmarking Model and System Performance of Federated Learning at Scale](https://proceedings.mlr.press/v162/lai22a.html), ICML.
2. Caldas et al., [LEAF: A Benchmark for Federated Settings](https://arxiv.org/abs/1812.01097); [official benchmark](https://leaf.cmu.edu/).
3. McMahan et al. (2017), [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://proceedings.mlr.press/v54/mcmahan17a.html), AISTATS.
4. Lai et al. (2021), [Oort: Efficient Federated Learning via Guided Participant Selection](https://www.usenix.org/conference/osdi21/presentation/lai), OSDI.
5. Mironov (2017), [Rényi Differential Privacy](https://arxiv.org/abs/1702.07476), IEEE Computer Security Foundations Symposium.
6. Lycklama et al. (2023), [RoFL: Robustness of Secure Federated Learning](https://pps-lab.com/publications/rofl/), IEEE Symposium on Security and Privacy.
7. Pineau et al. (2021), [Improving Reproducibility in Machine Learning Research](https://www.jmlr.org/papers/v22/20-303.html), Journal of Machine Learning Research.
