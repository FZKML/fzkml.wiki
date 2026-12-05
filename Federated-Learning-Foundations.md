# Federated Learning Foundations

**Purpose:** explain the learning problem that Federated Zero Knowledge Machine Learning (FZKML) must solve before adding cryptographic verification. This page describes research foundations and design considerations; it does not claim that particular algorithms or guarantees are implemented in the repository.

## 1. What is being federated?

Federated learning (FL) coordinates training across participants that retain their training datasets locally. A participant may be a phone, a hospital, a company, or another administrative domain. Instead of collecting every raw record in one training database, the system exchanges information needed to improve a shared model. FedAvg, the foundational model averaging algorithm, alternates local training with aggregation of client updates. Keeping records local changes the data flow; it does not, by itself, establish a formal privacy guarantee. [1] [2]

The useful question is therefore not simply “Can we avoid uploading the dataset?” It is “Can independently controlled participants improve a model while revealing only authorized information and producing evidence for the operations that others need to trust?” FZKML adds this verification question to the statistical and distributed systems problems of FL.

Consider a hypothetical manufacturing federation. Several factories want a model that predicts equipment faults, but their sensor histories reveal commercially sensitive operations. Each factory could train locally and contribute an update. A verification layer could establish that an update obeys agreed arithmetic and bounds. The federation would still need to decide which machines are represented, how labels are generated, who may participate, and whether the resulting model is useful at every factory. These are separate responsibilities.

## 2. Different federations require different protocols

| Dimension | Meaning | Consequence for design |
|---|---|---|
| Cross-device | Many devices, often with intermittent participation | Scheduling, bandwidth, power, and dropout matter |
| Cross-silo | A smaller set of organizations with persistent identities | Governance, incompatible data practices, and organizational trust matter |
| Horizontal partition | Participants have different records with compatible features | A shared local training procedure may be possible |
| Vertical partition | Participants hold different features about overlapping entities | Entity alignment and protected joint computation require a different protocol |
| Personalized learning | Some parameters or decisions remain participant specific | A single global model may not be the final product |

These categories describe different axes, rather than competing algorithms. Cross-silo participants may hold horizontal or vertical partitions. The broad FL literature distinguishes these settings because their assumptions and failure modes differ. [2] For an initial FZKML experiment, explicitly choosing one setting is more useful than claiming a protocol works for every federation.

## 3. The optimization problem

Let participant $k$ hold dataset $D_k$ with $n_k$ examples. Let $w$ denote model parameters, and let $\ell(w;x,y)$ be the loss on one example. Define a local objective:

$$
F_k(w)=\frac{1}{n_k}\sum_{(x,y)\in D_k}\ell(w;x,y).
$$

A federation can choose a global objective:

$$
F(w)=\sum_{k=1}^{K}p_kF_k(w),\qquad p_k\geq0,\quad\sum_{k=1}^{K}p_k=1.
$$

The weights encode whose errors count. Choosing $p_k=n_k/\sum_jn_j$ gives equal weight to records. Choosing $p_k=1/K$ gives equal weight to participants. Neither choice is automatically fair: one organization may serve a much larger population; another may represent a rare but important operating condition. A protocol should publish the weighting rule and the rationale behind it.

In a basic FedAvg round, selected clients $S_t$ start from the same model $w_t$, train locally, and return $w_{t,k}$. One common update is:

$$
w_{t+1}=\sum_{k\in S_t}\frac{n_k}{\sum_{j\in S_t}n_j}w_{t,k}.
$$

Equivalently, clients return deltas $\Delta_{t,k}=w_{t,k}-w_t$, and the server adds their weighted average. This formula describes a sample-size-weighted round, not a guarantee that arbitrary client sampling yields an unbiased optimizer for every desired population objective. [1]

For example, suppose three participating sites have accepted weights 100, 300, and 600, with one-coordinate deltas 0.2, −0.1, and 0.05. The weighted delta is:

$$
0.1(0.2)+0.3(-0.1)+0.6(0.05)=0.02.
$$

The arithmetic is easy to verify. Whether those weights are justified is a different question. If a participant can invent a larger record count, it can acquire greater influence without violating the averaging equation. A proposed FZKML protocol should consequently specify how weights are authorized, bounded, and bound to the submitted contribution.

## 4. A training round is a contract

The following is a proposed decomposition for reasoning about a round, rather than a statement of current implementation:

1. **Define the task.** Fix the model format, feature schema, loss, optimizer, local work limit, numeric representation, privacy parameters, and acceptance policy.
2. **Choose participants.** Record eligibility and sampling rules, the minimum viable cohort, deadlines, and how unavailable participants are handled.
3. **Distribute a common starting point.** Clients receive an authenticated task and model identifier. A shared digest helps bind everyone to the intended model, but agreement also needs an enforcement mechanism.
4. **Execute locally.** Each participant validates its inputs, runs the specified computation, and prepares the protected contribution and any required evidence.
5. **Validate and aggregate.** Check evidence, identity, freshness, and consistency before accepting the contribution into the committed cohort.
6. **Evaluate and release.** Publish only the authorized result and diagnostics. Record the evidence needed to reproduce the decision and decide whether another round may run.

