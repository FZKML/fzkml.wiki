# Asynchronous Federated Learning and State Consistency

> **Scope:** A research design chapter about delayed contributions, buffering, and authenticated state. The examples are illustrative and do not describe an implemented asynchronous FZKML runtime or establish convergence guarantees. Read [Federated Learning Foundations](Federated-Learning-Foundations) and [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle) first.

A participant can compute the correct update for a model that is no longer current. Its proof may remain valid while its usefulness, eligibility, or permitted influence changes. Asynchronous learning therefore needs two connected specifications: an optimization rule for delayed information and a protocol rule for accepting it into an authorized history.

## 1. Distinguish model versions from elapsed time

In a proposed protocol, a client starts from model version $b$ and submits its result when the coordinator's current committed version is $v$. A simple version-based staleness measure is

$$
s=v-b.
$$

This definition assumes that both versions belong to the same ordered lineage and that $b$ is an allowed ancestor. Subtracting counters from different branches does not establish a meaningful delay. A second measure, elapsed wall-clock time, answers a different question: a model might have advanced rapidly during a short interval or remained unchanged for an hour.

Record the base model digest or commitment, branch, policy epoch, job identifier, and acceptance position. Treat client-reported timestamps as claims unless a justified mechanism authenticates them. A proof of computation over a model does not independently establish when that model was received or when the work was performed.

## 2. Choose a synchronization regime deliberately

| Regime | Update rule boundary | Main tradeoff to study |
| --- | --- | --- |
| Synchronous rounds | A declared cohort or completion policy determines a common aggregation event | Straggler waiting, dropout selection, and common-model consistency |
| Immediate asynchronous updates | Each accepted contribution can trigger a server transition | Less waiting, but delayed inputs and individual-update exposure need analysis |
| Buffered asynchronous updates | Several completed contributions are combined before a server transition | Buffer size, completion order, privacy protocol, and waiting time interact |
| Bounded-staleness execution | A specified limit constrains how far workers or model versions may diverge | Less unrestricted asynchrony, with possible blocking at the boundary |

FedAsync studies an asynchronous federated optimization algorithm and analyzes particular strongly convex and restricted non-convex settings. Its results do not imply that arbitrary delayed training converges. [1] The stale synchronous parallel parameter-server work similarly studies bounded staleness within a specified distributed computation model. Transferring its intuition to a federation requires rechecking the learning and systems assumptions. [2]

FedBuff studies buffered asynchronous aggregation, including compatibility with privacy-preserving technologies and convergence under its stated assumptions. Buffering is a useful design pattern; its paper is not a theorem for every custom combination of proof delays, malicious participants, and release rules. [3]

## 3. Worked example: a valid stale update changes the trajectory

Consider two scalar objectives:

$$
F_A(w)=\tfrac12w^2,\qquad F_B(w)=\tfrac12(w-4)^2.
$$

Start at $w_0=2$ with a gradient-descent learning rate of $1/2$. A's gradient at the initial model is $2$, and B's is $-2$.

| Execution | Calculation | Final value |
| --- | --- | ---: |
| A, then B recomputes at the new model | A moves $2$ to $1$; B's new gradient is $1-4=-3$ | $2.5$ |
| B, then A recomputes at the new model | B moves $2$ to $3$; A's new gradient is $3$ | $1.5$ |
| Both compute at $2$, then both stale deltas are applied | Add deltas $-1$ and $+1$ | $2$ |

These are different specified computations. This table is an elementary SGD illustration, not an implementation of FedAsync or FedBuff. A proof that B correctly computed gradient $-2$ from $w=2$ cannot be relabeled as a proof of B's gradient at $w=1$.

The example also distinguishes a **delta** from an **endpoint model**. If a client submits its locally trained endpoint $w_i'$, a server interpolation such as $w^+=(1-\alpha)w+\alpha w_i'$ has different semantics from adding a delta computed relative to the client's base. The protocol must identify which object is being transmitted and how its base is used.

## 4. Proof generation adds another source of delay

A job can finish training early and finish proving late. The acceptance policy must say whether staleness is measured when the job was assigned, when training completed, when the proof arrived, or when the contribution was committed. The coordinator can record assignment, proof arrival, and commitment; local training completion requires additional evidence.

Three proposed policies illustrate the tradeoff:

- **Strict current-parent acceptance:** accept only contributions for the current parent. This simplifies linkage but may waste correct work whenever another update advances the model first.
- **Bounded ancestor acceptance:** accept an authorized ancestor within a version limit and apply a specified stale-update rule. This preserves more work but changes the optimization analysis.
- **Epoch or buffer acceptance:** admit jobs under a shared policy epoch and close a defined aggregation group before release. This needs an explicit rule for jobs that miss closure.

Any staleness-dependent weight must be bound to the accepted lineage and the actual aggregation input. Allowing a participant to choose its own freshness value can defeat an influence policy. Adding a ZK proof of a local computation does not make a chosen staleness schedule unbiased.

## 5. Buffering and secure aggregation must be designed together

FedBuff's motivation includes the difficulty of reconciling individual asynchronous updates with secure aggregation. [3] A proposed private buffer needs a concrete protocol for grouping contributors, protecting inputs, and releasing an aggregate. An ordinary memory buffer containing plaintext client updates does not conceal them from its operator.

