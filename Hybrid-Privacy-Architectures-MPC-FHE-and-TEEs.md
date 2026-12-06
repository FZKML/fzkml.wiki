# Hybrid Privacy Architectures: MPC, FHE, and TEEs

> **Scope:** This chapter develops conceptual architecture choices for FZKML. The reference protocol is proposed research, not an implemented project capability or a claim of production security.

Federated learning, zero-knowledge proofs, and encrypted computation address different observers and different failure modes. A useful hybrid design begins with the exact functionality and disclosure policy, then assigns protection to each boundary. Adding several technologies does not establish that their assumptions compose.

Here MPC denotes multiparty computation, FHE denotes fully homomorphic encryption, and TEE denotes a trusted execution environment.

## 1. Assign each mechanism a specific responsibility

The following comparison is a design checklist. Actual guarantees depend on the selected protocol, implementation, parameters, and adversary model; the research examples below illustrate those distinctions.

| Mechanism | Intended responsibility | Boundary that remains |
|---|---|---|
| Zero-knowledge proof | Convince a verifier that a stated relation holds while limiting witness disclosure | Does not hide a witness from the prover that receives it; public outputs remain disclosed |
| MPC | Jointly compute over distributed private inputs | Requires a specified corruption threshold, collusion model, and treatment of dishonest behavior and aborts |
| Homomorphic encryption | Let an evaluator compute on ciphertexts without holding their decryption key | Does not by itself authenticate the requested computation, sender, or returned ciphertext |
| TEE | Isolate selected execution and provide attestation evidence | Relies on hardware, firmware, trusted software, attestation policy, and relevant attack assumptions |
| Differential privacy | Bound how a defined release changes between neighboring datasets | Requires a valid mechanism, adjacency definition, and composition accounting; does not conceal raw inputs from a trusted curator |
| Secure aggregation | Reveal an allowed aggregate while protecting individual contributions under protocol assumptions | Does not inherently validate contributions or prevent aggregate and repeated-release leakage |

The DP and aggregation distinctions are developed in [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy) and [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation). ZK can validate a committed contribution, but the protocol must prove that this is the contribution actually aggregated.

## 2. What primary systems demonstrate

**CryptoNets** demonstrates neural-network prediction on encrypted inputs, returning encrypted predictions to the decryption-key holder. It uses leveled HE with computation complexity chosen in advance; encrypted inference need not require a fully homomorphic construction. Its network construction adapts computation to homomorphic operations. This is evidence for a particular encrypted-inference approach, not a claim that an arbitrary floating-point model can be encrypted unchanged or that encryption proves correct execution. [1]

**Gazelle** combines homomorphic linear algebra with garbled-circuit computation and switching between representations. Its security model is semi-honest: parties follow the protocol while attempting to infer additional information from their views. Its functionality also allows some network-structure leakage. A malicious server sending arbitrary messages is a different adversary, requiring a protocol with the corresponding guarantees. [2]

**CrypTFlow2** provides semi-honest two-party protocols with carefully specified fixed-point arithmetic, including comparisons and division. Its bitwise agreement claim concerns its specified cleartext execution, not unrestricted IEEE floating-point programs. Its alternatives for linear layers also demonstrate that communication, interaction, and numerical fidelity jointly shape the design. [3]

These papers motivate operator-specific hybrids. They do not provide interchangeable benchmark rankings: model architecture, security definition, preprocessing, hardware, bandwidth, and latency all affect a comparison. “MPC” alone likewise does not specify malicious security, fairness, or guaranteed output delivery. Even a protocol secure against malicious participants may permit an adversary to abort before honest participants receive outputs.

## 3. Homomorphic computation needs an integrity layer

An HE evaluator can transform a ciphertext into another ciphertext whose decryption represents an allowed computation. Correctness is conditional on valid parameters, supported arithmetic, and applicable noise or approximation bounds. Encrypted arithmetic is not a generic authenticated channel.

