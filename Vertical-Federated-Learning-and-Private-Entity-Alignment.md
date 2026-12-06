# Vertical Federated Learning and Private Entity Alignment

> **Scope:** This chapter develops a conceptual reference design and research experiments for FZKML. It does not claim that the repository implements vertical training, private entity alignment, or the protocols discussed below.

Vertical federated learning changes the unit of collaboration. Participants contribute different attributes of an aligned observation, so a training step often requires joint computation across organizations. Its correctness depends on which rows correspond, which party owns the target, and which intermediate values become visible. The taxonomy in [Federated Learning Foundations](Federated-Learning-Foundations) is the starting point; this chapter examines those additional boundaries.

## 1. Partitioning determines the protocol

| Partition | Example | Required agreement |
|---|---|---|
| Horizontal | Factories hold different machines with the same sensor schema | Shared feature and label meanings; compatible update coordinates |
| Vertical | A manufacturer holds sensor features; a maintenance provider holds service features and failure labels for overlapping machines | Entity and observation alignment; protected joint computation |
| Hybrid | Some factories share a schema, while a service provider adds features for only some machines | Both agreements, plus explicit treatment of partial overlap |

Vertical learning is not restricted to split neural networks. SecureBoost provides an original tree-based example combining entity alignment with encrypted computations for learning across feature partitions. Its particular protocol and assumptions should be evaluated independently of a neural implementation. [1]

Before choosing a model, specify the prediction event: “failure within thirty days after this observation” is different from “machine ever failed.” A matching machine identifier does not align timestamps, label horizons, or feature availability. The design must also identify who receives predictions and whether all feature owners must remain online during inference.

## 2. Private alignment has an output and a threat model

Private set intersection, or PSI, computes an agreed intersection while protecting information beyond its specified output and leakage. The OT-extension protocols studied by Pinkas, Schneider, and Zohner explicitly consider semi-honest adversaries: participants follow the protocol but analyze what they observe. That guarantee does not establish security against arbitrary deviations. [2]

Consider identifier sets $A=\{m_1,m_2,m_3\}$ and $B=\{m_2,m_3,m_4\}$. Revealing the intersection to both parties reveals that $m_2$ and $m_3$ appear in both holdings. A protocol may also expose set sizes or other metadata. An intersection-cardinality functionality and an intersection-membership functionality therefore authorize different disclosures.

An alignment specification should name the output recipient, identifier normalization, duplicate handling, padding, query limits, and allowed input sets. Repeated queries with chosen candidate identifiers can turn legitimate intersection outputs into a membership probe. Even maliciously secure PSI cannot establish that a submitted identifier belongs to the submitter's authorized dataset unless that requirement is enforced separately.

Do not substitute publicly hashed identifiers for a reviewed protocol: predictable identifier domains permit candidate enumeration. An oblivious pseudorandom function is a useful cryptographic building block, but an OPRF specification alone is neither a complete PSI protocol nor evidence of identity ownership. RFC 9497 specifies OPRF variants, including verifiable evaluation under a server key. [3]

Finally, equality of encoded keys does not prove that two records describe the same real entity, and discovering overlap does not grant permission to use it. Link alignment to the evidence and eligibility policy in [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility).

## 3. A small joint computation exposes the boundary

For an aligned observation, let participant A hold $x_A$, participant B hold $x_B$ and binary label $y$, and define a logistic model:

$$
z=w_A^\top x_A+w_B^\top x_B+b,
\qquad p=\frac{1}{1+e^{-z}}.
$$

In a hypothetical numerical example, $x_A=(2,1)$, $w_A=(0.5,-0.2)$, $x_B=3$, $w_B=0.1$, and $b=-0.1$. The two local contributions are $0.8$ and $0.3$, giving $z=1$ and $p\approx0.7311$.

For binary cross-entropy, the derivative with respect to the score is $\delta=p-y$, and A's gradient is $\delta x_A$. If B sends the exact per-example residual to A, then $\delta<0$ identifies $y=1$ and $\delta>0$ identifies $y=0$, assuming a finite real score and exact sigmoid arithmetic. With $y=1$, the residual is approximately $-0.2689$.

This is an algebraic observation about this simple message design, not a claim that every vertical protocol exposes labels. It shows why encrypting the forward dot products is insufficient when the backward message reveals a sensitive result. Fu et al. investigate more general label-inference attacks against vertical learning under specified attacker access and auxiliary-data assumptions. [4]

Likewise, revealing the total score to A lets A subtract its known contribution and any known bias. Protected computation can hide intermediate execution while the authorized output still reveals information. Specify that output before selecting encryption or secret sharing.

## 4. Split learning and protected computation solve different parts

Split learning places different portions of a network at different participants. The split boundary carries activations forward and gradients backward; vertical feature owners may each supply a bottom model to a joint top model. The original SplitNN work describes several configurations, including arrangements with different label visibility. [5]

Activations are not automatically anonymized. Pasquini, Ateniese, and Bernaschi demonstrate active inference attacks in which a malicious server manipulates split training to recover inputs in the settings they study. A privacy argument for an honest execution must therefore be distinguished from protection against a server that chooses hostile models or messages. [6]

Secure computation can instead implement selected dot products, nonlinearities, loss calculations, or updates without exposing their inputs directly. SecureML is a useful architectural comparison: data owners distribute inputs to two noncolluding servers that execute secure computation. The noncollusion and protocol-security assumptions are part of the system, not consequences of calling the workflow federated. [7]

