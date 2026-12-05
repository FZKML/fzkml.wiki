# Recursive Proofs and Verifiable Training History

> **Scope:** A proposed framework for representing and verifying training histories in FZKML. This chapter describes research and engineering options, not deployed repository capabilities. It builds on [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle) and [Proof System Selection and Circuit Design](Proof-System-Selection-and-Circuit-Design).

## 1. A valid step is not yet a valid history

A proof that one update satisfies a relation leaves several historical questions unanswered. Was its initial model authorized? Did it follow the preceding update? Were optimizer states preserved? Were steps skipped, reordered, or replayed? Did the final model come from the approved branch of the experiment?

A verifiable history must establish both the validity of individual transitions and the relationships between them. A folder containing many valid proofs does not establish that they form one complete training run.

Several cryptographic techniques can help, but they solve different problems:

| Technique | Role | What still needs application constraints |
|---|---|---|
| Recursive proof composition | A proof checks claims about other proofs | Which claims, verification keys, and state connections are authorized [1] |
| Incrementally verifiable computation, or IVC | Maintains evidence of an evolving computation | Initial state, transition relation, step count, and final condition [2] |
| Folding | Reduces checking multiple relation instances to checking an accumulated instance | Correct transcript construction and the final verification/zero-knowledge layer [2] |
| Proof aggregation | Combines verification evidence for multiple proofs | Whether those statements form the intended ordered history [3] |

Nova uses folding to construct IVC; Halo develops recursive composition; inner-pairing-product research provides an example of aggregating Groth16 proofs. Their existence does not make these terms interchangeable. [1], [2], [3]

## 2. Define the state that cannot be silently reset

For a proposed local training history, use a state such as

$$
s_j=(\mathrm{run},j,C_{\theta,j},C_{\Omega,j},h_{\mathrm{policy}},h_{\mathrm{schedule}},h_{\mathrm{history},j}).
$$

Here $j$ is the step index, $C_{\theta,j}$ commits to model parameters, and $C_{\Omega,j}$ commits to optimizer state. The policy identifies the numerical semantics and authorized transition program. The schedule identifies the required batch-selection policy or committed sequence. The history digest authenticates relevant event metadata.

These commitments require a defined hiding and binding construction when their contents are private. A digest is not automatically hiding. Openings of the old and new commitments must be connected to the actual computation within the relation; carrying their bytes through an outer proof is insufficient.

The genesis record should bind the authorized initial model, initial optimizer state, policy, and run identifier. “Start from any model supplied by the prover” describes a substantially weaker claim than “start from this approved checkpoint.” If the run resumes from an earlier proven checkpoint, the authorization must identify that checkpoint and the rules for continuation.

## 3. State the induction invariant

Define a transition relation $T(s_j,s_{j+1},w_j)=1$, where $w_j$ contains private data and execution values. A proposed invariant for a proof $\pi_j$ is:

> Starting from the authorized genesis state, exactly $j$ permitted transitions lead to the committed state $s_j$, with the same run and policy identifiers throughout.

The base case checks genesis authorization and $j=0$. The step case checks the previous proof or appropriate accumulated instance, verifies $T$, preserves immutable identifiers, and enforces that the counter increments by one. Final verification checks the expected terminal count or an explicitly permitted stopping predicate.

This is a logical specification, not a security proof for a new recursion scheme. It must be instantiated using a construction whose composition theorem and parameters apply. Nova's paper distinguishes its incremental accumulation from the additional machinery for a succinct zero-knowledge proof; intermediate prover state should not be assumed safe to publish. [2]

## 4. Worked example: why the optimizer belongs in the chain

Consider an illustrative one-dimensional momentum update:

$$
v_{j+1}=\beta v_j+g_j,\qquad
\theta_{j+1}=\theta_j-\eta v_{j+1}.
$$

Take $\theta_0=10$, $v_0=0$, $\beta=0.5$, $\eta=1$, and gradients $g_0=2$, $g_1=1$. Then $v_1=2$, $\theta_1=8$, $v_2=2$, and $\theta_2=6$. These are exact values in this toy arithmetic example; a real proof must define its integer or fixed-point encoding.

If the second proof is allowed to restart with $v_1=0$, it can instead produce $v_2=1$ and $\theta_2=7$. Each isolated update may satisfy the momentum formula using its own claimed inputs. Only a linkage requiring the second step's input optimizer commitment to equal the first step's output commitment rules out that reset.

Likewise, the example does not prove that $g_j$ is a gradient of any dataset. A full training relation must derive it from the authorized loss, batch, and model. Proving arithmetic with a freely chosen gradient establishes only an update rule with a supplied vector.

## 5. Prevent omissions, reordering, and duplicate work

| Failure | Required relationship in a proposed history |
|---|---|
| Omit an inconvenient step | Enforce the authorized count and schedule progression |
| Reorder individually valid proofs | Match predecessor and successor states and indices |
| Replay a proof from another run | Bind run, policy, and genesis identity |
| Insert an unauthorized transition circuit | Check its approved identifier or verification-key commitment |
| Swap a model while preserving a counter | Bind model openings to the transition computation |
| Reset optimizer buffers | Include optimizer state in the chained commitments |
| Repeat a batch that should be used once | Enforce the specified schedule or consumed-item accounting |