Microsoft SEAL explicitly documents that its ciphertexts are not authenticated and that successful loading or decryption does not establish their origin. Its security policy also does not promise circuit privacy: applications cannot assume that evaluator operands or computation are hidden merely because client inputs are encrypted. [4]

Consequently, distinguish three questions: Is the client's input confidential from the evaluator? Was the prescribed function evaluated on the prescribed ciphertext? What can the decryption-key holder learn about the evaluator's model? A ciphertext-evaluation proof can address the second without automatically answering the third. A private-model service may need additional circuit-privacy protection, malicious-query defenses, and an output-leakage analysis.

Avoid exposing decryption errors or intermediate decryptions as an unintended oracle. Define accepted ciphertext encodings, parameter validation, authorized keys, and failure behavior at the protocol boundary rather than relying on a library's deserializer as an authenticity check. [4]

## 4. Attestation identifies an environment under a policy

RFC 9334 separates attestation evidence, verification against appraisal policy, and a relying party's decision. A validly signed evidence object is therefore not, by itself, a sufficient deployment decision. [5] The policy must specify permitted software measurements or signers, relevant security versions, debug state, collateral validity, freshness, and acceptable platform status.

Intel's attestation profile includes application report data that can carry a nonce, hash, or key. [6] A proposed confidential-serving handshake should bind a fresh challenge and an enclave-generated session key to the evidence, then terminate the authenticated encrypted channel at the attested code. Otherwise a host can present acceptable evidence while arranging for secrets to be sent to an unrelated endpoint.

Attestation does not prove the measured program implements the intended mathematics. It also does not provide a blanket side-channel guarantee: Intel explicitly assigns enclave developers responsibility for relevant side-channel defenses. [7] Review secret-dependent access, logging, host calls, rollback, and persistence. Protecting memory during execution does not automatically protect plaintext exported to an external accelerator or diagnostic service.

A TEE may run a ZK prover, but this creates a concrete trust split: compromise of the execution environment can expose witnesses, while independently verified proof soundness can still reject outputs inconsistent with the constrained relation. That reasoning requires correctly isolated verification, uncompromised proof assumptions, and an adequately specified relation.

## 5. A proposed encrypted-input, verifiable-output protocol

Consider a deliberately small **public** integer model

$$
f(x_0,x_1)=2x_0+x_1^2.
$$

The goal is to hide client inputs from the server while verifying evaluation. Public model parameters avoid silently requiring circuit privacy. Use an exact-integer HE scheme with a fixed signed encoding; restrict inputs to $[-8,7]$ and choose plaintext parameters so the possible result range $[-16,78]$ has an unambiguous signed decoding. This bound concerns plaintext wraparound; ciphertext noise correctness needs a separate parameter analysis.

1. **Authorize the deployment.** Publish an authenticated descriptor containing the polynomial, encoding, HE parameters, evaluation algorithm, proof program, and verification-key identifier.
2. **Bind a request.** The client generates an HE key pair and required evaluation keys, encrypts the ordered features, and authenticates a request containing the deployment identifier, key identifiers, exact ciphertexts, nonce, and recipient context.
3. **Evaluate and prove.** The server computes $c_y=\mathrm{Eval}_{evk}(f,c_0,c_1)$ and proves that exact ciphertext computation under the authorized parameters. The public statement binds the input ciphertexts, evaluation-key digest, output ciphertext, deployment, and nonce. The witness may contain evaluation intermediates; it need not contain the client's plaintext or decryption key.
4. **Verify before accepting.** The client checks request binding, authorized verification key, and proof, then decrypts the accepted ciphertext using its retained secret key. For $(x_0,x_1)=(3,-2)$, the expected decoded result is $10$.

This proof authenticates evaluation on the submitted ciphertexts. It does not establish that arbitrary third-party ciphertexts encrypt in-range features. The client knows its own inputs; if server policy requires input validity against a malicious client, add a separate proof of valid encryption, range, and key consistency. If correctness depends on well-formed evaluation keys, that condition also belongs in validation or a suitable proof.

