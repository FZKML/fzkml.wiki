# Privacy and Threat Model

**Purpose:** describe the threats and trust assumptions that a Federated Zero Knowledge Machine Learning system must make explicit. The controls below are a design and review framework; they are not a certification of the current FZKML implementation.

## 1. Start with the observer and the protected asset

“Private machine learning” is incomplete without naming what is protected, from whom, and during which operation. Raw records, individual updates, model weights, training membership, participant identities, and operational metadata are different assets. A protocol can protect one while exposing another.

For each release, write down the observer: another client, the aggregation service, an infrastructure administrator, a downstream model user, or the public. Include what that observer already knows and whether multiple actors may collude. A claim against an honest-but-curious server assumes it follows the protocol while analyzing what it sees. A malicious server may select adversarial tasks, give inconsistent inputs, omit clients, or abort strategically. These require different analyses.

The following table is a proposed threat inventory for an FZKML deployment:

| Asset or property | Example threat | Evidence or control to examine |
|---|---|---|
| Local training records | Compromised client or local training process | Endpoint isolation, access control, data handling |
| Individual updates | Coordinator examines plaintext gradients | Secure aggregation or another protected computation protocol |
| Training membership | Model user tests whether a record participated | Appropriate DP guarantee and release policy |
| Update validity | Participant submits an arbitrary vector | Proof of the precisely defined admissibility relation |
| Model integrity | Valid-looking contributions induce a backdoor | Data governance, robustness evaluation, bounded influence |
| Round integrity | Stale proof or incompatible model is accepted | Context binding, authenticated version identifiers, replay checks |
| Availability | Prover failures or selective dropout stall training | Explicit threshold, timeout, retry, and abort policies |
| Metadata | Logs reveal identities, sizes, or timings | Minimization, access restrictions, and retention limits |

## 2. Local data does not make updates harmless

Gradient reconstruction research demonstrates that observed gradients can reveal training examples under particular experimental conditions. The risk depends on the model, batch size, adversary information, and what is released; it is not a claim that every federated update is fully invertible. It is enough to reject “raw data never leaves the client” as a complete privacy argument. [1]

Membership inference is a distinct problem: an attacker may try to determine whether a particular record was used for training from model behavior. Such attacks can be relevant even when the training protocol concealed all individual updates. [2] Consequently, protecting transport, protecting aggregation inputs, and controlling the final model's information leakage are separate tasks.

For an illustrative federation of small laboratories, concealing each lab's update may still leave a released model that overfits rare examples. Repeatedly releasing aggregates for overlapping groups may also reveal information by differencing. The risk assessment must cover the entire sequence of observable outputs, rather than one message in isolation.

## 3. Secure aggregation has an explicit boundary

Secure aggregation aims to reveal an allowed aggregate while concealing individual contributions beyond what that result and the adversary's information imply. Practical protocols include mechanisms for participant dropout, with security dependent on specific collusion, authentication, and threshold assumptions. Those parameters belong in the deployment specification. [3]

An elementary example illustrates the boundary: if the released sum is $u_1+u_2+u_3$ and colluding participants disclose $u_2$ and $u_3$, the remaining contribution follows by subtraction. No encryption can make that mathematical consequence disappear while releasing the same exact sum. A cohort size alone is therefore an incomplete policy; the number and role of non-colluding contributors matter.

The surrounding learning protocol matters too. Pasquini and colleagues showed attacks that exploit inconsistent model inputs sent by a malicious server, exposing a composition failure between learning and aggregation rather than simply breaking the aggregation primitive. [4] A proposed FZKML design should bind proofs to an agreed task and model and enforce that agreement across clients. A model hash that each client checks only against its own private server message does not establish global consistency.

## 4. Differential privacy: protect a defined unit

A randomized mechanism $M$ is $(\varepsilon,\delta)$-differentially private if, for every pair of neighboring datasets $D,D'$ and measurable output event $A$,

