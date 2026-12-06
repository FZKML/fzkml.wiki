# FZKML — Federated Zero-Knowledge Machine Learning

**A research handbook for learning collaboratively, verifying computations, and reasoning carefully about privacy.**

Federated Zero-Knowledge Machine Learning brings together two ideas: institutions or devices can train a shared model while retaining their source records, and a participant can supply cryptographic evidence that a precisely specified computation was followed. The interesting question is what a verifier can establish when it cannot inspect all the underlying data. Federated learning provides the distributed learning setting; zero-knowledge proofs provide a way to verify a relation while hiding its private witness. An end-to-end system also needs an explicit policy for aggregation, disclosure, identity, state, and failures. [1], [2], [4]

This wiki develops those connections from first principles through numerical implementation and research evaluation. The reference designs and applications are proposals for study. The [project status and evidence](Project-Status-and-Evidence) page separately describes the repository snapshot examined on **6 December 2026**.

> **Project maturity:** FZKML is research software. Its repository contains bounded synthetic reference computations and proof candidates. Those artifacts do not establish production security, protection of real training data, large-scale learning performance, or an independent security audit. See the pinned [README](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/README.md) and [assurance record](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/ASSURANCE-READINESS.md).

## Read the handbook

| Chapter | What it explains |
| --- | --- |
| [Federated Learning Foundations](Federated-Learning-Foundations) | Learning objectives, FedAvg, local updates, non-IID data, participation bias, and the difference between a federation and a centralized training job. |
| [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning) | Statements, witnesses, commitments, proof systems, and the different meanings of proving inference, an update, or a training history. |
| [Privacy and Threat Model](Privacy-and-Threat-Model) | What each actor can observe; secure aggregation, differential privacy, collusion, poisoning, inference attacks, and randomness. |
| [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle) | Roles, artifacts, admission, aggregation, state transitions, recovery, and the connection between a verified update and a released model. |
| [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) | Fixed-point arithmetic, finite fields, range constraints, rounding, serialization, and circuit correctness. |
| [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation) | Baselines, proof costs, critical paths, privacy and utility metrics, failure experiments, and reproducible evidence. |
| [Applications and Research Directions](Applications-and-Research-Directions) | Potential uses in healthcare research, cybersecurity, industrial learning, generative models, adapters, retrieval, and distributed evaluation. |
| [Project Status and Evidence](Project-Status-and-Evidence) | The inspected FZKML snapshot, a worked three-client example, capability boundaries, source links, and an evidence-reading guide. |
| [Research Reading Guide](Research-Reading-Guide) | Twenty-five annotated primary papers and official sources, organized by topic and reading order. |
| [Glossary and FAQ](Glossary-and-FAQ) | Definitions and direct answers to common conceptual questions. |

### Suggested reading paths

- **New to the subject:** Foundations → Zero-Knowledge Proofs → Privacy → Applications.
- **Building a prototype:** Foundations → Architecture → Numerical Semantics → Benchmarking → Project Status.
- **Reviewing a security claim:** Privacy → Zero-Knowledge Proofs → Numerical Semantics → Project Status.
- **Planning research:** Project Status → Applications → Benchmarking, then the relevant primary papers.

## Advanced chapters

These chapters examine how privacy, verification, learning, and operational decisions interact. They extend the foundations with worked examples, primary-source references, and proposed acceptance experiments.

| Chapter | What it explains |
| --- | --- |
| [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation) | Mask cancellation, dropout recovery, cohort agreement, collusion thresholds, and binding a validity proof to the exact protected contribution. |
| [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy) | Protected units, sensitivity, weighting, sampling, composition, finite-precision noise, retries, and the complete release history. |
| [Poisoning Resistance and Robust Learning](Poisoning-Resistance-and-Robust-Learning) | Byzantine behavior, non-IID data, robust aggregation assumptions, backdoors, Sybil identities, and the limits of bounded updates. |
| [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility) | Dataset lineage, authentic source assertions, commitments, credentials, uniqueness, software provenance, and correction policies. |
| [Proof System Selection and Circuit Design](Proof-System-Selection-and-Circuit-Design) | Backend tradeoffs, setup and key management, security parameters, custom circuits, zkVMs, lookups, and malicious witnesses. |
| [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History) | Folding, IVC, proof aggregation, optimizer continuity, complete schedules, forks, release authorization, and artifact availability. |
| [Scalability and Distributed Proving](Scalability-and-Distributed-Proving) | Independent and distributed proof jobs, collaborative private proving, critical paths, memory, scheduling, and scale experiments. |
| [Federated Generative Models and Adapter Training](Federated-Generative-Models-and-Adapter-Training) | LoRA aggregation algebra, exact stacking, shared factors, clipping, confidentiality, retrieval, distillation, and a staged research program. |

### Advanced reading paths

- **Designing private contributions:** Privacy and Threat Model → Secure Aggregation → Privacy Accounting → Poisoning Resistance.
- **Reviewing end-to-end evidence:** Data Provenance → Proof System Selection → Recursive Training History → Project Status.
- **Studying generative models:** Federated Foundations → Generative Models and Adapters → Privacy Accounting → Scalability.
- **Planning performance experiments:** Numerical Semantics → Proof System Selection → Scalability → Benchmarking.

## Learning, deployment, and lifecycle

This group follows a federation beyond a single shared training loop: joining feature partitions, adapting to different clients, accepting delayed work, serving predictions, evaluating leakage, and managing model changes.