Proving HE evaluation may be expensive because polynomial arithmetic, modular reductions, key switching, and serialization all enter the relation. This example is an experimental specification, not an efficiency claim. It deliberately avoids asking a server to prove plaintext computation using plaintext it never receives.

## 6. Secure every transition and key lifecycle

Build an explicit inventory of where each secret is plaintext, encrypted, secret shared, or committed. Include preprocessing, key provisioning, conversion protocols, accelerator buffers, crash dumps, checkpoints, and final decryption. A conversion from HE to MPC must preserve the same value and context; matching dimensions or receiving two individually valid artifacts does not establish that linkage.

| Asset | Proposed lifecycle requirement |
|---|---|
| HE secret and evaluation keys | Bind parameters and ownership; separate decryption authority from evaluation capability; specify rotation and retained ciphertext access |
| MPC shares and preprocessing | Specify collusion assumptions, authenticated channels, and recovery; never reuse preprocessing intended for one-time use, such as multiplication triples |
| TEE session keys and evidence | Bind keys to fresh evidence and permitted policy; address updates, revocation, rollback, and termination |
| Proof keys and model commitments | Pin the intended program and model; control upgrades; distinguish public verification keys from any sensitive setup material |

Freshness must survive restarts. If an enclave can reload an old sealed counter, a nonce policy based only on that counter may permit replay. An external authenticated state service or another explicitly analyzed mechanism may be needed. No individual cryptographic component removes this state-management obligation.

## 7. Evaluate the composed system

Measure the actual protocol under its declared adversary. Report offline setup and preprocessing separately from per-request work; include communication rounds, bytes, network latency, client memory, ciphertext expansion, proof generation and verification, and TEE memory-pressure effects where applicable. State whether either party must remain online, which failures trigger abort, and what plaintext each participant learns.

For the reference protocol, compare decrypted results with exact arithmetic across boundary inputs, then test modified ciphertexts, switched keys, stale nonces, incorrect parameter sets, malformed encodings, and wrong outputs. Separately evaluate confidentiality assumptions and permitted leakage; passing functional tests cannot establish cryptographic privacy.

Choose a hybrid because its trust boundaries fit the application. A low-latency enclave service, an interactive two-party protocol, and a noninteractive encrypted request can have different operational value even before their throughput is compared. See [Verifiable Inference and Model Serving](Verifiable-Inference-and-Model-Serving), [Privacy and Threat Model](Privacy-and-Threat-Model), and [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

## Primary sources

[1]: https://proceedings.mlr.press/v48/gilad-bachrach16.html
[2]: https://www.usenix.org/conference/usenixsecurity18/presentation/juvekar
[3]: https://www.microsoft.com/en-us/research/wp-content/uploads/2020/08/CrypTFlow2.pdf
[4]: https://github.com/microsoft/SEAL/blob/main/SECURITY.md
[5]: https://www.rfc-editor.org/rfc/rfc9334.html
[6]: https://portal.trustauthority.intel.com/eat_profile.html
[7]: https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/linux-overview.html

1. Gilad-Bachrach et al. [CryptoNets][1]. ICML, 2016.
2. Juvekar, Vaikuntanathan, and Chandrakasan. [GAZELLE: A Low Latency Framework for Secure Neural Network Inference][2]. USENIX Security, 2018.
3. Rathee et al. [CrypTFlow2: Practical 2-Party Secure Inference][3]. CCS, 2020.
4. Microsoft SEAL. [Security policy][4]. Official project documentation.
5. Birkholz et al. [Remote ATtestation procedureS (RATS) Architecture][5]. Informational RFC 9334, 2023.
6. Intel. [Trust Authority Entity Attestation Token Profile][6]. Official documentation.
7. Intel. [Software Guard Extensions SDK for Linux overview][7]. Official documentation, including side-channel limitations.