For a proposed FZKML protocol, enumerate permitted corruptions and collusions, malformed-input handling, decryption authority, and abort behavior. A semi-honest protocol is not upgraded to malicious security merely by adding one proof of a bounded vector. The complete construction must address consistency across messages and the adversary's remaining choices.

## 5. Alignment errors and missingness are learning errors

An incorrect join combines features from different observations. Nock et al. analyze entity-resolution errors for a class of linear-model learning problems, connecting matching errors to learning quality under explicit assumptions. Their analysis motivates measuring alignment quality separately from optimization performance. [8]

For the proposed machine example, distinguish a wrong asset match, a correct asset at the wrong date, duplicate service records, and an absent service record. Each produces a different training distribution. Fuzzy name or address matching adds another algorithm and disclosure surface; exact PSI does not solve it automatically.

Training only on the intersection can also change the population: machines with service-provider records may have different failure risks from machines without them. Report overlap coverage and performance by missingness pattern. An absent feature block should have a defined representation; zero is not interchangeable with “unknown.”

The inference contract must cover partial availability. Options include requiring all feature owners, a separately trained fallback, or a model explicitly designed for missing blocks. Test that choice rather than silently supplying training-time defaults when a partner is offline.

## 6. What a verifiable relation could establish

A conceptual proof statement could bind the following elements:

- Commitments to each authorized input snapshot and to the agreed aligned row order.
- Feature schema, observation window, label encoding, and preprocessing version.
- Model state, numerical representation, batch membership, and permitted outputs.
- Correct execution of a specified local transformation or protected training step.

The relation must say whether it proves only consistency with an alignment list or also verifies an alignment computation. These are different claims. It cannot establish real-world entity identity, accurate labels, or valid permission merely by checking hashes.

Witness ownership also matters. A conventional prover given both participants' private inputs changes the confidentiality architecture. Distributed proving, proofs of local computations linked through commitments, or proofs integrated with secure computation require explicit composition designs; see [Scalability and Distributed Proving](Scalability-and-Distributed-Proving).

Bind label-owner and task-owner roles rather than assuming they are identical. The party selecting the loss, accepting proofs, or releasing predictions may differ from the party holding labels. Public proof inputs and failure messages belong in the [Privacy and Threat Model](Privacy-and-Threat-Model), even when the witness is hidden.

## 7. Proposed FZKML experiments

Start with synthetic data whose true entity links and feature contributions are known. A useful staged evaluation would include:

1. **Learning comparison:** compare each party alone, pooled training on the identical aligned subset, plaintext protocol emulation, and protected execution. This separates feature value from cryptographic and numerical overhead.
2. **Alignment stress:** vary false matches, missed matches, duplicates, observation-time offsets, and overlap bias. Report matching precision and recall alongside predictive quality.
3. **Disclosure review:** enumerate every observer's transcript, including overlap results, gradients, prediction outputs, proof inputs, and rejection reasons. Test label inference against the actual exposed messages.
4. **Active deviations:** attempt swapped row orders, inconsistent model versions, replayed batches, unauthorized candidate sets, and malformed ciphertexts. Record which mechanism detects each case and which remain outside the design.
5. **Operational evaluation:** measure alignment cost separately from per-batch computation, proof generation, verification, communication, and inference-time partner availability.

Publish the exact corruption model and authorized outputs with the results. A numerically correct protected training run establishes only part of the end-to-end claim; alignment validity, useful generalization, and controlled disclosure require their own evidence.

## Continue reading

- [Hybrid Privacy Architectures](Hybrid-Privacy-Architectures-MPC-FHE-and-TEEs)
- [Verifiable Inference and Model Serving](Verifiable-Inference-and-Model-Serving)
- [Privacy Attacks and Leakage Evaluation](Privacy-Attacks-and-Leakage-Evaluation)

## Primary references

1. Cheng et al. (2019), [SecureBoost: A Lossless Federated Learning Framework][1].
2. Pinkas, Schneider, and Zohner (2014), [Faster Private Set Intersection Based on OT Extension][2].
3. IETF (2023), [RFC 9497: Oblivious Pseudorandom Functions Using Prime-Order Groups][3].
4. Fu et al. (2022), [Label Inference Attacks Against Vertical Federated Learning][4].
5. Vepakomma et al. (2018), [Split learning for health: Distributed deep learning without sharing raw patient data][5].
6. Pasquini, Ateniese, and Bernaschi (2021), [Unleashing the Tiger: Inference Attacks on Split Learning][6].
7. Mohassel and Zhang (2017), [SecureML: A System for Scalable Privacy-Preserving Machine Learning][7].
8. Nock et al. (2018), [Entity Resolution and Federated Learning get a Federated Resolution][8].

[1]: https://arxiv.org/abs/1901.08755
[2]: https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/pinkas
[3]: https://www.rfc-editor.org/rfc/rfc9497
[4]: https://www.usenix.org/conference/usenixsecurity22/presentation/fu-chong
[5]: https://arxiv.org/abs/1812.00564
[6]: https://arxiv.org/abs/2012.02670
[7]: https://eprint.iacr.org/2017/396
[8]: https://arxiv.org/abs/1803.04035
