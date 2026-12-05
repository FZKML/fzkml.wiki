# Glossary and FAQ

[Home](Home) · [Foundations](Federated-Learning-Foundations) · [Privacy](Privacy-and-Threat-Model) · [Proofs](Zero-Knowledge-Proofs-for-Machine-Learning)

This page summarizes terms used in the handbook. The linked chapters supply the mathematical definitions, primary references, and qualifications.

## Core terms

| Term | Meaning in this handbook |
| --- | --- |
| Federated learning | Coordinated learning across participants that retain local datasets. |
| Client | A participating device or organization; it does not always correspond to one person. |
| Coordinator | The service organizing tasks, participant selection, and round progression. |
| Update | A participant's contributed model change or state, interpreted under an explicit contract. |
| Aggregation | The specified combination of accepted contributions. |
| Non-IID data | Participant data distributions that need not match one another. |
| Public statement | The inputs and assertion visible to a proof verifier. |
| Witness | Private values that satisfy a relation with the public statement. |
| Completeness | Valid statements with appropriate witnesses can be accepted by honest execution. |
| Soundness | False statements are not feasibly accepted except within the proof system's stated error and assumptions. |
| Knowledge soundness | A stronger, formally defined notion relating successful proving to possession of a witness. |
| Zero knowledge | The proof reveals no additional witness information beyond the public statement within the stated security model. |
| Commitment | A cryptographic object intended to bind a value while optionally hiding it; the chosen construction must establish both required properties. |
| Secure aggregation | A functionality revealing an allowed aggregate while concealing individual inputs beyond what that result and adversarial information imply. |
| Differential privacy | A bound on changes in observable output distributions when a defined protected unit changes. |
| Privacy accountant | A procedure tracking composition under a particular mechanism and set of assumptions. |
| Fixed-point encoding | Integer representation of quantities using an explicit scale. |
| Finite field | An algebraic domain with modular arithmetic, commonly used by proof systems. |
| Range constraint | A condition that limits an encoded value to a specified interval. |
| Context binding | Connecting evidence to the intended task, model, round, policy, and other identifiers. |
| Replay | Reuse of previously valid evidence in an unauthorized context or acceptance event. |
| Provenance | Evidence about origin and transformation; its strength depends on what authenticated those statements. |
| Attestation | An authenticated statement from a particular authority or trust root. Its meaning depends on what it attests. |
| Endpoint certificate | Evidence for a property of a final result, without necessarily proving the process that produced it. |
| Recursive proof | A proof construction that checks or composes earlier evidence under a defined relation. |

For formal background, consult [Boneh and Shoup](https://crypto.stanford.edu/~dabo/cryptobook/), [Dwork and Roth](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf), and the chapter-specific sources.

## Does federated learning mean the data is private?

It means the training arrangement can retain source datasets locally. Updates, metadata, aggregates, and model outputs may still disclose information. A privacy claim needs a defined observer and protected asset. See [Privacy and Threat Model](Privacy-and-Threat-Model).

## Does zero knowledge mean the verifier learns nothing?

The verifier sees the public statement and learns that it satisfies the verified relation. The public output can itself reveal information. Zero knowledge concerns additional leakage from the proof about its witness, under the chosen definition. It does not hide an output that the protocol explicitly publishes. See [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning).

## Does a valid proof mean the training data is true?

Only if the verified statement and authenticated external evidence establish the specific provenance property being claimed. A client can correctly compute a gradient from false labels. A commitment proves consistency with a committed value, not that the value describes reality.

## Is a hash enough to hide a dataset?

No general hiding guarantee follows from collision resistance. If an observer can enumerate candidate values, it can hash them and compare. The commitment scheme, secret randomness, domain separation, and security argument all matter. See [Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) and [Project Status](Project-Status-and-Evidence).

## Does proving an update prove an entire training run?

It establishes the encoded update relation. A multi-step claim also needs the correct initial state, optimizer state, transitions, allowed data access, and connection between steps. An endpoint certificate can answer a different question without proving the trajectory.

## Does FZKML require a blockchain?

The learning and proof relations do not intrinsically require one. A deployment still needs a way to agree on authorized state and accept results. Whether a ledger is useful depends on who must agree, which parties may fail, and the audit and availability requirements. The [reference architecture](Reference-Architecture-and-Round-Lifecycle) deliberately separates proof verification from state authority.

## Can a model be accurate but insecure, or valid but inaccurate?

Yes. Accuracy measures a task and evaluation population. Proof validity concerns a relation. Privacy concerns an observer and protected unit. Robustness concerns specified disturbances or adversaries. These measurements answer different questions and should appear separately in an evaluation report.

## How can the system become faster?

First measure the full path, including training, witness preparation, proving, queues, communication, and aggregation. Then optimize the limiting part while holding the claim constant. Fewer proved steps or weaker validation may reduce cost by changing what is guaranteed. See [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

## Where can I find the actual project status?

Start with [Project Status and Evidence](Project-Status-and-Evidence), then follow its pinned source links. It distinguishes source inspection, recorded proof executions, synthetic experiments, and outstanding review. The wiki's conceptual designs should not be treated as delivered capabilities.
