# Poisoning Resistance and Robust Learning

[Home](Home) · [Privacy and Threat Model](Privacy-and-Threat-Model) · [Federated Learning Foundations](Federated-Learning-Foundations)

> **Scope:** A conceptual research framework for a future FZKML robustness study. The proposed controls and experiments are not claims that the project already prevents poisoning, detects malicious clients, or provides Byzantine resilience.

## 1. Define the failure before selecting a defense

A Byzantine participant may send arbitrary messages, coordinate with other participants, withhold work, or deviate from the training procedure. Statistical heterogeneity is different: honest clients can return different updates because their populations, labels, or operating conditions differ. Treating every distant vector as malicious can discard the information the federation was created to learn from.

The FL literature distinguishes heterogeneous data and systems behavior as central challenges. [1] Robustness research adds an adversary model to that setting. It should specify what an attacker controls, what it knows, which rounds it can influence, and whether it wants broad degradation or a targeted failure.

For a proposed experiment, separate four attack surfaces:

| Surface | Attacker's capability | Relevant question |
|---|---|---|
| Data poisoning | Alter local examples or labels | Can valid training on bad data harm the global model? |
| Model poisoning | Submit a chosen update | Which vectors are admissible and how much influence can they have? |
| Protocol manipulation | Replay, substitute, omit, or equivocate | Are artifacts bound to one authorized round and roster? |
| Infrastructure compromise | Read secrets or alter the verifier | Which trust boundary has failed? |

These surfaces overlap but do not share one complete remedy.

## 2. A norm bound limits magnitude, not intent

Suppose an accepted update satisfies $\lVert u_k\rVert_2\leq C$. That constraint excludes very large vectors. It says nothing about whether a bounded vector improves the intended objective, harms a minority class, or encodes a backdoor.

An elementary example makes the distinction precise. If the honest gradient is $g=(1,0)$, both $u=(1,0)$ and $v=(-1,0)$ have norm one. In a gradient-descent convention, stepping along $-u$ and $-v$ moves in opposite directions. Both pass the same norm proof. For a fixed denominator and nonnegative weights, replacing one bounded vector by another changes the weighted aggregate by at most $2a_kC/W_0$; that is an influence bound, not a guarantee of harmlessness.

RoFL investigates privacy-preserving input validation, including norm constraints, and explains why such constraints mitigate particular attack classes while leaving deeper integrity difficulties. [2] The appropriate FZKML claim would identify the excluded vectors and measured residual attacks, rather than state “norm proofs prevent poisoning.”

Weights and identities belong in the same analysis. A small vector with an unbounded weight can dominate aggregation. Many bounded submissions controlled by one adversary can accumulate large influence.

## 3. Robust aggregators have conditional guarantees

Krum scores each submitted vector using distances to a prescribed number of neighboring vectors and selects a low-scoring candidate. Its original model assumes a reliable server, independently and identically distributed honest gradient estimates with the intended mean, bounds on the number of Byzantine workers, and additional moment and signal-to-noise conditions. The familiar requirement $n>2f+2$ is not the entire theorem. [3]

For a cohort of ten clients with an assumed upper bound of two Byzantine clients, the count condition holds. If only six contributions remain and both adversaries are still present, it no longer holds. This hypothetical count check does not establish the remaining statistical assumptions; it shows why dropout can change a theorem's applicability.

Coordinate-wise trimmed mean discards a chosen fraction of the largest and smallest values in each coordinate, then averages the remainder. Yin and colleagues analyze it under a distributed statistical model with explicit regularity and tail assumptions. Their trimming fraction must cover the assumed Byzantine fraction while remaining below one half; some guarantees additionally require strong convexity, and the trimmed-mean analysis assumes sub-exponential coordinate gradients. [4]

Neither result automatically transfers to highly heterogeneous multi-step client updates, private-noise perturbations, or a different weighting rule. A proof that an aggregator was computed exactly proves its arithmetic. It does not prove that honest updates follow the distribution assumed by its convergence theorem.

## 4. Secure aggregation changes which defenses are available

A server that receives only a sum cannot generally reconstruct the individual distances or coordinate orderings needed by Krum or trimmed mean. Concealing updates and inspecting them are distinct computation requirements. General protected computation can support more than summation, but it requires a protocol for the chosen function and a new performance and leakage analysis.

EIFFeL formalizes secure aggregation of verified updates, showing that input integrity checks and update privacy can be combined under a specified protocol. [5] This supports a design direction, not the inference that arbitrary existing robust aggregators can be inserted into any secure-sum implementation without changes.

Three proposed architectures are worth comparing:

| Architecture | What it can establish | Remaining question |
|---|---|---|
| Secure sum plus proofs of local predicates | Contributions satisfy checked bounds or relations | Are those predicates sufficient for the target attack? |
| Protected computation of a robust rule | The chosen nonlinear rule runs over protected inputs | What are its leakage, collusion, numerical, and availability assumptions? |
| An authorized trusted evaluation service | Updates meet a stated validation procedure | Is its dataset representative, protected, and independent of the attacker? |

In every case, bind the checked vector to the vector actually aggregated. Also analyze the disclosure of acceptance flags, distances, norms, or rejected-client identities. A defense can improve integrity while adding new privacy leakage.

## 5. A malicious coordinator is a separate threat

A client-side defense may assume that the coordinator distributes the same model, enforces the same rule for everyone, and includes the promised roster. A malicious coordinator can violate those assumptions without submitting any poisoned client update.

Model-inconsistency research demonstrates how adversarial server inputs can undermine the intended privacy of a federated protocol composed with secure aggregation. [6] For a proposed FZKML design, authenticate the task and policy, enforce agreement on model and roster digests, bind accepted contributions to that context, and provide evidence for the resulting transition.

