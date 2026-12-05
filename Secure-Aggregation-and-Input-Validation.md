# Secure Aggregation and Input Validation

> **Scope:** An advanced protocol-design chapter, building on [Privacy and Threat Model](Privacy-and-Threat-Model) and [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle). Examples and recommendations are explanatory or proposed; they do not describe implemented FZKML capabilities. Sources checked on 6 December 2026.

Secure aggregation creates an important tension: concealing individual contributions prevents the coordinator from inspecting them for malformed values or excessive influence. Input validation resolves a specified part of that tension by checking an admissibility rule without revealing the contribution. Designing the combination requires more than putting a proof next to an encrypted message.

The central question is: **does the exact contribution included in the released aggregate satisfy the declared rule, under the same cohort, arithmetic, and adversary assumptions?**

## 1. Cancellation explains masking, but not the complete protocol

In a masking approach, participants add coordinated random masks to their vectors. The masks cancel when the authorized contributions are summed. Practical designs also need authenticated key establishment, recovery material, consistency checks, and procedures for clients that disappear between phases. Bonawitz and colleagues develop a secure-aggregation protocol addressing high-dimensional inputs and dropout under explicit security assumptions. [1]

Consider this **insecure pedagogical toy** over integers modulo 101. Three clients hold scalar values 7, 11, and 20. Assign pairwise masks 13 between A and B, 29 between A and C, and 37 between B and C. The earlier client adds each mask; the later client subtracts it.

| Client | Masked contribution | Residue modulo 101 |
|---|---|---:|
| A | $7+13+29$ | 49 |
| B | $11-13+37$ | 35 |
| C | $20-29-37$ | 55 |

The sum is $49+35+55=139$, whose residue is 38, matching $7+11+20$. This illustrates cancellation only. The masks are printed publicly; there is no authentication, secure randomness, vector encoding, adversary analysis, or real dropout protocol. It must not be used as an implementation recipe.

If C never uploads, A and B sum to 84. Their shared mask still cancels, but the two masks involving C contribute 66. Removing that residual gives 18. This explains why missing participants create recovery work—and why recovery must distinguish a client that never submitted from one whose masked update is already present.

## 2. Recovery material needs a precise release policy

Threshold secret sharing can distribute recovery information so that a permitted set can reconstruct it while smaller sets cannot, under the chosen scheme. A secure-aggregation design may use such shares for particular keys or masks. The secret being reconstructed, who holds shares, and when reconstruction is allowed are part of the protocol, not implementation details. [1]

An unsafe recovery policy can reveal enough material to unmask a surviving participant. Therefore, a proposed implementation should record authenticated phase transitions and reject contradictory recovery requests for the same participant and attempt. A timeout is evidence of a missed deadline; it is not proof that a participant's update was never delivered elsewhere.

Client dropout, server failure, and invalid-input rejection are different events. Excluding an invalid client after key establishment may require extra recovery or a new attempt. The implementation must follow the selected construction's rules rather than assume that deleting a row from a participant list preserves security.

## 3. Agree on the cohort and the computation

A malicious coordinator can tell different stories to different participants. Every client checking a hash supplied privately by that coordinator does not establish that all clients checked the same model or roster. Model-inconsistency attacks demonstrate why secure aggregation must be analyzed together with the surrounding learning protocol. [2]

A proposed authenticated round context should bind:

- Federation, round, and attempt identifiers; the agreed parent model and preprocessing policy.
- Participant identities or authorized pseudonyms and the relevant key material.
- Contribution format, weights, validation predicate, thresholds, and deadlines.
- The accepted-set decision and the recovery requests permitted by that decision.

Signatures establish who made a statement. They do not prevent the same signer from signing conflicting statements. Cohort consistency therefore requires a specified agreement mechanism, such as the consistency checks in the chosen protocol or an authenticated publication and verification process with defined failure behavior. Merely adding a signed JSON manifest is insufficient.

## 4. Minimum survivors and collusion are different numbers

The minimum number needed to finish is a liveness parameter. The number and placement of honest parties required for privacy are security assumptions. They may interact, but neither can substitute for the other.

Suppose an exact aggregate contains ten clients and nine disclose their contributions to the coordinator. Subtraction reveals the tenth. Ten surviving connections consequently do not establish a ten-party privacy boundary. Conversely, even several unknown contributions may be constrained by auxiliary information or repeated outputs.

Specify whether the adversary controls the coordinator, clients, aggregation servers, or combinations of them; whether corruption can occur during execution; and what secrets may be retained after a round. Record the threshold inequalities required by the selected construction. There is no universal survivor count that makes arbitrary secure aggregation private.

## 5. Validate the encoded contribution, not a convenient proxy

An admissibility predicate might require coordinates within a signed range, a bounded norm, an authorized weight, or a binary histogram with a maximum number of nonzero entries. RoFL studies constraints on encrypted federated updates; ACORN develops input validation within secure aggregation. [3], [4]

A proposed statement can connect an integer vector $u_i$, a hiding commitment $C_i$, and the submitted protocol contribution $y_i$:

$$
C_i=\mathrm{Com}(u_i;r_i),\qquad V(u_i)=1,\qquad
y_i=\mathrm{EncodeAndMask}(u_i;s_i,\mathrm{context}).
$$

This is a list of relationships, **not a secure construction**. The masking material must be tied to authorized protocol keys and the authenticated transcript. Proving merely that *some* mask exists can be vacuous: an attacker may choose a mask that connects an admissible vector to any desired message.

