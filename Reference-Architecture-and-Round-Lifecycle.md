# Reference Architecture and Round Lifecycle

> **Scope:** A proposed reference design for reasoning about FZKML systems. This page does not assert that these components or guarantees are implemented in the repository. Research references were checked on 6 December 2026. A deployment needs its own protocol specification, implementation evidence, and security review.

Federated zero-knowledge machine learning is a composition of systems. Local training decides how data contributes to a model. A proof system checks a precisely defined computation or constraint. Secure aggregation controls which updates become visible. Differential privacy can limit information released through outputs. A coordinator makes the distributed process progress. The architecture must preserve the connections between these components; individually correct components do not automatically compose into a secure system.

For foundations, see [Federated Learning Foundations](Federated-Learning-Foundations), [Privacy and Threat Model](Privacy-and-Threat-Model), and [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning).

## 1. Start with the claim being verified

An implementable first objective is narrower than “prove the entire federation is trustworthy.” For example:

> Each included contribution is bound to an eligible participant, this round's approved model, and the specified numerical representation; it satisfies a declared update constraint; the published aggregate uses exactly the authorized contributions under the declared aggregation rule.

Whether an update was produced by a full training algorithm is a separate predicate. A norm-bound proof alone does not establish that training occurred. A correct training proof does not establish that the dataset was collected honestly. An aggregation proof does not establish that the selection policy was fair. These distinctions determine the witness, cost, and remaining trust.

