# Research Reading Guide

This guide selects 25 primary papers, foundational texts, and official specifications from the six technical chapters. It explains each contribution and its limits; it does not describe current FZKML capabilities.

**Suggested order:** learning objective, adversary observations, proof statement, protocol composition, then evaluation. Read assumptions and experimental configurations before interpreting performance numbers.

## 1. Learning: what is being optimized?

Read alongside [Federated Learning Foundations](Federated-Learning-Foundations).

| Source | What it teaches and when to read it | Boundary |
|---|---|---|
| **1. [FedAvg — McMahan et al. (2017)](https://proceedings.mlr.press/v54/mcmahan17a.html)** | Start here for local training followed by model averaging, and the communication–computation tradeoff. | Local data retention alone is not a formal privacy guarantee. |
| **2. [FedProx — Li et al. (2020)](https://arxiv.org/abs/1812.06127)** | Read when participant data and execution capabilities differ; study the proximal term and stated convergence assumptions. | A modified optimizer does not eliminate arbitrary heterogeneity or adversarial behavior. |
| **3. [SCAFFOLD — Karimireddy et al. (2020)](https://proceedings.mlr.press/v119/karimireddy20a.html)** | Study control variates when local updates drift toward different participant objectives. | Extra algorithmic state changes communication and the computation a proof must bind. |

## 2. Privacy: what can an observer learn?

Read alongside [Privacy and Threat Model](Privacy-and-Threat-Model).

| Source | What it teaches and when to read it | Boundary |
|---|---|---|
| **4. [Deep Leakage from Gradients — Zhu et al. (2019)](https://arxiv.org/abs/1906.08935)** | Read before treating gradients as harmless substitutes for raw data; examine reconstruction experiments. | Demonstrated attacks have specific conditions; not every update is fully invertible. |
| **5. [Membership Inference — Shokri et al. (2017)](https://arxiv.org/abs/1610.05820)** | Learn why a released model can reveal information about training participation. | Concealing individual training messages does not address every model-output attack. |
| **6. [Practical Secure Aggregation — Bonawitz et al. (2017)](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/)** | Study protected summation, dropout handling, and adversary assumptions before choosing an aggregation protocol. | The aggregate remains observable; collusion and threshold conditions matter. |
| **7. [Model Inconsistency — Pasquini et al. (2022)](https://arxiv.org/abs/2111.07380)** | Read when defining a malicious-server threat model; investigate inconsistent models supplied to clients. | A secure primitive can be composed into an insecure learning workflow. |
| **8. [The Algorithmic Foundations of Differential Privacy — Dwork and Roth (2014)](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf)** | Establish neighboring datasets, sensitivity, randomized mechanisms, and composition before discussing privacy budgets. | Differential privacy needs a defined protected unit and observable output. |
| **9. [Learning Differentially Private Recurrent Language Models — McMahan et al. (2018)](https://arxiv.org/abs/1710.06963)** | Study a concrete user-level protection objective and its learning tradeoffs. | User-level, record-level, and organization-level protection are different claims. |
| **10. [Rényi Differential Privacy — Mironov (2017)](https://arxiv.org/abs/1702.07476)** | Read when analyzing repeated releases and composing privacy loss. | An accountant is valid only when its mechanism and sampling assumptions match execution. |

## 3. Zero knowledge: what relation is proved?

Read alongside [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning).

| Source | What it teaches and when to read it | Boundary |
|---|---|---|
| **11. [Knowledge Complexity — Goldwasser, Micali, and Rackoff (1989)](https://crypto.cs.mcgill.ca/~crepeau/COMP647/2007/TOPIC02/GMR89.pdf)** | Build the conceptual distinction between convincing a verifier and revealing a witness. | Zero knowledge does not hide information already disclosed by the public statement. |
| **12. [Pedersen Commitments and Verifiable Secret Sharing (1991)](https://www.cs.cornell.edu/courses/cs754/2001fa/129.PDF)** | Study randomized commitments and their hiding and binding properties. | These properties depend on the construction and assumptions; a plain hash is different. |
| **13. [Groth16 — Groth (2016)](https://eprint.iacr.org/2016/260)** | Read for compact pairing-based proofs and succinct verification. | Include circuit-specific setup, parameter integrity, prover costs, and security assumptions. |
| **14. [STARK Foundations — Ben-Sasson et al. (2018)](https://eprint.iacr.org/2018/046)** | Examine transparent computational-integrity constructions and their cryptographic assumptions. | A construction's post-quantum analysis does not certify every signature or wrapper in an application. |
| **15. [zkCNN — Liu, Xie, and Zhang (2021)](https://eprint.iacr.org/2021/673)** | Study specialized proofs for CNN prediction and accuracy. | Inference or evaluation proofs do not establish the model's training history. |
| **16. [zkDL — Sun et al. (2023)](https://arxiv.org/abs/2307.16273)** | Read when expanding from a forward pass to deep-learning training computations. | Training proof scope and published experimental conditions must remain explicit. |
| **17. [Nova — Kothapalli, Setty, and Tzialla (CRYPTO 2022)](https://eprint.iacr.org/2021/370)** | Study folding and incremental verification for sequences of state transitions. | Folding, final compression, and zero knowledge are distinct layers; recursion preserves omitted assumptions. |

## 4. Systems: how do the guarantees compose?

Read alongside [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle) and [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics).

| Source | What it teaches and when to read it | Boundary |
|---|---|---|
| **18. [RoFL — Lycklama et al. (IEEE S&P 2023)](https://pps-lab.com/publications/rofl/)** | Investigate privacy-preserving constraints on encrypted updates and robustness questions. | Norm validity is narrower than honest training or comprehensive poisoning resistance. |
| **19. [ACORN — Bell et al. (2023)](https://www.usenix.org/conference/usenixsecurity23/presentation/bell)** | Study input validation integrated with secure aggregation. | A proof about one value must remain linked to the value actually aggregated. |
| **20. [Circom: Constraint Generation](https://docs.circom.io/circom-language/constraint-generation/)** | Read when translating an intended computation into enforced constraints. | Witness assignment alone does not constrain a malicious prover. |
| **21. [ONNX: QuantizeLinear](https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html)** | Examine operator versions, scales, rounding, zero points, and saturation. | An operator name alone does not fix all numerical semantics. |
| **22. [SLSA: Provenance v1.2](https://slsa.dev/spec/v1.2/provenance)** | Learn how artifact history connects software outputs to their production process. | Provenance, hardware attestation, and a proof of computation establish different claims. |

## 5. Evaluation: what evidence makes a result useful?

Read alongside [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

| Source | What it teaches and when to read it | Boundary |
|---|---|---|
| **23. [FedScale — Lai et al. (2022)](https://proceedings.mlr.press/v162/lai22a.html)** | Design experiments that examine learning quality and heterogeneous system behavior together. | Simulation scale alone does not demonstrate independent-device deployment performance. |
| **24. [Oort — Lai et al. (2021)](https://www.usenix.org/conference/osdi21/presentation/lai)** | Study participant selection and time to accuracy. | Faster client selection can change who is represented; report coverage with speed. |
| **25. [Improving Reproducibility — Pineau et al. (2021)](https://www.jmlr.org/papers/v22/20-303.html)** | Plan inspectable code, configurations, experimental evidence, and repeatability. | Reproducibility must not require publishing private records or secret privacy-noise seeds. |

## How to turn reading into a specification

For each mechanism, identify the protected asset, adversary, verified relation, and remaining assumption. Specify a positive test, a rejection test, and a measured cost.

The chapter references provide further material on quantization, distributed noise, attacks, proof families, and federated datasets.

[Wiki home](Home)