$$
\Pr[M(D)\in A]\leq e^{\varepsilon}\Pr[M(D')\in A]+\delta.
$$

The definition limits changes in output probabilities when the specified protected unit changes. It does not assert that sensitive facts become unknowable or that an output is “anonymous.” Smaller privacy parameters generally express tighter bounds, but useful interpretation also requires the neighboring relation and mechanism. [5]

**Record-level DP** protects a record under the declared adjacency. **User-level DP** protects a person's full contribution; federated language modeling research gives a concrete example of this distinction. [6] In a cross-silo federation, a client may be an entire organization, so “client-level” is not necessarily “person-level.” If one person has records at several sites, a one-site guarantee does not automatically describe protection of that person's entire history.

For review, state whether adjacency adds/removes a unit or replaces it; define contribution bounds; explain who performs clipping and noise addition; and name every output covered by the mechanism. NIST's evaluation guidance emphasizes that the privacy unit, trust model, implementation, and surrounding system all affect the meaning of a DP claim. [7]

## 5. Clipping, weighting, and accounting

An illustrative bounded client contribution is:

$$
\bar{\Delta}_k=\Delta_k\min\left(1,\frac{C}{\lVert\Delta_k\rVert_2}\right),
$$

with the zero vector left unchanged. This ensures norm at most $C$. Clipping and calibrated noise are central ingredients of private gradient-based learning, but calibration must match the unit and sampling procedure. [8] A proof that a vector has bounded norm does not prove an entire DP mechanism is correct.

For a sum, adding or removing one vector with norm at most $C$ changes the sum by at most $C$. Replacing one bounded vector by another can change it by at most $2C$, by the triangle inequality. If the protocol applies a weight $a_k$ afterward, the actual contribution is $a_k\bar{\Delta}_k$; its bound must include that weight. These elementary calculations explain why copying a noise multiplier from another system can be wrong.

For an average or weighted average, sensitivity must also account for the denominator. If cohort size, example counts, or weights change under the neighboring relation, analyze the complete ratio and any disclosed count. The sum bounds $C$ and $2C$ cannot simply be reused for a release with a variable denominator. A fixed public normalization or a separately justified sensitivity analysis is required.

Repeated rounds and additional data-dependent releases accumulate privacy cost. Rényi DP provides a framework for analyzing composition and converting a composed guarantee to an $(\varepsilon,\delta)$ statement. [9] An operational privacy ledger should therefore account for the actual sampling, noise, queries, retries that produce observable releases, validation statistics, and any privacy-relevant adaptive decisions. The ledger is a proposed implementation requirement, not evidence that a specific accountant is correct.

## 6. Who adds the noise?

| Arrangement | Trust question |
|---|---|
| Central DP | Who can see the unnoised input or aggregate before release? |
| Local DP | Does each transmitted client report satisfy the claimed guarantee on its own? |
| Distributed DP with secure aggregation | How many honest noise contributors remain after dropout and collusion? |

Distributed DP can combine client-generated noise with secure aggregation so that a server receives a noisy aggregate. The discrete Gaussian work of Kairouz, Liu, and Steinke analyzes discretization and modular arithmetic as part of this mechanism; these numerical details are not interchangeable with ideal real-valued Gaussian noise. [10]

For a proposed FZKML design, distinguish **executing a sampler** from **obtaining trustworthy randomness**. A proof may show that a deterministic sampler used a particular committed seed. It does not establish that an adversarial prover chose that seed without bias, did not try many seeds, or kept required randomness secret. The protocol must specify the entropy source, commitment timing, abort behavior, and which parties can influence or learn the noise. Publishing the exact seed may permit noise subtraction, defeating its purpose. This is a compositional design concern, not a claim that every proof system exposes seeds.

## 7. What zero knowledge can and cannot certify

Zero knowledge limits the additional information disclosed by a proof about its witness, relative to its public statement. Soundness prevents convincing a verifier of an invalid statement within the proof system's security model. A proof can establish a relationship among committed inputs, a computation, and an output; the security claim depends on that relationship. [11]

For example, a proposed statement might bind an update to the agreed model, prove a norm bound, and bind the resulting vector to the protected aggregation message. It would not establish that patient records are genuine, labels are accurate, consent exists, or the training procedure is robust unless those claims are separately represented and grounded in trusted evidence.

Model poisoning research demonstrates that malicious participants can introduce targeted backdoors through their contributions. [12] Proving compliance with a restricted computation may remove some attack paths, but valid computation on adversarially chosen data can remain harmful. The appropriate response is to state which attack the proof excludes and test the residual attacks.

## 8. Turn the threat model into acceptance cases

The following are proposed review cases for an implementation:

- Reject a proof for the wrong model, round, task, participant authorization, or aggregation context.
- Reject a malformed or out-of-range contribution before it enters the accepted cohort.
- Abort or apply a pre-analyzed recovery path when collusion or dropout assumptions no longer hold.
- Verify that the vector proved valid is the vector actually aggregated.
- Ensure logs, traces, and failure messages do not disclose witnesses, noise seeds, plaintext updates, or private records.
- Test poisoning, membership inference, and reconstruction under explicitly recorded attacker access, while recognizing that empirical attack failure is not a proof of privacy.
- Record which outputs consume privacy budget and prevent an unauthorized extra release.

A useful release statement names the protected unit, observer, accepted leakage, trust assumptions, proof relation, implementation versions, and remaining limitations. That makes the guarantee reviewable by another team and prevents broad labels such as “zero knowledge” from hiding unresolved design choices.

## Continue reading

- [Federated Learning Foundations](Federated-Learning-Foundations)
- [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle)
- [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics)
- [Wiki home](Home)

## References

[1]: https://arxiv.org/abs/1906.08935
[2]: https://arxiv.org/abs/1610.05820
[3]: https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/
[4]: https://arxiv.org/abs/2111.07380
[5]: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
[6]: https://arxiv.org/abs/1710.06963
[7]: https://csrc.nist.gov/pubs/sp/800/226/final
[8]: https://arxiv.org/abs/1607.00133
[9]: https://arxiv.org/abs/1702.07476
[10]: https://proceedings.mlr.press/v139/kairouz21a.html
[11]: https://crypto.stanford.edu/~dabo/cryptobook/
[12]: https://proceedings.mlr.press/v108/bagdasaryan20a.html

1. Zhu, Liu, and Han, [Deep Leakage from Gradients][1], NeurIPS, 2019.
2. Shokri et al., [Membership Inference Attacks against Machine Learning Models][2], IEEE S&P, 2017.
3. Bonawitz et al., [Practical Secure Aggregation for Privacy-Preserving Machine Learning][3], CCS, 2017.
4. Pasquini, Francati, and Ateniese, [Eluding Secure Aggregation in Federated Learning via Model Inconsistency][4], CCS, 2022.
5. Dwork and Roth, [The Algorithmic Foundations of Differential Privacy][5], 2014.
6. McMahan et al., [Learning Differentially Private Recurrent Language Models][6], ICLR, 2018.
7. NIST, [SP 800-226: Guidelines for Evaluating Differential Privacy Guarantees][7], 2025.
8. Abadi et al., [Deep Learning with Differential Privacy][8], CCS, 2016.
9. Mironov, [Rényi Differential Privacy][9], IEEE CSF, 2017.
10. Kairouz, Liu, and Steinke, [The Distributed Discrete Gaussian Mechanism for Federated Learning with Secure Aggregation][10], ICML, 2021.
11. Boneh and Shoup, [A Graduate Course in Applied Cryptography][11], especially the zero knowledge chapters.
12. Bagdasaryan et al., [How To Backdoor Federated Learning][12], AISTATS, 2020.
