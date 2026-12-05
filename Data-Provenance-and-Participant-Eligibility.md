# Data Provenance and Participant Eligibility

**Scope:** This chapter develops a reference design for evidence about data, participants, and artifacts. It does not claim that FZKML currently implements an identity system, dataset certification, or an authenticated data collection pipeline. Read [Project Status and Evidence](Project-Status-and-Evidence) for the repository's demonstrated scope.

A valid training proof can show that a computation used a committed dataset. The verifier still needs a reason to accept that dataset and the participant presenting it. A fabricated dataset can be processed correctly; a copied dataset can be submitted by several identities; an authentic dataset can be used outside an agreed purpose. These are different failures, requiring different evidence.

## 1. Separate the layers of evidence

The following is a proposed evidence map. Each row answers a limited question rather than certifying the entire learning process.

| Evidence | Question it helps answer | Remaining question |
| --- | --- | --- |
| Dataset documentation | How were records collected, transformed, selected, and intended to be used? | Are the documented claims accurate and independently checked? |
| Signed source assertion | Which key endorsed a statement about a collection event or dataset? | Is that key authorized, and was the assertion truthful? |
| Commitment or authenticated tree | Are these values bound to this previously identified artifact? | Were those values authentic, complete, or representative? |
| Preprocessing proof | Was the specified transformation applied to the committed inputs? | Was the transformation appropriate for the task? |
| Training proof | Did the specified numerical transition follow from those inputs? | Does the result generalize or resist malicious data? |
| Participant credential | Did a recognized issuer attest to the presented eligibility attributes? | Does the issuer's policy establish the intended real-world eligibility? |
| Build provenance | Which recorded source, builder, and process produced a software artifact? | Are the source and the build infrastructure trustworthy enough? |
| Model evaluation report | How did a particular model perform on stated evaluation data? | Is that evaluation population suitable for the intended use? |

Datasheets provide a structure for documenting datasets, while Model Cards organize model uses, evaluations, and limitations. Neither format alone proves that its contents are true. They are useful inputs to review and accountability. [1], [2]

## 2. Describe a lineage graph, not one dataset hash

The W3C PROV family describes provenance using **entities**, **activities**, and **agents**, with relations such as derivation and attribution. This vocabulary helps distinguish a dataset version, the process that created it, and the organization responsible for that process. Recording such relations does not independently validate them. [3]

A proposed FZKML experiment should identify at least the following versions:

1. **Source snapshot:** the collection boundary and the authority responsible for the records.
2. **Transformation contract:** schema, feature extraction, missing-value treatment, label mapping, and executable version.
3. **Prepared dataset:** the exact output of that transformation, with a documented inclusion policy.
4. **Partition policy:** training, validation, and test membership, including the unit used to prevent leakage between splits.
5. **Training configuration:** model, optimizer, arithmetic rules, schedule, and dataset commitment.
6. **Release record:** accepted model, evaluation evidence, proof statement versions, and release authorization.

For example, a laboratory might correct a sensor calibration and then revise labels. The new feature dataset and label dataset need distinct versions even if their filenames remain unchanged. A model trained with the old calibration should remain traceable to that version. Replacing the current dataset file must not retrospectively change what a previous proof was supposed to establish.

This design also distinguishes **content identity** from **event evidence**. A digest identifies content under its collision-resistance assumption; it is not an independently trusted timestamp. A proof generated today about an old snapshot does not, by itself, prove when the snapshot was collected or when training occurred.

## 3. Bind the dataset actually used

Suppose a proposed local training relation includes a dataset commitment $C_D$, model commitment $C_W$, and configuration identifier $h_{\mathrm{cfg}}$. The private witness contains the dataset, model, commitment openings, and execution trace. The relation must check the openings and the actual computation, including every step whose correctness is being claimed. Commitments provide binding and hiding only under the particular construction and assumptions selected. [4]

A membership proof for one record proves a narrower statement: that a supplied leaf belongs to an authenticated tree under the checked root and encoding. It does not establish that:

- every required record was included;
- each person appears only once;
- two clients hold independent datasets;
- labels were assigned honestly;
- the batch was sampled with the required distribution;
- the root was approved by an authorized data steward.

**Concrete design example:** a client claims a weight corresponding to 1,000 records. Checking that 1,000 leaf openings are valid does not rule out repeating one valid leaf 1,000 times. Checking distinct indices prevents that particular attack, but duplicate people or duplicated records can occupy different indices. The intended unit of uniqueness must be defined and supported by the collection process or another justified mechanism.

The same issue affects sampling. A prover can search a committed dataset for a favorable subset unless the relation and protocol constrain selection. Binding a seed establishes which seed was used; it does not show that a participant could not choose among many seeds or abort unfavorable attempts. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 4. Define what one eligible participant means

A device, a signing key, an organization, and a person are different identity units. The classic Sybil problem concerns one actor presenting multiple identities and thereby undermining assumptions about independent participants. Producing several valid computation proofs does not establish several independent organizations. [5]

Before designing admission, specify:

| Policy question | Example decision to document |
| --- | --- |
| Eligibility unit | One participating institution, one enrolled device, or one person |
| Evidence issuer | Which authority may attest to that unit and under what checks |
| Quota | How many contributions that unit may make per round or release |
| Key lifecycle | Enrollment, rotation, compromise recovery, expiration, and revocation |
| Binding | How eligibility evidence is tied to the exact round and contribution |
| Visibility | Which actors learn identity, organization, or repeated participation |
| Dispute handling | Who can resolve conflicting claims and what evidence they retain |

