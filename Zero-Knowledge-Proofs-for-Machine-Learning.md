# Zero-Knowledge Proofs for Machine Learning

> **Scope:** Conceptual foundations and a proposed design vocabulary for FZKML. Examples describe what a protocol could prove; they do not assert that the repository implements these capabilities.

## Why a proof belongs in federated learning

Federated training moves computation to participants holding data. This creates an integrity question: when a participant sends a model update, what evidence connects that update to the agreed computation? A zero-knowledge proof can let a verifier check a precisely defined relationship while keeping the private values used to establish it hidden. The original definition concerns what a verifier learns from the proof, beyond what follows from the statement itself. It does not promise that the statement, output, or surrounding application reveals nothing. [1]

For FZKML, a useful objective is therefore **verifiable computation over private inputs**. The proof may establish that an update follows a specified learning rule, that a hidden vector satisfies a norm bound, or that an inference used an approved model. Each is a different statement with a different cost and security meaning.

## Statements, witnesses, and verification

Write a computation as a relation:

$$
R(x,w)=1.
$$

Here, $x$ contains the public inputs and $w$ is the private witness. A prover generates $\pi=\operatorname{Prove}(pk,x,w)$; a verifier evaluates $\operatorname{Verify}(vk,x,\pi)$. Depending on the construction, parameter generation produces proving and verification material. The verifier must already know which verification key is authorized for which statement. Accepting a key supplied freely by the prover would detach the proof from the intended policy. [2]

Three properties answer different questions:

| Property | Meaning | Practical interpretation |
|---|---|---|
| Completeness | Honest proofs for valid witnesses are accepted | Correct participants can complete the protocol |
| Soundness | False statements cannot be accepted, except with the scheme's bounded failure probability | A malicious prover cannot ordinarily fabricate compliance with the encoded relation |
| Zero knowledge | The proof reveals no additional witness information beyond the permitted statement, under the scheme's definition | Witness privacy is a property of the proof transcript |

Many deployed systems are **arguments**, whose soundness relies on computational assumptions. An argument of knowledge additionally formalizes possession of a witness through an extraction definition. These distinctions matter when selecting a construction, although user interfaces often call all of them “proofs.” [1], [2]

## A proposed FZKML update statement

Consider an institution participating in round $t$. A design could publish:

$$
x=(\mathsf{job},t,h_{\mathrm{policy}},h_{\mathrm{model}},C_D,C_U).
$$

The witness could contain local records $D$, model parameters $\theta_t$, update $u$, and commitment randomness. A relation might require:

$$
\begin{aligned}
C_D&=\operatorname{Com}(D;r_D),\\
H(\operatorname{Encode}(\theta_t))&=h_{\mathrm{model}},\\
u&=\operatorname{Train}_{\mathrm{policy}}(\theta_t,D),\\
C_U&=\operatorname{Com}(u;r_U),\\
\operatorname{Bounded}(u,\mathrm{policy})&=1.
\end{aligned}
$$

This is an illustrative relation, not a complete protocol. Its commitments, serialization, bounded arithmetic, training semantics, and authorized policy all need exact definitions. If the policy permits stochastic training, the witness and relation must specify how randomness is obtained and used. A freely chosen seed proves only that the computation followed that seed; it does not establish unbiased sampling.

The job and round identifiers also need an application binding. They can enter a domain-separated commitment or a proved transcript digest checked by the verifier. Simply attaching unused metadata to a proof does not establish that the intended computation consumed it. The receiver must reject already accepted participant-round submissions and confirm that this statement belongs to the active round.

### What this example would establish

If the construction is sound and correctly implemented, an accepted proof establishes existence of values satisfying the relation. It would connect a committed update to the committed data and specified model computation.

It would **not** establish that those records reflect real events, are representative, were lawfully collected, or contain honest labels. Those properties require additional evidence and governance. Even a perfectly computed update can damage generalization when the input data are poisoned or unrepresentative. This is an immediate limit of the example relation: it contains no predicate proving those external facts.

## Commitments connect the hidden objects

A commitment lets a participant fix a value while revealing it later, or prove properties about it without opening it. Binding prevents changing the committed value; hiding prevents learning it from the commitment. A plain deterministic hash of a small or predictable value is vulnerable to candidate enumeration and is not automatically a hiding commitment.

A classic Pedersen commitment has the form $C=g^m h^r$ in a suitable prime-order group. Random blinding gives hiding, while binding depends on the discrete-log assumption and on nobody knowing the relation between the generators. Real tensor commitments additionally need an unambiguous encoding and a reviewed construction for multiple values. [3]

For a federated design, the crucial engineering question is whether **the same update** appears in every component. If a client proves a property of $u$ but submits a different value into secure aggregation, the proof protects the wrong object. A complete composition must connect the committed vector to the encrypted, masked, or shared contribution under the chosen aggregation protocol. Commitment equality alone does not create that linkage across arbitrary encryption schemes.

## Training, inference, aggregation, and evaluation

| Proof scope | Example statement | Remaining boundary |
|---|---|---|
| Inference | A committed model produced this output for this input | Does not prove how the model was trained |
| Local training | Specified training steps map an initial state to an update | Data provenance and sampling may remain assumptions |
| Aggregation | The authorized contributions produce the new model under the aggregation rule | Requires a defined accepted roster and contribution linkage |
| Evaluation | A committed model achieves a metric on a specified evaluation set | Does not establish future performance or representativeness |

zkCNN studies proofs of CNN predictions and accuracy while keeping model information private. Its results illustrate a particular model family and proof design, not a universal cost for all inference workloads. [4]