The FedAvg research supplies the basic iterative model-averaging setting. Secure aggregation and input-validation research provide separate building blocks for hiding contributions and constraining them. [1–4](#references)

## 2. Roles and durable artifacts

The following separation is a design proposal. Multiple roles may share a service initially, but their responsibilities and permissions should remain explicit.

| Role | Responsibility | Evidence it produces |
|---|---|---|
| Participant | Controls local data, executes approved local work, and submits an update | Bound contribution, proof where required, authenticated submission |
| Coordinator | Selects a cohort, establishes deadlines, and manages state transitions | Round manifest, admission decisions, termination record |
| Proof verifier | Checks a statement using the approved verifier and public inputs | Verification receipt identifying statement and verifier versions |
| Secure aggregation service or committee | Runs the selected privacy-preserving aggregation protocol | Aggregate and the protocol's required authenticated transcript |
| Model registry | Stores approved model artifacts and their ancestry | Immutable artifact digests, parent references, release metadata |
| Release authority | Applies evaluation and deployment policy | Approval, rejection, or rollback decision |

A receipt should identify the exact bytes it concerns. “Proof valid” without a public-input digest, circuit version, and verifier identity cannot be reliably connected to a later model release.

## 3. The round manifest is the execution contract

Before accepting work, publish an authenticated manifest containing:

- Federation, training-run, round, and attempt identifiers; parent-model digest; expiry and protocol version.
- Model architecture and preprocessing definitions, optimizer parameters, allowed local work, and numerical encoding.
- Statement or circuit identifier, verification-key digest, and approved cryptographic parameters.
- Eligibility policy, cohort-selection rule, contribution limits, aggregation weights, and duplicate-handling rule.
- Secure-aggregation protocol, membership agreement, thresholds, dropout policy, and collusion assumptions.
- Output policy, evaluation gates, and differential-privacy mechanism and accounting parameters where applicable.

The manifest should distinguish values that are public from values disclosed only to authorized members. Dataset sizes, participation schedules, and institution names can themselves be sensitive. A digest of private information is not automatically a hiding commitment.

Use a canonical serialization and domain-separated identifiers. Changing a preprocessing version, clipping rule, or verifier key creates a new contract; it must not silently inherit an old round identifier. This is a proposed operational rule, not a new cryptographic construction.

## 4. A round as a controlled state machine

```mermaid
flowchart TD
    A[Manifest agreed] --> B[Cohort established]
    B --> C[Local work and submission]
    C --> D{Admission and proof checks}
    D -->|Accepted| E[Aggregate authorized set]
    D -->|Rejected| F[Record rejection]
    E --> G{Release conditions met}
    G -->|Yes| H[Register next model]
    G -->|No| I[Abort or retry]
    F --> I
```

The rejection branch is deliberately abstract: a concrete protocol must specify whether one rejected client can be excluded safely or forces a new attempt. It must also define the order of key establishment, commitments, validation, and unmasking. Do not retrofit arbitrary exclusions into a secure-aggregation transcript.

### Establish the cohort

Authenticate participants and agree on a consistent manifest before performing expensive work. Eligibility must constrain identities as well as submissions; ten valid proofs from ten identities controlled by one actor are not evidence of ten independent organizations. Cohort selection should be recorded so that later evaluation can distinguish the intended population from the participants who actually completed.

### Execute local work

Each participant verifies the parent-model digest and manifest before training. It constructs the prescribed integer or fixed-point update, applies the agreed transformations, and generates the witness required by its statement. Private training data, commitment blinding values, and secret aggregation material remain local unless the specified protocol requires a protected exchange.

### Admit contributions

Check authorization, freshness, canonical encodings, dimensionality, and resource limits before expensive cryptographic verification where possible. Then verify the proof against the approved public inputs and verifier. Persist an idempotent admission decision keyed by run, round, attempt, participant, and submission identifier.

Transport retries should return the existing decision. They should not create extra voting weight or a second inclusion in the aggregate. A stale proof must not become valid merely because its update has the correct length.

### Aggregate and finalize

Freeze the accepted set according to the selected protocol, complete aggregation, validate output conditions, and register the next model with its parent and evidence references. An abort should produce a terminal record describing what was released, if anything, rather than leaving an ambiguous partially successful round.

## 5. Bind the proof to the contribution actually aggregated

Let a participant's encoded update be $u_i$, and let $C_i=\operatorname{Com}(u_i;r_i)$ be a hiding, binding commitment using private randomness $r_i$. A possible public statement binds the manifest digest, parent-model digest, round and attempt identifiers, participant authorization context, and $C_i$. The witness depends on the claim: a bound check needs the update and commitment opening; a training claim may additionally require data and execution information.

This notation describes required relationships, not a secure protocol by itself. If a participant proves a bound on $u_i$ but submits a masked or encrypted version of a different vector $v_i$, the proof protects nothing about the eventual aggregate. The selected construction must link the committed vector, validated predicate, and secure-aggregation input.

RoFL investigates constraints on encrypted updates within secure federated learning. ACORN develops input validation for secure aggregation, including norm and sparsity-related constraints. These are useful precedents for protocol composition; their guarantees do not transfer to an independently assembled commitment-plus-encryption design. [3,4](#references)

Weights require the same attention. For conceptual FedAvg,

$$
w_{t+1}=w_t+\frac{\sum_{i\in S_t} n_i u_i}{\sum_{i\in S_t} n_i},
$$

where $S_t$ is the accepted set and $n_i$ is an approved weight, often a local example count. [1](#references) A proof of arithmetic correctness cannot validate a self-reported example count unless the statement and provenance policy establish what that count means. The deployed protocol must also specify integer scaling, division, overflow bounds, and whether the weight is public or hidden.

## 6. Privacy and liveness are joint constraints

Secure aggregation is designed to reveal an aggregate while protecting individual contributions under its stated adversary and dropout assumptions. [2](#references) A production design must document the threshold, minimum honest participation assumptions, and what happens when they fail. “At least three clients” is not a universal privacy theorem.

Do not downgrade an aborted private round to plaintext uploads. Do not request both categories of recovery material if their combination could expose a surviving client's update. Those rules must follow the selected protocol's proof and implementation.

Repeated aggregates also require policy. An adversarial coordinator may try to compare nearly identical cohorts to isolate contributions. Eligibility, membership agreement, release limits, and—when justified—differential privacy need to address the whole observation history.

If differential privacy is used, state who supplies noise, which parties may collude, how aborts affect accounting, and what outputs the adversary sees. Proving that a vector was added is not proof that it was sampled from the required distribution with unpredictable secret randomness. A ledger should account for every privacy-relevant release, including evaluation outputs, under the selected analysis. See [Privacy and Threat Model](Privacy-and-Threat-Model).

## 7. Provenance, attestation, and release governance

A signed manifest authenticates a statement by a key holder. It does not establish that a particular binary executed, that hardware was uncompromised, or that data had an authentic origin. Build provenance describes how a software artifact was produced; a computational proof establishes a relation; hardware attestation has a different trust root and claim. Keep these evidence types distinct. SLSA's provenance model is a useful reference for binding software artifacts to their production history. [5](#references)

A proposed model-release record should include the model digest, parent digest, manifest, accepted-set evidence, aggregate receipt, evaluation protocol, privacy-accounting state where applicable, and release decision. Preserve rejected releases for audit without publishing sensitive witnesses or per-client diagnostics.

Rollback restores a previously approved operational artifact; it cannot undo information already released. Likewise, deleting a model file does not prove unlearning. A new model release should explain both its computation history and the limits of its privacy claims.

## 8. A concrete implementation sequence

Start with a small, deterministic model and an explicit integer reference implementation. Establish artifact binding and replay rejection before optimizing proof throughput. Next, integrate one reviewed secure-aggregation construction with a compatible validation predicate. Add dropout and malicious-message tests. Introduce differential privacy only with a specified adjacency relation, mechanism, and accountant. Finally, evaluate utility and throughput under realistic participation.

This sequence is a proposed engineering strategy. Acceptance evidence should come from executable tests and measured results, as described in [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

## References

1. McMahan et al. (2017), [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://proceedings.mlr.press/v54/mcmahan17a.html), AISTATS.
2. Bonawitz et al. (2017), [Practical Secure Aggregation for Privacy-Preserving Machine Learning](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/), ACM CCS.
3. Lycklama et al. (2023), [RoFL: Robustness of Secure Federated Learning](https://pps-lab.com/publications/rofl/), IEEE Symposium on Security and Privacy. [Paper](https://arxiv.org/abs/2107.03311).
4. Bell et al. (2023), [ACORN: Input Validation for Secure Aggregation](https://www.usenix.org/conference/usenixsecurity23/presentation/bell), USENIX Security.
5. SLSA, [Provenance, specification v1.2](https://slsa.dev/spec/v1.2/provenance).
