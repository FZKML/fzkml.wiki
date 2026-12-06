# Federated Machine Unlearning and Data Withdrawal

> **Scope:** A proposed framework for research on withdrawal and model influence in FZKML. It describes technical distinctions and experimental designs, not implemented unlearning, legal compliance, or guaranteed removal from existing models. Sources checked on 6 December 2026.

Withdrawal can concern future participation, stored data, a deployed model, or an entire family of derived artifacts. A useful system must state which of these it changes. Removing a database row and proving that a training program executed are both meaningful operations; neither alone establishes that a previously released model behaves as if the row had never been used.

This chapter builds on [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility) and [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History).

## 1. Define the withdrawal target

| Requested effect | Technical action to consider | What it does not establish |
|---|---|---|
| Stop future participation | Revoke or change eligibility and future sampling | Removal from past models |
| Stop access to source records | Delete or restrict designated copies and derivatives | Absence of learned influence |
| Replace an affected model | Retrain or apply a specified unlearning procedure | Erasure of copies already distributed |
| Remove a person's contribution | Identify all in-scope records across clients and versions | Removal of the same facts learned legitimately elsewhere |
| Withdraw a client | Exclude its entire defined contribution history | Removal of correlated data held by other clients |

The scope must distinguish local fine-tuning data from a pretrained backbone. An unlearning result relative to one fine-tuning dataset does not establish anything about the same information in pretraining, retrieval indexes, prompts, or other participants' data.

## 2. Specify a counterfactual distribution

Let a randomized learner $A$ train on $D$, producing model $M$ and retained state $\sigma$. Let $R$ be the authorized removal set and $U$ the removal algorithm. Define the observation being compared—for example, only the new model, or the entire retained state.

An exact distributional target is

$$
\mathcal{L}\bigl(\mathrm{View}(U(M,\sigma,R))\bigr)
=\mathcal{L}\bigl(\mathrm{View}(A(D\setminus R))\bigr),
$$

where $\mathcal{L}$ denotes the probability law over the specified algorithms' randomness. Equality of distributions does not require byte-identical weights from two independent runs. Conversely, similar test accuracy does not establish equality of distributions.

The reference learner must be fixed: initialization, optimizer, preprocessing, partitioning, scheduling, and stopping policy are part of it. Comparing with a conveniently different retraining algorithm changes the target. Neel and colleagues explicitly distinguish guarantees about all maintained state from weaker guarantees about observable output. [1]

For an approximate target, let $P$ and $Q$ be the two output laws above. A common certified-removal formulation requires, for every measurable event $E$,

$$
P(E)\leq e^{\varepsilon_{\mathrm{rem}}}Q(E)+\delta_{\mathrm{rem}},
\qquad
Q(E)\leq e^{\varepsilon_{\mathrm{rem}}}P(E)+\delta_{\mathrm{rem}}.
$$

The parameters, output view, removal-set size, and assumptions must be stated. Guo and colleagues formulate certified removal using such distributional comparisons. [2] The term “approximate” should identify a formal distance or an explicitly empirical acceptance criterion; these are different assurances.

## 3. Retraining is the reference, not always a cheap operation

Retraining on $D\setminus R$ provides the direct counterfactual when the reference procedure can be rerun. In a federation, retained clients may be offline, source snapshots may have changed, and privacy mechanisms may use fresh randomness. Those constraints affect reproducibility and feasibility, but they do not justify silently weakening the claim.

SISA structures training into **sharded, isolated, sliced, and aggregated** components so removal can retrain affected portions rather than the whole workload. [3] Its efficiency depends on training having been organized that way, retained checkpoints, and the chosen reference procedure. Replaying an affected shard is not the same as retraining a conventional monolithic model.

Isolation is essential: a shared feature extractor trained using all records can carry influence across otherwise separate shards. The scope of removal must include such shared components or explicitly exclude them from the guarantee.

## 4. Certified methods have scoped assumptions

Guo and colleagues develop a certified-removal mechanism for regularized linear classifiers with suitable differentiable convex losses. Their method combines a parameter correction with randomized training and a bound on residual error. [2] That theorem cannot be transferred merely by running a similar correction on a transformer or a nonconvex federated optimizer.

Neel and colleagues study gradient-based deletion for convex models, including distinctions in retained-state guarantees. [1] These works demonstrate that certification concerns a complete algorithm and its assumptions. A software certificate saying “the update function ran” does not substitute for the removal theorem.

Deletion requests may also be adaptive: a participant can request removal after inspecting released models. Gupta and colleagues show why guarantees for deletion sequences fixed independently of outputs need not survive this change, and study adaptive unlearning. [4] State whether a guarantee covers one request, a precommitted sequence, or adaptive requests.

## 5. Why subtracting old client updates generally fails

Later client updates depend on earlier global models. Removing an early contribution changes the state from which subsequent participants would have learned.

Consider a toy scalar sequence. Start at $w_0=0$. Client A contributes $+2$, giving $w_1=2$. Client B then takes one gradient step on loss $(w-1)^2/2$ with learning rate $0.5$:

$$
w_2=2-0.5(2-1)=1.5.
$$

Subtracting A's old contribution gives $-0.5$. But rerunning B without A starts at zero and gives

$$
w'_1=0-0.5(0-1)=0.5.
$$

This illustrative dependency calculation shows why a historical contribution is not generally an independently removable term in the final model. Momentum, adaptive optimizer statistics, later sampling decisions, and model-dependent preprocessing can extend the dependency chain.