| Chapter | What it explains |
| --- | --- |
| [Vertical Federated Learning and Private Entity Alignment](Vertical-Federated-Learning-and-Private-Entity-Alignment) | Feature partitions, private set intersection, label leakage, split learning, alignment errors, missingness, and protected joint computations. |
| [Personalized Federated Learning and Client Heterogeneity](Personalized-Federated-Learning-and-Client-Heterogeneity) | Multi-task and clustered models, meta-learning, pFedMe, Ditto, local normalization, participant-level evaluation, and personalized proof semantics. |
| [Asynchronous Federated Learning and State Consistency](Asynchronous-Federated-Learning-and-State-Consistency) | Stale updates, buffering, proof latency, completion bias, duplicate delivery, policy epochs, and authenticated model histories. |
| [Verifiable Inference and Model Serving](Verifiable-Inference-and-Model-Serving) | Request-to-output binding, model and input visibility, exact inference, token generation, caches, decoding, batching, and acceptance latency. |
| [Hybrid Privacy Architectures: MPC, FHE, and TEEs](Hybrid-Privacy-Architectures-MPC-FHE-and-TEEs) | Protected computation, encrypted inference, attestation, integrity, intercomponent bindings, and an illustrative ciphertext-evaluation proof. |
| [Privacy Attacks and Leakage Evaluation](Privacy-Attacks-and-Leakage-Evaluation) | Gradient inversion, membership and property inference, memorization, active servers, base rates, empirical privacy audits, and reproducible reporting. |
| [Federated Machine Unlearning and Data Withdrawal](Federated-Machine-Unlearning-and-Data-Withdrawal) | Retraining counterfactuals, exact and approximate removal, SISA, certified methods, historical dependencies, repeated requests, and retained artifacts. |
| [Governance, Authorization, and Model Release](Governance-Authorization-and-Model-Release) | Decision roles, artifact-bound approvals, threshold authorization, release states, transparency logs, key rotation, incidents, and challenges. |

### Lifecycle reading paths

- **Choosing a learning arrangement:** Foundations → Vertical Learning → Personalization → Asynchronous Learning.
- **Designing a prediction service:** Numerical Semantics → Verifiable Inference → Hybrid Privacy Architectures → Governance and Release.
- **Evaluating disclosure and withdrawal:** Privacy and Threat Model → Privacy Accounting → Leakage Evaluation → Machine Unlearning.
- **Operating a federation:** Architecture → Asynchronous State → Verifiable History → Governance and Release.

## Four questions that organize the subject

Consider three organizations that want to improve a prediction model without placing all their records in one location. Each institution starts from an agreed model and computes a local update. Four distinct questions arise:

1. **Where do the records remain?** A federated arrangement changes data custody and the communication pattern. Updates and metadata still cross organizational boundaries.
2. **Which computation was checked?** A proof could check a norm bound, one optimizer step, an aggregate, or a whole sequence. Each statement has a different cost and meaning.
3. **What can the observers learn?** Private witnesses may remain hidden while public outputs, participant lists, timing, and the final model disclose information. Privacy analysis must name the complete view being protected.
4. **Who accepts the result?** The application needs authenticated state, an agreed participant set, authorization, and a policy for retries. A valid proof does not itself select the current model or stop replay.

These questions are a design method used throughout this handbook. The distinctions follow the separate roles of federated optimization, cryptographic verification, and privacy mechanisms; no single component answers all four. [1], [2], [3]

## How to interpret evidence

The wiki uses four kinds of material:

| Material | Meaning |
| --- | --- |
| Established background | Concepts or results attributed to primary publications or official specifications. |
| Illustrative example | A deliberately simplified calculation that teaches a mechanism. |
| Reference design or research proposal | A suggested system or experiment whose implementation and guarantees must be established separately. |
| Repository observation | A statement tied to a particular FZKML file or recorded source revision. |

Passing a test is evidence for the behavior exercised by that test. A successful proof verifies its encoded relation under its assumptions. A learning evaluation measures a particular population and experiment. An independent review examines a stated scope. Those are complementary forms of evidence and should retain their separate labels.

## Scope of this publication

The pages are original explanatory engineering documentation based on public sources and the public repository. They do not reproduce the private FZKML manuscript. References retain their authorship; linked papers and datasets keep their own terms. Repository contributions should follow [CONTRIBUTING.md](https://github.com/FZKML/fzkml/blob/main/CONTRIBUTING.md) and the [license map](https://github.com/FZKML/fzkml/blob/main/LICENSE-MAP.md).

## Starting references

1. McMahan et al. (2017), [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://proceedings.mlr.press/v54/mcmahan17a.html).
2. Kairouz et al. (2021; preprint 2019), [Advances and Open Problems in Federated Learning](https://arxiv.org/abs/1912.04977).
3. FZKML, [project charter at the inspected revision](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/CHARTER.md).

4. Boneh and Shoup, [A Graduate Course in Applied Cryptography](https://crypto.stanford.edu/~dabo/cryptobook/), especially the chapters on zero knowledge.

Each chapter has its own references and links to the next relevant topics.

[1]: https://proceedings.mlr.press/v54/mcmahan17a.html
[2]: https://arxiv.org/abs/1912.04977
[3]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/CHARTER.md
[4]: https://crypto.stanford.edu/~dabo/cryptobook/
