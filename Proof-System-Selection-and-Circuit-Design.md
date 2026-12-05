# Proof System Selection and Circuit Design

> **Scope:** An advanced decision framework for proposed FZKML implementations. This chapter does not claim that any backend, ceremony, audit, or performance level is implemented by the repository. Read [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning) and [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) first.

## 1. Select a system for an explicit workload

The useful question is which construction meets a specified verification obligation. Proving that a client update is bounded, proving a complete local training epoch, and proving an aggregate's lineage are substantially different workloads. Choosing a backend before defining the statement risks optimizing the wrong computation.

Start with a workload card: public inputs, private witness, model dimensions, supported operators, numerical representation, expected repetition, maximum client memory, verifier location, and disclosure policy. Include the expected rate of model and circuit changes. A stable predicate repeated millions of times can justify different setup and optimization work from a research pipeline whose operators change weekly.

The following comparison concerns construction properties; it is not a speed ranking.

| Approach | Useful property | FZKML decision to resolve |
|---|---|---|
| Groth16 | Compact pairing-based proofs and succinct verification | Whether circuit-specific setup and artifact management fit the release process [1] |
| PLONKish systems | Custom gates, equality constraints, and lookups support flexible arithmetization | Which actual commitment scheme, setup, degree limits, and implementation are selected [2], [3] |
| STARK constructions | Transparent approaches based on computational-integrity arguments over execution traces | Concrete hash assumptions, parameters, proof size, memory, and zero-knowledge configuration [4] |
| Bulletproofs | No trusted setup; established range-proof techniques | Whether verifier work is acceptable for the chosen relation and batch size [5] |
| A zkVM | Programs can express a computation through a supported virtual machine | Whether VM execution costs, public outputs, compiler, and instruction support fit the application [6] |

**PLONKish is an arithmetization description, not one cryptographic protocol.** The Halo2 documentation, for example, describes a PLONK-derived arrangement of columns, gates, and lookups, while its commitment machinery uses an inner-product argument. Original PLONK uses an updatable universal structured reference string. These are different setup and implementation choices. [2], [3], [7]

## 2. A zkVM and a custom circuit change the engineering boundary

A custom circuit can express the exact tensor operations and constraints required by a narrow predicate. That permits specialization but creates an obligation to inspect the relation, gadgets, and compilation pipeline. A zkVM offers a program-oriented boundary and may reduce application-specific circuit work, while retaining the need to review the program's semantics and the VM's security assumptions.

RISC Zero's documented model distinguishes the guest computation, its image identifier, and its public journal. Verification uses the expected image identifier to connect an execution claim to a particular program. This illustrates an important integration requirement: the application must authorize the program and inspect its outputs. A valid receipt for an attacker-chosen program is not evidence for the intended task. [6]

A hybrid design could prove tensor kernels separately and verify their claims inside an orchestration proof. That is a research option, not a free optimization. The binding between kernel inputs, outputs, model identity, and orchestration state must be proved, and the total composition cost measured.

## 3. Security levels belong to complete parameter sets

A curve name or field size does not establish a security level for an entire proof system. Pairing constructions require analysis of discrete logarithms on the curve and in the relevant extension field; improvements in number-field-sieve algorithms changed historical estimates. [8] In particular, **BN254 must not be labeled generically as providing 128-bit pairing security**. Ethereum's BLS12-381 specification explicitly motivates a stronger alternative to its BN254 precompile. [9]

Record the actual curve, groups, commitment backend, hash, transcript, soundness parameters, and supporting security analysis. State whether the target is classical or post-quantum security. A transparent inner proof wrapped in a pairing-based proof inherits the wrapper's relevant assumptions. A backend's theoretical security target also does not certify its implementation, random-number generation, or application encoding.

## 4. Treat setup and verification keys as release artifacts

For a proposed FZKML release, use the following lifecycle:

1. Freeze the relation, compiler, supported operators, public-input order, and numerical policy.
2. Identify the exact setup procedure and supported circuit capacity.
3. Validate the ceremony transcript or transparent parameter derivation using the selected construction's checks.
4. Generate and hash the circuit-specific proving and verification artifacts where required.
5. Register which verification-key digest is authorized for which statement version.
6. Publish compatibility, deprecation, and incident-response rules.

The snarkjs documentation distinguishes a universal powers-of-tau phase from Groth16's circuit-specific ceremony, and provides checks relating setup artifacts to the circuit. Verifying a transcript is valuable evidence, but it does not independently prove that every contributor erased secret material. [10]

Proving and verification keys are generally public artifacts in these schemes; secret setup trapdoors are different objects. Key distribution must preserve integrity even when confidentiality is unnecessary.

Changing model weights does not always require a new circuit. A circuit can accept weights as public inputs or committed witnesses and enforce an authorized model digest. Conversely, embedding weights, tables, or constants into the circuit can make changes affect its keys. Document this distinction so a routine model release does not accidentally reuse an incompatible verifier or trigger an unnecessary ceremony.

## 5. Measure the cost that the participant actually pays

Use a decomposition such as:

$$
T_{\mathrm{job}}=T_{\mathrm{decode}}+T_{\mathrm{witness}}+T_{\mathrm{prove}}+T_{\mathrm{serialize}}+T_{\mathrm{transfer}}.
$$

Measure verification separately, along with setup time, artifact download size, peak memory, and concurrent capacity. This is an accounting model, not an asymptotic claim. In a federated deployment, the relevant result includes the probability of completing before the round deadline on supported hardware.