A server signature establishes which key signed a message; it does not show that all recipients received the same message. A proof of an aggregate likewise needs an independently authorized input set. Otherwise the server may correctly prove an aggregate over a selectively chosen cohort. Availability and censorship guarantees require their own assumptions.

## 6. Eligibility and Sybil resistance affect the adversary budget

Robustness parameters count adversarial influence under a declared participation model. If one actor can cheaply create identities, a bound such as “at most two bad clients” may have no operational justification.

FoolsGold studies targeted Sybil poisoning and uses similarity in client contributions to reduce the influence of coordinated attackers. [7] Similarity is evidence within its attack model, not an identity oracle: honest clients can legitimately share a population or task, while adversaries may diversify behavior.

A proposed cross-silo federation could combine institution enrollment, authenticated keys, limits on concurrent identities, weight caps, and an auditable revocation policy. Each mechanism should state what it costs an attacker to acquire additional influence. Key rotation must not silently reset limits or reputation. Avoid claiming that authentication alone ensures independent participants or honest data.

## 7. Evaluate adaptive backdoors as well as clean accuracy

Backdoor attacks aim for attacker-chosen behavior on a target condition while preserving acceptable performance on ordinary inputs. Bagdasaryan and colleagues demonstrate model-replacement attacks and strategies that incorporate defense evasion into the attack objective. [8] Fang and colleagues further show that attacks tailored to several Byzantine-robust methods can substantially degrade learned models in their experiments. [9]

A robustness evaluation should therefore report clean utility and attack success separately, identify the tested target condition, and disclose the adversary's knowledge of the defense. Include persistence after the adversary stops participating. A defense tested only against extreme random vectors has not been evaluated against a participant optimizing within its admissible region.

Use isolated synthetic or authorized public datasets and a controlled experimental harness. The purpose is to measure a defined model failure, not to expose a real service to adversarial traffic.

## 8. False rejection and unequal impact are first-class outcomes

Construct a hypothetical federation with one honest minority population whose gradients are consistently different. A distance-based filter may repeatedly suppress that client. The resulting global score can improve while the minority population's error rises. This is a research scenario derived from the mismatch between population diversity and similarity-based filtering; it is not an asserted result for FZKML.

Measure false rejection by participant, population, and update magnitude, alongside false acceptance of adversarial contributions. Record participation after timeouts and proof failures: a computationally expensive validation rule may disproportionately exclude weaker devices. Report per-group calibration and error where the data supports reliable estimates, with uncertainty and privacy controls for small groups.

Reducing a threshold can simultaneously lower attacker influence, suppress legitimate learning, and change DP sensitivity. Tune and evaluate these effects jointly while accounting for any private validation queries. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 9. A concrete research program

The following experiments are proposed additions to an FZKML study, not completed results:

1. **Constraint boundary:** compare unrestricted averaging, bounded updates, and bounded weighted contributions. Verify that out-of-policy vectors are rejected and measure attacks that remain in-policy.
2. **Heterogeneity sweep:** compare balanced, label-skewed, quantity-skewed, and minority-population partitions. Keep attacker fraction fixed while measuring honest rejection and group utility.
3. **Adaptive attack comparison:** test a simple baseline, a targeted backdoor, and a defense-aware bounded attack under documented knowledge and compute budgets.
4. **Protocol composition:** submit a valid proof for one vector and a protected contribution for another; require rejection before release. Test roster substitution and model equivocation separately.
5. **Dropout and Sybil pressure:** vary accepted cohort size and adversarial identity concentration, including cases outside the defense theorem's assumptions. Label those cases explicitly.
6. **Cost and leakage:** measure proof time, protected aggregation cost, failure rates, acceptance information, and any effect of privacy noise on detection and utility.

Predeclare what would falsify the proposed defense. Retain unsuccessful attacks and successful counterexamples, together with seeds, partitions, versions, and confidence intervals. A useful result might be that a bounded proof excludes one attack class at acceptable cost while another class remains open. That narrower result is reproducible and gives the next experiment a clear purpose.

## Continue reading

- [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation)
- [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility)
- [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning)
- [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle)
- [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation)

## Primary references

1. Kairouz et al. (2021), [Advances and Open Problems in Federated Learning][1].
2. Lycklama et al. (2023), [RoFL: Robustness of Secure Federated Learning][2].
3. Blanchard et al. (2017), [Byzantine-Tolerant Machine Learning][3], including the original Krum assumptions.
4. Yin et al. (2018), [Byzantine-Robust Distributed Learning: Towards Optimal Statistical Rates][4].
5. Roy Chowdhury et al. (2022), [EIFFeL: Ensuring Integrity for Federated Learning][5].
6. Pasquini, Francati, and Ateniese (2022), [Eluding Secure Aggregation in Federated Learning via Model Inconsistency][6].
7. Fung, Yoon, and Beschastnikh (2020), [The Limitations of Federated Learning in Sybil Settings][7].
8. Bagdasaryan et al. (2020), [How To Backdoor Federated Learning][8].
9. Fang et al. (2020), [Local Model Poisoning Attacks to Byzantine-Robust Federated Learning][9].

[1]: https://arxiv.org/abs/1912.04977
[2]: https://pps-lab.com/publications/rofl/
[3]: https://arxiv.org/abs/1703.02757
[4]: https://proceedings.mlr.press/v80/yin18a.html
[5]: https://arxiv.org/abs/2112.12727
[6]: https://arxiv.org/abs/2111.07380
[7]: https://www.usenix.org/conference/raid2020/presentation/fung
[8]: https://proceedings.mlr.press/v108/bagdasaryan20a.html
[9]: https://www.usenix.org/conference/usenixsecurity20/presentation/fang