The W3C Verifiable Credentials model separates issuers, holders, and verifiers. Cryptographic verification can protect the integrity and attribution of a credential, but accepting an issuer and interpreting its claims remain application decisions. A credential is not automatically a zero-knowledge presentation or a privacy-preserving uniqueness mechanism. [6]

A proposed round-scoped pseudonym or nullifier could prevent repeated use of one credential within a round. Its construction must bind the intended domain, protect the underlying secret, and address multiple credentials issued to the same entity. Reusing a domain across contexts can introduce linkability. Hiding identity from the coordinator also does not hide network addresses or timing without additional measures.

## 5. Keep sensitive provenance out of public artifacts

Publishing a record hash can disclose more than expected when the record has a small, guessable domain. Public salts do not prevent an attacker from testing guesses. Use a reviewed hiding commitment when confidentiality of the committed value is required, with the prescribed independent secret randomness and domain separation. A Merkle tree is not inherently a hiding commitment. [4]

The following is a proposed disclosure split, not a universal requirement:

| Usually suitable for public review | Often requires restricted access |
| --- | --- |
| Schema and preprocessing specifications | Raw records and direct identifiers |
| Proof relation and circuit version | Commitment openings and private witness traces |
| Authorized verification-key identifiers | Enrollment evidence and identity mappings |
| Aggregate evaluation methodology | Fine-grained subgroup counts that identify individuals |
| Artifact digests for already public software | Sensitive dataset inventories and acquisition metadata |
| Release policy and stated assumptions | Access grants and participant-specific incident evidence |

Even a hiding commitment can act as a stable correlation handle. Dataset sizes, institution names, and version timestamps can expose participation or business information. The [Privacy and Threat Model](Privacy-and-Threat-Model) should include this metadata, not only model parameters.

## 6. Connect data lineage to software and proof artifacts

Training depends on software supply chains as well as data. The in-toto framework authenticates evidence about supply-chain steps, and SLSA provenance describes information about how software artifacts were produced. These support artifact verification; neither certifies the truth of training records or the mathematical completeness of a circuit. [7], [8]

For a proposed reproducible release, bind the model and proof to the exact relation identifier, source revision, compiler and dependency versions, numerical specification, public parameters, and accepted verification key. Review any difference between the recorded build and the artifact actually executed. A signed build manifest for a circuit with a missing range check remains evidence about a defective circuit.

The [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History) chapter extends continuity across transitions. Its induction can preserve a dataset root and policy identifier, but the initial root and policy still need authorized acceptance.

## 7. Plan for correction and withdrawal

Provenance records should support superseding a faulty dataset version without erasing the historical explanation of an earlier result. An application might reject future contributions under a revoked credential, quarantine affected model releases, or require retraining after a discovered data error. Those are policy actions to specify explicitly.

Deleting a source record, revoking its credential, or changing an access policy does not automatically remove that record's influence from an already trained model. A claim of removal needs a separately defined retraining or unlearning procedure and evidence appropriate to that claim. Provenance helps locate affected artifacts; it does not perform removal.

## 8. Proposed acceptance experiments

Exercise the boundaries with synthetic data before relying on the design:

- Substitute a dataset version while keeping the same display name.
- Repeat a valid record at different indices and test the stated uniqueness policy.
- Present an expired credential, a rotated key, and two credentials for one eligibility unit.
- Replay an authorized contribution in another round or federation.
- Change preprocessing or label mapping while retaining the old proof configuration.
- Rebuild an artifact with an unapproved dependency and test release verification.
- Inspect public logs for stable identities, sensitive counts, and accidental witness disclosure.

The expected result should identify which layer rejects each case. Some failures belong to cryptographic checks; others belong to enrollment, collection, or release review. A precise boundary makes an assurance claim more useful than a general label such as “verified data.”

## References

1. Gebru et al., [Datasheets for Datasets][1] (2018 preprint; CACM 2021).
2. Mitchell et al., [Model Cards for Model Reporting][2] (FAT* 2019).
3. W3C, [PROV Overview][3] (2013).
4. Boneh and Shoup, [A Graduate Course in Applied Cryptography][4], sections on commitments and zero knowledge.
5. Douceur, [The Sybil Attack][5] (IPTPS 2002).
6. W3C, [Verifiable Credentials Data Model v2.0][6] (2025).
7. Torres-Arias et al., [in-toto: Providing farm-to-table guarantees for bits and bytes][7] (USENIX Security 2019).
8. SLSA, [Provenance, version 1.2][8].

[1]: https://arxiv.org/abs/1803.09010
[2]: https://arxiv.org/abs/1810.03993
[3]: https://www.w3.org/TR/prov-overview/
[4]: https://crypto.stanford.edu/~dabo/cryptobook/
[5]: https://www.microsoft.com/en-us/research/publication/the-sybil-attack/
[6]: https://www.w3.org/TR/vc-data-model-2.0/
[7]: https://www.usenix.org/conference/usenixsecurity19/presentation/torres-arias
[8]: https://slsa.dev/spec/v1.2/provenance