The encoding also matters. A modular sum of squares does not establish an integer norm bound unless range constraints prevent wraparound. A bound checked before weighting may not constrain the actual weighted contribution. A vector proven under one scale or tensor layout must not be decoded under another. See [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics).

For a public weight $a_i$, a bound on $u_i$ should be interpreted alongside the actual included value $a_i u_i$. If the weight is a claimed dataset size, proving multiplication does not establish that the count is truthful. See [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility) for these separate obligations.

## 6. RoFL, ACORN, and Prio answer different design questions

| Research system | Main contribution relevant here | Trust and scope boundary |
|---|---|---|
| **RoFL** | Integrates privacy-preserving update constraints with secure federated learning; investigates robustness and norm bounds. | A permitted norm does not establish honest labels or eliminate every poisoning attack. [3] |
| **ACORN** | Develops secure aggregation and input validation for constraints including norm and sparsity-related bounds. | Use the specific protocol, validation mode, parameters, and adversary model; a benchmark headline is not a deployment guarantee. [4] |
| **Prio** | Clients secret-share inputs across aggregation servers and use secret-shared non-interactive proofs to validate data for aggregate statistics. | Original Prio protects privacy with at least one honest server, but its robustness/correctness guarantee requires all servers to behave honestly. [5] |

Prio's SNIPs are not interchangeable with publicly verifiable SNARKs. Verification is distributed across servers that hold shares and cooperate in checking validity. This changes who must be available, who learns what, and who can independently verify an output. The original paper explicitly separates privacy from robustness against faulty servers. [5]

None of these systems makes input validity synonymous with statistical truth. A malicious client can choose a harmful value inside the permitted set. Bounds limit a class of influence; they do not certify the underlying observation or training process. Continue with [Poisoning Resistance and Robust Learning](Poisoning-Resistance-and-Robust-Learning).

## 7. Adaptive cohorts can turn aggregates into queries

If an observer obtains the exact sum over a set $S$ and another exact sum over $S$ without participant $j$, for unchanged contributions, subtraction yields $u_j$. In training, contributions may change between rounds, so this identity is not automatically an attack on every sequence of models. It explains why the release history and selection policy belong in the threat model.

A proposed release policy should limit repeated queries on the same underlying contributions, enforce approved cohort selection, and account for auxiliary outputs such as rejected-client lists or per-client validation diagnostics. Diagnostics can disclose membership, timing, clipping behavior, or dataset size even when the vector remains hidden.

Differential privacy can bound information from released results when the mechanism, protected unit, sampling, and accounting are specified. Research on distributed discrete Gaussian noise studies the additional interaction with quantization and secure aggregation. [6] A proof that a client contributed a noise-shaped vector does not establish honest randomness or sufficient noise after dropout and collusion. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 8. Compare costs at the protocol boundary

A meaningful comparison fixes input dimension, bit width, predicate, client count, collusion assumptions, dropout pattern, and security parameters. Measure client encoding and proving, verifier work, key establishment, share distribution, recovery traffic, server memory, and time until an authorized result is available. Record failed attempts and retries.

ACORN's evaluation distinguishes protocol variants and recovery costs; its reported gains belong to those configurations. [4] A verification-time comparison that excludes proof generation or failure recovery cannot establish the fastest deployable system.

Useful proposed acceptance tests include mismatched cohorts, stale keys, duplicated submissions, a proof for a different masked value, modular overflow, contradictory recovery requests, and dropout at every protocol phase. Test that the system either completes with the specified guarantees or produces a safe, auditable abort. It must not recover availability by silently requesting plaintext contributions.

## References

1. Bonawitz et al. (2017), [Practical Secure Aggregation for Privacy-Preserving Machine Learning](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/), ACM CCS.
2. Pasquini, Francati, and Ateniese (2022), [Eluding Secure Aggregation in Federated Learning via Model Inconsistency](https://arxiv.org/abs/2111.07380), ACM CCS.
3. Lycklama et al. (2023), [RoFL: Robustness of Secure Federated Learning](https://pps-lab.com/publications/rofl/), IEEE Symposium on Security and Privacy.
4. Bell et al. (2023), [ACORN: Input Validation for Secure Aggregation](https://www.usenix.org/conference/usenixsecurity23/presentation/bell), USENIX Security. [Full paper](https://www.usenix.org/system/files/usenixsecurity23-bell.pdf).
5. Corrigan-Gibbs and Boneh (2017), [Prio: Private, Robust, and Scalable Computation of Aggregate Statistics](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/corrigan-gibbs), NSDI. [Full paper, including robustness assumptions](https://www.usenix.org/system/files/conference/nsdi17/nsdi17-corrigan-gibbs.pdf).
6. Kairouz, Liu, and Steinke (2021), [The Distributed Discrete Gaussian Mechanism for Federated Learning with Secure Aggregation](https://proceedings.mlr.press/v139/kairouz21a.html), ICML.

[Wiki home](Home) · [Research Reading Guide](Research-Reading-Guide)

[3]: https://pps-lab.com/publications/rofl/
[4]: https://www.usenix.org/conference/usenixsecurity23/presentation/bell
[5]: https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/corrigan-gibbs

[1]: https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/
[2]: https://arxiv.org/abs/2111.07380
[6]: https://proceedings.mlr.press/v139/kairouz21a.html
