# Governance, Authorization, and Model Release

> **Scope:** A proposed operational design for a future federation. This chapter explains decision boundaries and evidence; it does not enact policy, appoint authorities, or claim that FZKML operates the mechanisms described. The repository's own contribution and release rules remain documented in [GOVERNANCE.md](https://github.com/FZKML/fzkml/blob/main/GOVERNANCE.md).

A federation needs a defensible answer to “who may cause which state transition?” A proof can establish a computation, while a signature can attribute a statement to a key. The application must additionally decide whether that computation, key, dataset, participant set, and release audience are authorized for this task.

The NIST AI Risk Management Framework treats governance as a cross-cutting activity and emphasizes defined responsibilities and accountability. It is a voluntary risk-management framework, not a cryptographic protocol or a certification that a model is safe. [1] The design below applies that distinction to verifiable federated learning.

## 1. Separate decisions that have different evidence

The following role map is a proposed starting point. One organization might perform several roles, but combining roles changes the trust and conflict-of-interest analysis.

| Decision | Proposed accountable role | Evidence needed for that decision |
| --- | --- | --- |
| Admit an institution or participant | Enrollment authority | Eligibility policy, identity evidence, key binding, quota |
| Approve a data-use scope | Data steward and task owner | Source provenance, permitted purpose, transformations, audience |
| Approve numerical and proof semantics | Technical reviewers | Relation specification, implementation evidence, parameter assumptions |
| Approve a privacy mechanism | Privacy reviewers | Observer model, adjacency, mechanism, accountant, release policy |
| Include a contribution | Admission service | Valid proof, authorized context, replay status, current policy |
| Publish or serve a model | Release authority | Linked artifacts, evaluation, required approvals, release record |
| Suspend a release after an incident | Designated incident authority | Trigger, affected versions, containment decision, recovery conditions |

This table does not assign these roles in the current repository. It identifies the decisions an operating federation would need to allocate explicitly. Review of a circuit does not substitute for review of a privacy accountant or an evaluation population.

## 2. Define an acceptance predicate beyond proof verification

For an illustrative release candidate $R$, define the logical condition

$$
\mathrm{Accept}(R)=
\mathrm{ProofValid}(R)\land
\mathrm{ContextAllowed}(R)\land
\mathrm{EvidenceComplete}(R)\land
\mathrm{Authorized}(R).
$$

The terms summarize different checks. They are not a newly proposed cryptographic construction. `ProofValid` covers the encoded relation under its assumptions. `ContextAllowed` can check the current policy, eligible parent, participant roster, and authorized verification key. `EvidenceComplete` refers to required evaluation and accounting records. `Authorized` applies the declared release decision rule.

Some checks may be cryptographic, some operational, and some reviewer judgments. Record their provenance separately. Converting a reviewer decision into a signed Boolean does not turn its underlying judgment into a mathematical theorem.

A release can therefore be held even when its proof verifies: perhaps it uses an old policy, has exhausted its authorized release allowance, or lacks evaluation for its stated use. Conversely, an administrative approval cannot repair a failed proof or a mismatched artifact.

## 3. Bind approvals to exact artifacts

Approving “the latest model” is ambiguous because the name can move. A proposed release manifest should bind:

- Federation, task, branch, release sequence, and parent release.
- Model artifact digest or an appropriately defined commitment when the model is private.
- Preprocessing, tokenizer, output interpretation, and numerical specification.
- Proof relation, verification-key identifier, public-input encoding, and proof artifact.
- Accepted contribution set and the required aggregation evidence.
- Evaluation report and its dataset or evaluation-policy identifiers.
- Privacy mechanism, accounting state, and permitted release audience.
- Policy version, required approving roles, and authorization evidence.

Define the exact bytes that signatures and hashes cover. JSON formatting differences, ambiguous field interpretation, or incompatible numeric encodings can break binding. RFC 8785 supplies one JSON canonicalization scheme, with its own data-model requirements; a design must choose and implement a complete encoding rather than assume arbitrary JSON is canonical. [2]

Public manifests need a disclosure review. Stable identifiers, cohort membership, small counts, and data lineage can reveal information even when no raw records appear. Keep restricted evidence available to its authorized reviewers without publishing it merely to make an audit trail look complete.

## 4. A signing threshold does not establish unique agreement

Consider a hypothetical rule requiring signatures from two of three authorities, A, B, and C. Two distinct valid signatures establish that the configured threshold was met. They do not establish reviewer independence, competent review, or the absence of another approved candidate.

Suppose C is malicious. A and C sign candidate $R_1$, while B and C sign conflicting candidate $R_2$ for the same release position. Both have two signatures. Even if A and B each sign only once, the quorum overlap can consist solely of C.

This elementary example shows why a threshold signature policy needs an additional consistency and finalization model if it is supposed to select a unique history. Specify the fault model, which states honest authorities may sign, how they learn prior decisions, and how conflicts are detected or prevented. Merely raising a threshold is not a complete consensus design.

The Update Framework provides a well-specified example of role-based metadata, signature thresholds, key continuity, versions, and expiration for software updates. Its controls address software-update threats under a defined client workflow. They can inform artifact-distribution design, but they do not establish federated model quality or consensus over a training history. [3]

## 5. Make release states explicit

The following is a proposed lifecycle for one release candidate:

```mermaid
stateDiagram-v2
    direction TB
    state "Candidate package" as Candidate
    state "Evidence review" as Review
    state "Held with reasons" as Held
    state "Authorized release" as Authorized
    state "Published or served" as Released
    state "Suspended release" as Suspended
    Candidate --> Review: Bind artifacts
    Review --> Held: Missing or conflicting evidence
    Held --> Review: Submit revised evidence
    Review --> Authorized: Required decisions recorded
    Authorized --> Released: Commit artifact and release record
    Released --> Suspended: Incident decision
    Suspended --> Candidate: Prepare a new candidate
```

The transition from authorization to publication deserves a precise transaction boundary. If a model becomes observable before its privacy-accounting and release records are durable, a crash can leave an unrecorded disclosure. If authorization precedes a later artifact change, the new bytes need a new approval binding.

A suspended model may already exist in recipients' caches or downloads. Suspension changes future authorized use or distribution; it cannot make an earlier disclosure disappear. A replacement should retain its relationship to the affected release and state what was corrected.

## 6. Transparency requires observers and response rules

An append-only log can support evidence that an entry was included and that a later tree extends an earlier one. RFC 9162 describes these ideas for Certificate Transparency and also discusses conflicting log views and the need for entities to compare observations. [4]

For a proposed model-release log, distinguish:

| Property | Evidence or process to define |
| --- | --- |
| Inclusion | The release record appears under a particular authenticated tree head |
| Append-only extension | A consistency proof links particular old and new tree heads |
| Cross-observer consistency | Observers compare or otherwise witness the log views they received |
| Availability | Required artifacts and log entries can actually be retrieved |
| Corrective action | An accountable party responds to detected conflicts or missing entries |

An inclusion proof alone does not show that every observer received the same history or that the logged model was appropriate to release. Logging records a claim; monitoring and policy determine what happens when that claim is disputed.

A public ledger is one possible coordination mechanism, not a prerequisite for this architecture. Choose the agreement and audit mechanism according to the participants, adversary model, privacy needs, and operational cost.

## 7. Plan policy changes, key rotation, and incident recovery

Treat a changed clipping rule, privacy mechanism, numerical encoding, or verifier key as a versioned policy decision. State whether already assigned work may finish under its original policy or must be rejected. The [Asynchronous Federated Learning and State Consistency](Asynchronous-Federated-Learning-and-State-Consistency) chapter explains why valid late work can otherwise cross incompatible epochs.

Key rotation also needs authenticated continuity. A verifier must know how it transitions from an earlier trusted policy to a later one; accepting whatever key arrives with a proof makes authorization circular. TUF's versioned root-update workflow is a concrete example of continuity checks and rollback protection for its own setting. [3]

After compromise, distinguish evidence that a signature is mathematically valid from a decision to continue trusting it. Specify the compromise interval, trusted checkpoints, affected releases, and recovery authority. An expiration check depends on a suitable time source, while rollback resistance depends on retaining trusted state across restarts and restores.

For emergencies, define who may suspend distribution and how that decision is reviewed. A fallback that releases plaintext contributions or skips required checks changes the security claim; it must not be presented as ordinary recovery under the original guarantees.

## 8. Keep challenges and corrections accountable

A participant may dispute an exclusion, weight, data lineage, or reported evaluation. A proposed challenge process should name the evidence that can be submitted, the reviewer, the response deadline, and the permitted disclosure. Publicly revealing a private update to prove that its author was treated fairly may create a new privacy failure.

Support restricted review where needed and publish appropriately scoped outcomes. Preserve the original decision and the correction as separate records. A changed conclusion should explain which evidence or assumption changed, rather than erase the earlier history.

The same principle applies to scientific claims. A failed replication, newly identified attack, or revised numerical specification should update the claim's scope and linked evidence. Administrative completeness is useful, but it does not certify security, privacy, or learning validity.

## 9. Proposed operational acceptance exercises

Use a small synthetic federation to exercise the decision rules:

1. Present a valid proof under an unauthorized verification key.
2. Change model bytes or preprocessing after reviewers approve the candidate.
3. Replay an old signed release under a new task or branch.
4. Construct conflicting threshold-approved candidates and test the specified finalization rule.
5. Restore a stale policy or privacy ledger after a model has already been released.
6. Interrupt publication between artifact delivery and durable release recording.
7. Revoke a compromised key and test both historical verification and future acceptance.
8. Challenge an exclusion without exposing the participant's private witness publicly.

Record which mechanism detects each case, who can act, and what remains observable. This makes governance an operationally testable part of a system rather than a collection of signatures attached after deployment.

## Continue reading

- [Data Provenance and Participant Eligibility](Data-Provenance-and-Participant-Eligibility)
- [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy)
- [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History)
- [Verifiable Inference and Model Serving](Verifiable-Inference-and-Model-Serving)
- [Federated Machine Unlearning and Data Withdrawal](Federated-Machine-Unlearning-and-Data-Withdrawal)

## References

1. NIST, [AI Risk Management Framework][1], including AI RMF 1.0 (2023) and its governance resources.
2. Rundgren, Jordan, and Erdtman, [RFC 8785: JSON Canonicalization Scheme][2] (2020).
3. The Update Framework, [Specification, version 1.0.37][3] (2026).
4. Laurie, Messeri, and Stradling, [RFC 9162: Certificate Transparency Version 2.0][4] (2021; Experimental).

[1]: https://www.nist.gov/itl/ai-risk-management-framework
[2]: https://www.rfc-editor.org/rfc/rfc8785.html
[3]: https://theupdateframework.github.io/specification/v1.0.37/index.html
[4]: https://www.rfc-editor.org/rfc/rfc9162.html