Constraint count alone does not compare different arithmetizations fairly. Record rows, columns, maximum degree, lookup-table size, trace length, public-input count, and backend-specific work. A change that reduces gates can increase witness generation or memory. Padding and capacity boundaries can also make a small model change trigger a much larger artifact.

## 6. Operators, hashes, and lookups determine circuit shape

Matrix multiplication is only part of a learning computation. Quantization, range checks, comparisons, nonlinearities, normalization, data indexing, and commitments can dominate different workloads. Profile each component before replacing a cryptographic primitive or changing the model.

Poseidon was designed for efficient representation over prime fields in proof systems. Its motivation shows why a conventional byte-oriented hash may have a different cost inside an arithmetic circuit. [11] This does not justify replacing an existing digest silently: bind the new hash identifier, parameters, serialization, and domain separation into the protocol, and preserve compatibility where external systems require another digest.

A lookup proves membership in an allowed table relation. Halo2's documentation supports fixed and variable tables and explains their underlying subset argument. [12] For a proposed ML gadget, the table must encode the intended input-output pairs, and its identity must be fixed or authenticated. A prover-controlled table containing any requested answer would establish little about an activation function.

Non-native arithmetic introduces another design choice. If an operation belongs to a different field or integer width, represent its limbs, carries, reductions, and bounds explicitly. The optimized implementation must preserve the same relation; avoiding a range check is an optimization only when another enforced invariant makes it redundant.

## 7. Worked design exercise: a bounded update

Suppose the statement requires an integer vector $u\in\mathbb{Z}^{d}$ to satisfy

$$
\sum_{j=1}^{d}u_j^2\leq C^2,
$$

and binds that vector to the contribution commitment. A proposed design review asks:

- Are the signed encoding and coordinate ranges enforced?
- Do intermediate bounds exclude finite-field wraparound in the sum of squares and comparison?
- Is $C$ an authorized policy value rather than an unconstrained witness?
- Does the commitment open to the same vector used by the norm gadget?
- Is that vector subsequently linked to the actual protected aggregation input?

Now compare direct constraints, lookup-assisted bounds, or a specialized range-proof construction using the same dimensions and guarantees. A system that checks each coordinate against $C$ has not proved the same Euclidean-norm predicate: a vector with many coordinates near $C$ can pass coordinate bounds while violating the stated norm. This mathematical distinction matters more than which implementation wins a timing test.

## 8. Review malicious witnesses, not only honest execution

A witness generator is a convenience for honest provers. The security boundary is the accepted constraint system. Picus research and its associated tool target under-constrained signals, illustrating why analysis of the compiled relation complements application testing. [13]

For a proposed FZKML circuit, reviewers should construct alternate witnesses, mutate public inputs, test selector values outside their intended domain, and exercise boundary rows and inactive branches. Check that a prover cannot disable a constraint with a free selector, choose an unauthorized verification key, or substitute a different table. Include malformed encodings, subgroup checks where relevant, and transcript/domain separation in the surrounding verifier review.

A solver's success for a particular uniqueness property is not a proof that the specification is correct. Some valid relations intentionally admit many witnesses. Review must distinguish legitimate witness freedom from freedom that changes the application's claimed result.

## 9. Make the selection decision reviewable

Publish a short decision record containing the exact statement, selected construction, parameter assumptions, setup evidence, numerical semantics, adversarial tests, and reproducible measurements. List the constraints that ruled out alternatives and the conditions that would trigger reconsideration. Avoid a universal claim such as “backend A is fastest”; report which configured implementation met which workload requirements.

Continue with [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History), [Scalability and Distributed Proving](Scalability-and-Distributed-Proving), and [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

## Primary sources

[1]: https://eprint.iacr.org/2016/260
[2]: https://eprint.iacr.org/2019/953
[3]: https://zcash.github.io/halo2/concepts/arithmetization.html
[4]: https://eprint.iacr.org/2018/046
[5]: https://crypto.stanford.edu/bulletproofs/
[6]: https://dev.risczero.com/api/zkvm
[7]: https://zcash.github.io/halo2/design/proving-system/inner-product.html
[8]: https://eprint.iacr.org/2017/334
[9]: https://eips.ethereum.org/EIPS/eip-2537
[10]: https://github.com/iden3/snarkjs
[11]: https://eprint.iacr.org/2019/458
[12]: https://zcash.github.io/halo2/design/proving-system/lookup.html
[13]: https://github.com/chyanju/Picus

1. Groth, [On the Size of Pairing-based Non-interactive Arguments][1], EUROCRYPT 2016.
2. Gabizon, Williamson, and Ciobotaru, [PLONK][2], 2019.
3. Zcash, [PLONKish Arithmetization][3], Halo2 Book.
4. Ben-Sasson et al., [Scalable, transparent, and post-quantum secure computational integrity][4], 2018.
5. Bünz et al., [Bulletproofs][5], authors' project page.
6. RISC Zero, [zkVM Overview][6], official documentation.
7. Zcash, [Inner product argument][7], Halo2 Book.
8. Barbulescu and Duquesne, [Updating key size estimations for pairings][8], Journal of Cryptology, 2018.
9. Ethereum, [EIP-2537: Precompile for BLS12-381 curve operations][9].
10. iden3, [snarkjs documentation][10].
11. Grassi et al., [Poseidon: A New Hash Function for Zero-Knowledge Proof Systems][11], USENIX Security 2021.
12. Zcash, [Lookup argument][12], Halo2 Book.
13. Pailoor et al., [Picus research and implementation][13]; associated paper: *Automated Detection of Under-Constrained Circuits in Zero-Knowledge Proofs*, PLDI 2023.