Define who learns arrival order, base versions, client identities, weights, failures, and buffer membership. If contributions start from different models, the accepted relation must allow those particular ancestors and specify how their updates combine. The secure-aggregation transcript must still bind the actual contributions and authorized cohort.

Do not assume that an arbitrary late contribution can be moved between masked cohorts. Key establishment, masks, shares, and recovery rules may depend on cohort membership. See [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation).

The buffer closure rule also changes privacy and learning behavior. Releasing a smaller buffer after a timeout may violate a required honest-participant threshold. Repeatedly querying overlapping buffers may expose differences. Those cases require a release policy, not only a queue-size setting.

## 6. Separate transport retries from accepted contributions

The following is a proposed state discipline for an individual job:

| State | Meaning |
| --- | --- |
| Assigned | A job identifier binds its participant, base model, configuration, and policy epoch |
| Submitted | A candidate contribution and its evidence have arrived |
| Verified | The specified cryptographic and encoding checks passed |
| Admitted | The contribution satisfies the current lineage, eligibility, and buffer policy |
| Committed | A durable state transition includes that contribution exactly as specified |
| Rejected or expired | The contribution cannot be included under that attempt's policy |

Replaying a request after an acknowledgment is lost should return the recorded decision rather than silently apply the update again. A participant can legitimately receive several different job assignments, so duplicate prevention needs a policy-defined contribution identity, not merely a ban on repeated network messages.

A crash between model persistence and acceptance-record persistence can produce disagreement about what happened. An implementation needs a durable transaction or recovery protocol that reconciles these objects. “Exactly once” should describe the accepted state transition under stated failure assumptions; networks can still deliver messages more than once.

## 7. Completion order can bias both learning and accounting

Fast clients can contribute more frequently in an immediate asynchronous system. If speed correlates with data distribution, the effective training population can differ from the intended objective. Oort explicitly studies statistical utility and execution efficiency in participant selection; adding proof latency introduces another selection variable to evaluate. [4]

A proposed experiment should record assigned jobs, completed training, completed proofs, admitted contributions, and final releases separately. Compare contribution frequency and effective weight across relevant client groups. A staleness penalty can reduce the influence of slower clients even when their data is valuable.

Privacy accounting needs the actual release mechanism. Random job assignment followed by selective completion is not automatically the same sampling experiment assumed by a subsampling theorem. Reusing the same participant across many buffers also creates repeated releases to account for. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 8. Connect asynchronous work to a verifiable history

Concurrent job execution does not require ambiguous model history. One proposed design serializes accepted server transitions while permitting clients and provers to work concurrently. Each transition records its parent, accepted contribution identifiers, permitted base models, aggregation rule, and resulting model commitment.

An alternative that accepts parallel branches needs an explicit merge relation. A signed pair of model checkpoints does not define how to merge their optimizer states or determine their common training coverage. [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History) explains the induction obligations; [Governance, Authorization, and Model Release](Governance-Authorization-and-Model-Release) addresses which resulting branch may be served.

Policy changes need similar treatment. A job authorized under an earlier clipping rule or verifier key may remain computationally valid while becoming ineligible under a new policy. Record a deliberate migration rule, such as finishing an existing epoch or rejecting old work, instead of silently interpreting it under new semantics.

## 9. Proposed evaluation matrix

Measure synchronization policy and proof latency independently before combining them.

| Experiment | What to vary | What to inspect |
| --- | --- | --- |
| Delay injection | Training, proving, upload, and verification delays separately | Model-version staleness, wasted work, time to target utility |
| Completion bias | Correlation between client speed and data distribution | Effective weights, group utility, participation coverage |
| Buffer policy | Size, timeout, and allowed base-version range | Aggregate latency, privacy assumptions, convergence behavior |
| Recovery | Duplicate messages, restarts, and lost acknowledgments | One recorded inclusion per authorized contribution |
| State attacks | Foreign branches, old policies, substituted parents | Rejection by the responsible invariant |
| Resource pressure | Proof concurrency and verifier backlog | Tail latency, memory, admission failures, throughput |

Use the same arithmetic and proof scope when comparing regimes. Report completed work that was discarded, not just accepted-update throughput. A faster run is meaningful only alongside its target objective, privacy assumptions, participant coverage, and resulting utility.

## References

1. Xie, Koyejo, and Gupta, [Asynchronous Federated Optimization][1] (2019; revised 2020).
2. Ho et al., [More Effective Distributed ML via a Stale Synchronous Parallel Parameter Server][2] (NeurIPS 2013).
3. Nguyen et al., [Federated Learning with Buffered Asynchronous Aggregation][3] (AISTATS 2022).
4. Lai et al., [Oort: Efficient Federated Learning via Guided Participant Selection][4] (OSDI 2021).

[1]: https://arxiv.org/abs/1903.03934
[2]: https://papers.nips.cc/paper_files/paper/2013/hash/b7bb35b9c6ca2aee2df08cf09d7016c2-Abstract.html
[3]: https://proceedings.mlr.press/v151/nguyen22b.html
[4]: https://www.usenix.org/conference/osdi21/presentation/lai