An ordered history hash can authenticate records, but only if each transition recomputes it from the constrained predecessor and event. For example,

$$
h_{j+1}=H(\mathrm{domain},h_j,j,h_{\mathrm{event},j}).
$$

An unconstrained digest attached afterward proves neither completeness nor ordering. A hash chain also cannot show that an external authority supplied every relevant event. Completeness is always relative to an authenticated schedule or admission policy whose scope is stated.

## 6. Distinguish local training history from federation history

A federation-level proof can connect round manifests, accepted participant sets, aggregated contributions, and successive global models. It proves local training only if the incorporated participant statements actually cover local training and are linked to the aggregated vectors.

A useful proposed hierarchy has local histories ending in update commitments and round transitions consuming those exact commitments under the selected secure-aggregation construction. The outer proof must also bind the accepted roster, weights, normalization rule, and parent model. It must not infer training correctness from a participant proof that establishes only a norm bound.

Non-uniform IVC research, including SuperNova, studies computations with different permitted transition types. This is relevant to a pipeline containing training, validation, and aggregation steps, but the application still needs rules for which type may follow which state. [4]

## 7. A valid fork does not choose the production model

Two histories may share a genesis and then diverge while both remain cryptographically valid. This can happen legitimately with different authorized random seeds, hyperparameters, or cohorts. It can also be abused when a coordinator shows different branches to different observers.

Recursion establishes validity of a presented lineage; it does not inherently establish that no other lineage exists. A proposed deployment therefore needs a separate rule for canonical release: an authenticated registry, accountable agreement among designated parties, or another explicit finalization mechanism. Branch identifiers and parent references should be retained for research reproducibility.

The verifier should reject a proof for an unapproved branch even when its mathematics is correct. A rollback must identify the earlier approved artifact and create an explicit subsequent operational decision. It must not rewrite the historical fact that another model or statistic was already released.

## 8. Be precise about the coverage of “training proof”

There is a meaningful difference between proving selected steps, proving the final epoch, and proving every authorized transition from genesis. zkDL investigates proofs of deep-learning training with specialized treatment of operations such as ReLU and backpropagation. Such research motivates full computation claims, while the coverage of any concrete artifact depends on its exact relation. [5]

Sampling some steps is an audit strategy with a detection analysis, not an automatic proof of the unobserved steps. If an adversary knows the sample in advance or can choose the claimed trace after sampling, the assurance changes. State the sampling timing, commitment to the full trace, and what remains unchecked.

A complete computational history still does not prove dataset authenticity, representative participant selection, legal permission, honest randomness, or future model quality unless additional justified predicates and evidence address them. It also does not prove that this was the only computation the participant performed. A proof establishes a valid witness history; it does not independently timestamp when that computation occurred.

## 9. Availability and privacy survive as separate obligations

A compact proof can remain verifiable after the associated checkpoints are lost. That does not make the model reproducible or resumable. A proposed retention plan should preserve authorized model and optimizer artifacts, manifests, encoding specifications, software versions, and encrypted private records only where their retention is permitted and needed.

Publishing checkpoints can itself reveal information. Access to optimizer state, intermediate models, private commitments' openings, or folding witnesses must follow the threat model. A final zero-knowledge proof does not make its prover workspace safe to share. Record public statement leakage separately from private artifact access.

Proofs also do not establish that backups remain retrievable. Availability checks, restoration exercises, access auditing, and retention enforcement are operational evidence with their own dates and scope.

## 10. Research tests for a proposed implementation

Test a small independent reference history first, then deliberately reset an optimizer, remove a step, swap a batch, reorder transitions, inject a foreign genesis, and substitute a verifier key. Each expected rejection should name the invariant responsible. Test two valid forks and confirm that release authorization selects only the approved one.

Measure per-step proving time, peak state size, checkpoint cost, final compression, and verification separately. Change the number of steps and the transition size independently. A compact final proof does not imply constant total prover work or constant witness storage during execution.

Finally, publish a coverage statement: which transitions were proved, which external inputs were authenticated, what was retained, and which selection or privacy assumptions remain. This turns “verifiable training history” into a claim another team can inspect and reproduce.

## Continue reading

- [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility)
- [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation)
- [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy)
- [Scalability and Distributed Proving](Scalability-and-Distributed-Proving)

## Primary sources

[1]: https://eprint.iacr.org/2019/1021
[2]: https://eprint.iacr.org/2021/370
[3]: https://eprint.iacr.org/2019/1177
[4]: https://eprint.iacr.org/2022/1758
[5]: https://arxiv.org/abs/2307.16273

1. Bowe, Grigg, and Hopwood, [Recursive Proof Composition without a Trusted Setup][1], 2019; revised 2020.
2. Kothapalli, Setty, and Tzialla, [Nova: Recursive Zero-Knowledge Arguments from Folding Schemes][2], CRYPTO 2022; revised 2024.
3. Bünz, Maller, Mishra, Tyagi, and Vesely, [Proofs for Inner Pairing Products and Applications][3], 2019 ePrint and subsequent revisions.
4. Kothapalli and Setty, [SuperNova: Proving universal machine executions without universal circuits][4], 2022.
5. Sun, Bai, Li, and Zhang, [zkDL: Efficient Zero-Knowledge Proofs of Deep Learning Training][5], 2023.