Ordering matters. If validation excludes participants after noise calibration or secure aggregation setup, the actual cohort may no longer satisfy the original privacy assumptions. If a timeout silently changes which updates count, the measured algorithm differs from the declared algorithm. Treating these transitions as part of the protocol makes such differences visible.

## 5. Why heterogeneous data changes learning

Non-identically distributed data means participants need not represent the same population. Factories may use different machines; hospitals may see different conditions; language users may have different vocabularies. Unequal quantities, changing labels, missing features, and differences in acquisition practices can coexist. A high global average score can conceal a poor result at an underrepresented participant.

Local training also changes the optimization path. Increasing local steps can reduce communication but allows participant models to move farther toward their own objectives. FedProx studies this difficulty by adding a proximal penalty to local optimization, discouraging excessive departure from the broadcast model. Its convergence results depend on the assumptions in that work, so the method should be evaluated against the actual federation rather than adopted as a universal remedy. [3]

SCAFFOLD addresses client drift with control variates that correct local updates. This adds state and communication requirements that a verifiable implementation would need to encode and authenticate. [4] The engineering inference is straightforward: selecting a more elaborate optimizer changes the statement being proved. Cryptographic verification cannot restore the statistical guarantees of an optimizer whose assumptions do not hold.

## 6. What the privacy and verification layers contribute

| Layer | Intended contribution | Question still requiring an answer |
|---|---|---|
| Federated learning | Moves training to distributed datasets | What information do updates and outputs disclose? |
| Secure aggregation | Hides individual contributions beyond the allowed aggregate under stated assumptions | What can the aggregate reveal, and who may collude? |
| Differential privacy | Limits how much a defined protected unit influences observable releases | What is the protected unit and cumulative privacy budget? |
| Zero knowledge | Hides the witness beyond what the public statement reveals | Is the statement itself safe and sufficient? |
| Proof soundness | Makes false statements difficult to convince a verifier of, under the proof system's assumptions | Does the statement capture the intended computation? |

Secure aggregation is a concrete cryptographic functionality, not a general promise that learned models reveal no private information. [5] Differential privacy formalizes the change in output distributions when a protected contribution changes. [6] Zero knowledge concerns what a proof reveals about its witness; soundness concerns accepting invalid statements. These properties are complementary. [7]

This separation also explains why proving a gradient calculation is not the same as proving “the client is honest.” A participant can correctly run a permitted algorithm on misleading labels. A calculation can be valid while its training data is unrepresentative. The verifier can enforce only the relation and external attestations it actually checks.

## 7. A practical experiment design

For a first controlled study, use synthetic or appropriately licensed public data partitioned into reproducible participant datasets. Specify both a balanced partition and a deliberately heterogeneous partition. Compare local-only models, a pooled research baseline where permitted, ordinary FL, and the same FL procedure with the proposed privacy and proof mechanisms.

Record accuracy, calibration, performance at each participant, convergence versus communication rounds, wall-clock time, bytes exchanged, client completion rate, proof generation time, proof verification time, and peak memory. Keep the optimizer and data partition constant when measuring cryptographic overhead; otherwise it becomes unclear which change caused the difference.

Also test a cohort where slower participants systematically contain rare examples. If a deadline repeatedly excludes them, faster rounds may produce a worse population model. This is a proposed evaluation scenario, not a claim that any specific FZKML implementation exhibits that behavior.

The decision to add ZK should name the dispute it resolves: an out-of-range update, an unauthorized model, a fabricated aggregation, a mismatched commitment, or another precise claim. That decision provides a measurable acceptance criterion and prevents proof generation from becoming an expensive operation with an unclear purpose.

## Continue reading

- [Privacy and Threat Model](Privacy-and-Threat-Model)
- [Zero Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning)
- [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation)
- [Wiki home](Home)

## References

[1]: https://proceedings.mlr.press/v54/mcmahan17a.html
[2]: https://arxiv.org/abs/1912.04977
[3]: https://arxiv.org/abs/1812.06127
[4]: https://proceedings.mlr.press/v119/karimireddy20a.html
[5]: https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/
[6]: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
[7]: https://crypto.stanford.edu/~dabo/cryptobook/

1. McMahan et al., [Communication-Efficient Learning of Deep Networks from Decentralized Data][1], AISTATS, 2017. Foundational FedAvg formulation.
2. Kairouz et al., [Advances and Open Problems in Federated Learning][2], 2021 version. Taxonomy and open challenges.
3. Li et al., [Federated Optimization in Heterogeneous Networks][3], MLSys, 2020. FedProx.
4. Karimireddy et al., [SCAFFOLD: Stochastic Controlled Averaging for Federated Learning][4], ICML, 2020. Client drift correction.
5. Bonawitz et al., [Practical Secure Aggregation for Privacy-Preserving Machine Learning][5], CCS, 2017.
6. Dwork and Roth, [The Algorithmic Foundations of Differential Privacy][6], 2014.
7. Boneh and Shoup, [A Graduate Course in Applied Cryptography][7], especially the chapters on zero knowledge.