zkDL studies proofs of deep-learning training, including specialized treatment of ReLU and backpropagation. This is a broader computational obligation than proving a forward pass: optimizer state, intermediate activations, and multiple updates become part of the training relation. Its reported results belong to the paper's experimental setting and cannot be transferred directly to a distributed deployment. [5]

An economical FZKML research sequence could begin with proving a small update bound, proceed to a fixed model inference, and then attempt a complete local training step. This is a proposed development strategy: each stage isolates a different correctness and performance risk.

## Choosing a proof system

“SNARK,” “STARK,” and “recursive proof” are not complete specifications. Backend commitments, arithmetic representation, setup, security parameters, and zero-knowledge configuration must be recorded.

| Construction or family | Useful characteristic | Design question |
|---|---|---|
| Groth16 | Very small pairing-based proofs and succinct verification | Can the project manage circuit-specific setup and its artifacts? [2] |
| Original PLONK | Universal, updatable structured reference string | Who validates the ceremony and capacity of the SRS? [6] |
| STARK constructions | Transparent setup with hash-based approaches | What are the concrete proof size, prover memory, and security parameters? [7] |
| Bulletproofs | No trusted setup; useful range-proof machinery | Is verification cost acceptable for the intended statement size? [8] |
| Folding and IVC | Incrementally accumulate computation claims | What final compression and zero-knowledge layers are required? [9] |

Universal setup still has assumptions; it does not mean no setup. Transparent setup removes a particular secret-parameter trust requirement, not trust in implementation correctness. “PLONKish” describes an arithmetization family and does not identify one commitment backend or setup model. A post-quantum claim must cover the actual complete construction, including commitments, signatures, and any wrapper proof; the name STARK alone cannot certify the entire application. [6], [7]

## Recursion makes history checkable, not free

Incrementally verifiable computation can carry evidence that a sequence of state transitions has been performed. Nova develops folding as a way to combine relation instances, with a separate construction for succinct zero-knowledge proofs. Folding, recursion, compression, and zero knowledge are related but distinct layers. [9]

For the proposed federated setting, a state could contain the previous model commitment, accepted roster digest, round identifier, and policy digest. Each transition must prove that the next state follows from the previous state. If a transition omits the roster, recursion faithfully accumulates an incomplete claim.

Proof compression also does not eliminate the underlying witness computation or guarantee data availability. An auditor may verify a compact claim while still being unable to reproduce training, obtain the committed model, or recover missing artifacts. Retention, access permissions, and availability require explicit operational design.

## Questions every proof specification should answer

1. What exact relation does verification establish?
2. Which inputs are public, committed, encrypted, or private?
3. How are model, policy, tenant, job, and round bound to the statement?
4. Which numerical semantics are proved?
5. What links the proved update to the transmitted contribution?
6. What external facts remain trusted or separately attested?
7. Which setup, assumptions, versions, and security parameters apply?
8. Which negative tests demonstrate rejection of substituted or malformed artifacts?

Continue with [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) and [Privacy and Threat Model](Privacy-and-Threat-Model).

## Primary sources

1. Goldwasser, Micali, and Rackoff. *The Knowledge Complexity of Interactive Proof Systems* (1989). [Paper](https://crypto.cs.mcgill.ca/~crepeau/COMP647/2007/TOPIC02/GMR89.pdf).
2. Groth. *On the Size of Pairing-based Non-interactive Arguments* (2016). [Paper and metadata](https://eprint.iacr.org/2016/260).
3. Pedersen. *Non-Interactive and Information-Theoretic Secure Verifiable Secret Sharing* (CRYPTO 1991). [Paper](https://www.cs.cornell.edu/courses/cs754/2001fa/129.PDF).
4. Liu, Xie, and Zhang. *zkCNN: Zero Knowledge Proofs for Convolutional Neural Network Predictions and Accuracy* (CCS 2021). [Paper and metadata](https://eprint.iacr.org/2021/673).
5. Sun, Bai, Li, and Zhang. *zkDL: Efficient Zero-Knowledge Proofs of Deep Learning Training* (2023). [Paper](https://arxiv.org/abs/2307.16273).
6. Gabizon, Williamson, and Ciobotaru. *PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive arguments of Knowledge* (2019). [Paper and metadata](https://eprint.iacr.org/2019/953).
7. Ben-Sasson, Bentov, Horesh, and Riabzev. *Scalable, transparent, and post-quantum secure computational integrity* (2018). [Paper and metadata](https://eprint.iacr.org/2018/046).
8. Bünz, Bootle, Boneh, Poelstra, Wuille, and Maxwell. *Bulletproofs: Short Proofs for Confidential Transactions and More* (2018). [Authors' project page](https://crypto.stanford.edu/bulletproofs/).
9. Kothapalli, Setty, and Tzialla. *Nova: Recursive Zero-Knowledge Arguments from Folding Schemes* (2021; CRYPTO 2022, revised 2024). [Paper and metadata](https://eprint.iacr.org/2021/370).

[1]: https://crypto.cs.mcgill.ca/~crepeau/COMP647/2007/TOPIC02/GMR89.pdf
[2]: https://eprint.iacr.org/2016/260
[3]: https://www.cs.cornell.edu/courses/cs754/2001fa/129.PDF
[4]: https://eprint.iacr.org/2021/673
[5]: https://arxiv.org/abs/2307.16273
[6]: https://eprint.iacr.org/2019/953
[7]: https://eprint.iacr.org/2018/046
[8]: https://crypto.stanford.edu/bulletproofs/
[9]: https://eprint.iacr.org/2021/370
