# Project Status and Evidence

[Home](Home) · [Numerical semantics](Proof-Engineering-and-Numerical-Semantics) · [Benchmarking](Benchmarking-and-Reproducible-Evaluation)

**Snapshot inspected: 6 December 2026.** Repository revision: [`d09f9d54cf502c07e517cec61a3e43f4c216cf69`](https://github.com/FZKML/fzkml/commit/d09f9d54cf502c07e517cec61a3e43f4c216cf69).

This page connects the handbook to the public FZKML repository. It is a source inspection and explanation, not a new execution report or independent audit. Later commits may change the implementation. Evidence records referenced by this snapshot sometimes describe earlier commits; those original revisions remain the scope of the observations.

## What the inspected repository establishes

The README identifies the project as a research prototype. It describes an exact synthetic three-client linear update, independent Python and Rust arithmetic, a local arkworks Groth16 proof candidate, a private-witness transition candidate, Python bindings, and a CPU PyTorch comparison. The surrounding governance requires claims to retain assumptions, source versions, experiment evidence, failures, and reviewer status. [1], [2]

The recently added capability catalog is more specific than a broad feature list. It separates named, bounded observations from planning states for entire model families. Its retained audit revision is `167d1c300b0029c97c741ce0850c8b70148ddcfd`; the wiki snapshot above contains that catalog but does not silently advance the catalog's evidence to a newer commit. [3], [4]

| Recorded profile | What the catalog reports | What it does not establish |
| --- | --- | --- |
| `public-fixed16-relation` | A genuine proof execution for a public, scalar, three-client, one-step synthetic relation. | Private training, a general optimizer, or production setup assurance. |
| `private-transition-v1` | A private-witness one-step candidate using context-bound model/data commitments, with a recorded CPU proof lane. | Real-data provenance, aggregate privacy, differential privacy, or durable state acceptance. |
| `ridge-native-endpoint` | A native endpoint certificate for a fixed two-row integer ridge relation. | Proof of an arbitrary solver or complete learning trajectory. |
| `fixed-factor-native` | A fixed rank-one factor aggregation example with two synthetic clients and equal public weights. | Language-model training or protected aggregation of general heterogeneous adapters. |
| `cpu-queue-and-restart` | A synthetic single-host CPU queue and SQLite recovery study, retaining both failed and completed attempts. | Distributed recovery, heterogeneous capacity, or production restart behavior. |
| `private-fixed16-v2` and `history-ideal-reference-v1` | Separate retained observations associated with PR #166 and their own revisions. | Default-branch integration of that v2 profile or a cryptographic certified-history system. |

Source: the pinned [scoped capability catalog](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/experiments/m0/scoped-capabilities-v1.json). A profile's evidence cannot be transferred to another profile because their names or goals resemble each other.

## A worked three-client numerical example

The following reconstructs the public golden case in `fzknum-1.0.0`. It is useful because every intermediate can be checked by hand. It is not a private dataset or an empirical learning result. The contract has exactly three ordered clients, one feature, one synthetic sample per client, one starting weight, no bias, and one local step. [5], [6]

Integers encode real values at scale 16. Thus an encoded weight of 8 means a real-valued weight of 0.5. `RNE` means rounding the exact rational to the nearest integer, with half-way ties going to the even integer. Rounding occurs at each declared division.

The encoded formulas are:

$$
p_i=\operatorname{RNE}(w x_i/16),\qquad
g_i=\operatorname{RNE}((p_i-y_i)x_i/16),
$$

$$
u_i=w-\operatorname{RNE}(g_i/4),\qquad
w'=\operatorname{RNE}\left(\frac{\sum_i c_i u_i}{\sum_i c_i}\right).
$$

For `w = 8`, inputs `x = [16, -8, 24]`, labels `y = [16, -16, 8]`, and declared aggregation weights `c = [1, 2, 1]`:

| Client | Encoded feature | Encoded label | Prediction | Gradient | Rounded gradient / 4 | Updated weight | Aggregation weight |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 16 | 16 | 8 | -8 | -2 | 10 | 1 |
| 2 | -8 | -16 | -4 | -6 | -2 | 10 | 2 |
| 3 | 24 | 8 | 12 | 6 | 2 | 6 | 1 |

The weighted numerator is `1×10 + 2×10 + 1×6 = 36`. The denominator is 4. The final encoded model is therefore 9, which decodes to **0.5625**. The second and third clients expose why a rounding rule matters: `-6/4 = -1.5` rounds to -2, while `6/4 = 1.5` rounds to 2.

The aggregation weights are declared public weights in the permitted range. They do not prove that the clients trained on those numbers of authentic records. The arithmetic proof checks this encoded computation; it does not prove that another floating-point training program is numerically identical. The repository documents a separate CPU float comparison for that reason. [5], [7]

## What the private transition adds

The private-transition document describes a separate relation that uses private model/data witnesses and public commitments. Its context binds the session, round, parent receipt, ordered roster, aggregation counts, model and policy identifiers, numeric relation, and verification-key identity. Verification first compares the parsed statement with an independently trusted expected transition. [8]

Its SHA-256 commitments include independent secret 256-bit blindings and distinct domains. The stated hiding argument depends on those secret blindings and a random-oracle assumption. Collision resistance alone is insufficient. A deterministic hash of a small candidate dataset would allow an observer to test guesses.

Three boundaries matter when reading that candidate:

1. **The relation boundary:** the circuit checks its specified arithmetic and commitments. It does not certify the real-world truth of labels or a patient's consent.
2. **The state boundary:** a proof can remain cryptographically valid when replayed. The described in-memory consumption check is separate from durable, rollback-resistant authority.
3. **The setup boundary:** fresh local proving parameters support research execution. They do not constitute an independently reviewed production setup ceremony.

The source explicitly leaves training-data privacy, provenance, participation, and durable acceptance claims unestablished. This is why the [architecture chapter](Reference-Architecture-and-Round-Lifecycle) treats those as additional protocol obligations. [8]

## Privacy accounting references are not a deployed privacy guarantee

The observer-transcript specification provides exact synthetic examples for entropy, retries, covariance, accounting, and completion-aware sampling. It distinguishes experiment seeds from secret cryptographic or privacy randomness. Its journal and mathematical fixtures are useful tools for checking a declared contract, but the document states that they do not instantiate a production protected service or a finite Gaussian sampler. [9]

When citing that work, preserve the observer, adjacency definition, allowed coalition, finite arithmetic, release history, and dropout assumptions. A test that checks a formula cannot establish that a real deployment supplies honest entropy or implements the assumed release mechanism.

## Runtime scope remains a separate decision

At this snapshot, ADR-003 records runtime scope as **undecided**. It presents alternatives for a runtime inside the repository, a separate downstream runtime, or deferral. The existence of operating-system issues does not resolve that decision. The architecture in this wiki is therefore a conceptual reference design, not a declaration that a production federated operating system is delivered or approved. [10]

## How to read or extend the evidence

For each proposed capability, write one sentence describing what a verifier or observer can conclude. Then attach the exact relation, threat assumptions, implementation revision, command, artifacts, negative cases, and review outcome. Separate the following questions:

- **Implemented:** does the relevant code exist at the named revision?
- **Executed:** did the named workload actually run, and are its receipts retained?
- **Validated:** which cases were compared with an independent oracle or expected failure?
- **Reviewed:** did an independent reviewer examine the same revision and scope?
- **Generalized:** what new evidence supports a larger model, more clients, or a different threat model?

The repository supplies a capability-report command and reproduction instructions. Use the instructions at the checkout being tested; do not combine commands from one revision with evidence from another. This wiki update did not execute the proof harnesses or create new performance measurements. [4], [7]

## Sources

1. [README](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/README.md).
2. [Project charter](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/CHARTER.md).
3. [Scoped capability catalog](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/experiments/m0/scoped-capabilities-v1.json).
4. [Scientific assurance and release readiness](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/ASSURANCE-READINESS.md).
5. [Numeric and serialization contract](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/NUMERIC-CONTRACT.md).
6. [Normative numeric formulas](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/numeric-contract-v1.json).
7. [Language implementation and evidence](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/LANGUAGE-IMPLEMENTATION.md).
8. [Private transition candidate](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/PRIVATE-TRANSITION.md).
9. [Observer-transcript reference](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/privacy/transcript-v0.1.md).
10. [ADR-003: runtime scope](https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/ADR-003-RUNTIME-SCOPE.md).

[1]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/README.md
[2]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/CHARTER.md
[3]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/experiments/m0/scoped-capabilities-v1.json
[4]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/ASSURANCE-READINESS.md
[5]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/NUMERIC-CONTRACT.md
[6]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/numeric-contract-v1.json
[7]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/LANGUAGE-IMPLEMENTATION.md
[8]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/PRIVATE-TRANSITION.md
[9]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/specs/privacy/transcript-v0.1.md
[10]: https://github.com/FZKML/fzkml/blob/d09f9d54cf502c07e517cec61a3e43f4c216cf69/docs/ADR-003-RUNTIME-SCOPE.md