FedEraser investigates client removal using retained historical updates and calibration to reconstruct a model more efficiently. [5] Its storage-and-calibration design is a research approach to compare against retraining; it must not be labeled universally exact or automatically compatible with a protocol that hides individual updates.

## 6. Retained history creates a privacy tradeoff

Keeping every client's historical update may help reconstruction while defeating an intended confidentiality boundary. If secure aggregation reveals only sums, the server cannot assume it also possesses the individual vectors required by another method. An unlearning plan must be designed with the original training protocol, not appended afterward using unavailable evidence.

Checkpoints also contain model and optimizer influence. Rewinding to a checkpoint after the target data entered training does not remove that influence automatically. Rewinding before it entered can be useful only when all subsequent affected work is rerun or replaced by a justified removal procedure.

Historical release records should remain truthful. Mark a model superseded and document its successor; do not rewrite its provenance as though the withdrawn data had never participated. Already downloaded models and previously observed outputs remain outside a purely local removal operation.

## 7. Differential privacy is related, but not zero influence

Differential privacy can support certain distributional unlearning guarantees because it bounds the effect of changing protected contributions. Research by Sekhari and colleagues analyzes the relationship and shows that unlearning-specific methods can have different deletion-capacity and utility tradeoffs. [6]

A DP-trained model need not be statistically identical to one trained without the removed contribution. The protected unit, number of removals, privacy parameters, observation history, and required removal definition determine what follows. “It was DP” is therefore insufficient as an exact-removal claim.

Removal does not refund the privacy cost of information already released. A new retraining or evaluation release may incur additional privacy loss for retained participants. Keep the release ledger and removal ledger connected, as discussed in [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 8. What a proof of an unlearning program can establish

A proposed proof can bind an authorized removal request, previous model, retained-state commitments, selected procedure, new artifact, and updated policy. It can establish that the declared procedure produced the declared result under its numerical semantics.

The application still needs to establish that the procedure has the claimed removal property for this model class, that its assumptions hold, and that the request identifies all in-scope records. A valid proof does not discover undeclared copies, certify truthful enrollment, or erase a model previously delivered to another party.

Authorization should prevent a requester from deleting another participant's contribution or using removal requests as an uncontrolled query interface. Audit records should identify decisions and affected versions while protecting requester identities and record-level details. Reusing commitments or publishing detailed removal counts may create additional linkage.

## 9. Proposed comparison protocol

Evaluate the original model, full retraining on retained data, the candidate removal method, and a negative control that intentionally omits a removal. Repeat across randomness rather than comparing one lucky run. Pair randomness where appropriate for variance reduction, but do not mistake matching one seed for a distributional guarantee.

| Evaluation axis | Evidence to report |
|---|---|
| Counterfactual agreement | Prediction distributions and specified model/state distances versus retraining |
| Retained utility | Held-out accuracy, calibration, generation quality, and subgroup effects |
| Leakage | Membership or reconstruction tests with calibrated access and false-positive rates |
| Residual behavior | Controlled synthetic canaries or poisoned-example effects, where authorized |
| Cost | Removal latency, retained storage, client participation, recomputation, and communication |
| Repeated requests | Cumulative error, adaptive request behavior, and any retraining fallback |

Low accuracy on the removed examples is not the goal: a retrained model may still predict them correctly from retained knowledge. Similarly, weak membership inference can fail even when influence remains. Pawelczyk and colleagues show that approximate methods evaluated favorably in some settings can retain poisoning effects, supporting broader diagnostics without implying that every unlearning method fails. [7]

Publish the exact scope: protected unit, reference learner, observable state, deletion sequence, mathematical guarantee where available, empirical evidence, and unresolved artifacts. This makes “unlearned” a reviewable claim rather than a status label.

## References

1. Neel, Roth, and Sharifi-Malvajerdi (2021), [Descent-to-Delete: Gradient-Based Methods for Machine Unlearning][1], ALT.
2. Guo et al. (2020), [Certified Data Removal from Machine Learning Models][2], ICML.
3. Bourtoule et al. (2021), [Machine Unlearning][3], IEEE Symposium on Security and Privacy.
4. Gupta et al. (2021), [Adaptive Machine Unlearning][4], NeurIPS.
5. Liu et al. (2021), [FedEraser: Enabling Efficient Client-Level Data Removal from Federated Learning Models][5], IEEE/ACM IWQoS.
6. Sekhari et al. (2021), [Remember What You Want to Forget: Algorithms for Machine Unlearning][6], NeurIPS.
7. Pawelczyk et al. (2025), [Machine Unlearning Fails to Remove Data Poisoning Attacks][7], ICLR; linked preprint revised January 2026.

[1]: https://proceedings.mlr.press/v132/neel21a.html
[2]: https://proceedings.mlr.press/v119/guo20c.html
[3]: https://arxiv.org/abs/1912.03817
[4]: https://proceedings.neurips.cc/paper_files/paper/2021/hash/87f7ee4fdb57bdfd52179947211b7ebb-Abstract.html
[5]: https://www.chenwang.net.cn/publications/FedEraser-IWQoS21.pdf
[6]: https://proceedings.neurips.cc/paper_files/paper/2021/hash/9627c45df543c816a3ddf2d8ea686a99-Abstract.html
[7]: https://arxiv.org/abs/2406.17216

[Wiki home](Home) · [Privacy Attacks and Leakage Evaluation](Privacy-Attacks-and-Leakage-Evaluation)
