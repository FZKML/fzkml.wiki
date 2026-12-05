# Proof Engineering and Numerical Semantics

> **Scope:** An engineering guide for specifying and testing future FZKML proofs. The worked examples are mathematical illustrations, not descriptions of implemented repository features.

## The computation must mean the same thing everywhere

A verifier accepts a mathematical relation. An ML framework executes a program with particular dtypes, operator versions, rounding rules, and device behavior. A proof is useful only when the relation matches the computation the application intends to authorize.

Circom, for example, defines arithmetic over a finite field, so operations are performed modulo a prime. Ordinary floating-point tensor arithmetic has different semantics. A circuit that resembles a neural network algebraically can therefore compute a different function. [1]

For FZKML, the first deliverable of proof engineering should be a **versioned numerical specification**. It should define input encoding, signedness, tensor layout, quantization, rescaling, activation functions, overflow policy, and output decoding. A model digest should identify the complete interpretation, not just an array of weights.

## Quantization is a model transformation

An illustrative symmetric quantizer with scale $S>0$ is:

$$
q=\operatorname{round}(Sx),\qquad \hat{x}=q/S.
$$

When rounding is to the nearest integer and no clipping occurs, this construction gives $|x-\hat{x}|\leq 1/(2S)$. This is an elementary per-value bound; it is not a guarantee on the final network's prediction or loss. Increasing $S$ improves local resolution but increases the magnitude of integer intermediates.

Practical quantization may use zero points, different scales across tensors, and explicit saturation. Jacob and colleagues study integer-only inference and quantization-aware training that preserve useful accuracy after quantization. Their work supports treating quantization as part of model design and evaluation. [2]

ONNX's `QuantizeLinear` makes rounding, scale, zero point, and saturation explicit, including nearest-even rounding for the relevant division. A proof implementation importing such a model must bind the operator version and reproduce its supported semantics or document a deliberate transformation. Matching an operator's name is insufficient. [3]

### A worked linear-layer example

Take $w=(0.5,-0.25)$, $x=(0.8,0.4)$, and $b=0.1$. The real-valued result is:

$$
y=0.5(0.8)-0.25(0.4)+0.1=0.4.
$$

With $S=100$, choose integer encodings $q_w=(50,-25)$ and $q_x=(80,40)$. Products have scale $S^2$, so encode the bias as $q_b=1000$ at that scale. Then:

$$
z=50(80)-25(40)+1000=4000,
\quad q_y=z/100=40.
$$

The decoded output is $q_y/S=0.4$. Encoding the bias as $10$ without adjusting its scale would produce a different computation. This simple example shows why scale propagation belongs in the proof specification.

## Field equations need integer bounds

In a prime field $\mathbb{F}_p$, the equation $a+b=c$ means equality modulo $p$. It does not automatically imply integer equality. Signed values are an encoding convention, typically with negative integers represented by their residues; the circuit still needs constraints defining the permitted range. [1]

As a toy counterexample, in $\mathbb{F}_{101}$:

$$
60+60\equiv 19\pmod{101}.
$$

A valid field proof of that equation would not establish that an integer accumulator produced $120$. To recover the intended integer meaning, constrain every relevant operand and intermediate and prove bounds that rule out wraparound.

For a dot product with $d$ terms, $|q_{w,j}|\leq W$, $|q_{x,j}|\leq X$, and $|q_b|\leq B$, elementary algebra gives:

$$
|z|\leq dWX+B.
$$

The chosen signed range and field must accommodate this bound, with appropriate bounds for the actual constraint equations too. Checking only the final activation cannot repair a product or sum that already wrapped. The same reasoning applies to squared norms: a modular sum of squares is not automatically an integer norm bound.

## Division and rescaling must be constrained

Multiplying by $S^{-1}$ in a field is modular division, not integer truncation. If the specification requires floor division by positive integer $S$, a useful relation is:

$$
z=S q+r,\qquad 0\leq r<S.
$$

Range constraints on $z,q,r$ must rule out modular aliases. For negative $z$, this remainder convention implements floor division, which differs from truncation toward zero. Nearest-even rounding requires additional conditions for the midpoint and tie case. The circuit must enforce the selected rule rather than accepting any conveniently supplied quotient.

Circom distinguishes witness assignment from constraint generation. Assigning an intermediate value with an unconstrained witness operation does not prove that the value is correct; the official documentation explicitly warns that such assignments generally need accompanying constraints. [4]

This distinction generalizes beyond one language: the witness generator proposes values, while the verifier checks only the compiled relation. A malicious prover need not run the published witness generator.

## Activations and optimizer state are part of the model

ReLU, comparisons, clipping, maximum selection, and table lookups need an exact signed interpretation. A ReLU gadget must prove the correct branch and value; it cannot treat a prover-supplied “positive” bit as trustworthy. The branch selector must be Boolean and linked to an adequately bounded input.

More complex functions introduce further choices. A polynomial approximation to sigmoid is a different function unless equivalence or an explicit approximation criterion is established. A lookup table must fix its domain, entries, interpolation policy, and commitment. Softmax needs specified exponentiation, normalization, and treatment of small denominators.

Research such as zkCNN and zkDL develops specialized approaches to neural-network operators, including ReLU and training computations. Their designs are useful references, while each supported operator still needs a project-specific semantic contract. [5], [6]

Training also involves state that a forward pass lacks: momentum buffers, adaptive optimizer moments, learning-rate schedules, batch order, and possibly stochastic masks. Proving a final weight vector without binding those elements may establish a weaker claim than “this prescribed training run occurred.”

## Reproducibility and privacy require different randomness policies

PyTorch's reproducibility guidance explains that controlling seeds does not guarantee identical results across every release, platform, or device, and that some operations have nondeterministic implementations. A reproducibility claim therefore needs an explicit software and execution boundary. [7]

A proposed FZKML proof pipeline should distinguish:

| Randomness purpose | Engineering requirement |
|---|---|
| Reproducing a public benchmark | Record seeds and deterministic reference semantics |
| Choosing a training batch | Define authorized selection and prevent selective seed search if unbiased selection matters |
| Hiding commitments | Generate independent, secret blinding randomness under the scheme's requirements |
| Differential privacy noise | Preserve the mechanism's randomness and disclosure assumptions |

Publishing the seed used for privacy noise can allow a recipient to reconstruct and subtract that noise. Conversely, proving that a private seed generated a sample does not establish that the seed was sampled honestly. These are protocol-design implications, not properties obtained merely by adding a ZK circuit.

## Bind artifacts so a valid proof has the intended meaning

The following is a proposed manifest for an FZKML proof artifact:

| Field | Purpose |
|---|---|
| Protocol and statement version | Fix the relation and parsing rules |
| Model and preprocessing digest | Fix weights, graph, shapes, feature order, and transforms |
| Numerical-policy digest | Fix scales, ranges, rounding, and overflow rules |
| Job, tenant, round, and participant context | Prevent acceptance in the wrong workflow |
| Input and output commitments | Identify the exact hidden objects |
| Verification-key and parameter identifiers | Select authorized proof material |
| Artifact-format version | Fix canonical encodings and byte interpretation |

These fields must be included in the authenticated statement or explicitly checked by the application against it. A JSON field outside the proved or signed boundary is merely a claim. Canonical encoding must also distinguish tensor shape, dimensions, data type, and order: two arrays with the same flattened bytes may represent different computations.

## Tests should try to produce accepted lies

Positive tests show that honest witnesses work. Security-oriented testing also asks whether a false application claim can pass.

| Test | Expected result |
|---|---|
| Change a public output after proving | Verification rejects |
| Substitute model or numerical-policy digest | Verification or authorization rejects |
| Replay a proof in another round | Context or replay checks reject |
| Supply an out-of-range signed value | Range constraints reject |
| Exploit a field wraparound example | Integer-meaning constraints reject |
| Change a quotient or rounding tie | Rescaling constraints reject |
| Supply a non-Boolean branch selector | Constraints reject |
| Prove one update and submit another | Contribution-binding checks reject |

Use differential tests against a small independent reference interpreter, especially at zero, range endpoints, halfway rounding cases, overflow boundaries, and activation transitions. Add malicious witness tests directly against the constraints, because testing only the honest generator can miss unconstrained degrees of freedom. These are proposed review practices; passing them is evidence for specific properties, not a substitute for cryptographic analysis.

## Report the costs that determine deployability

For a concrete workload, measure witness generation, proof generation, verification, serialization, network transfer, peak memory, artifact size, and cold setup separately. Record the model shape, quantization, hardware, concurrency, accepted failure rate, and backend parameters. A millisecond verifier can coexist with a prohibitively expensive prover.

For federated use, add time to obtain enough valid contributions under realistic dropout and slow-client distributions. Report utility changes caused by quantization, clipping, and privacy mechanisms separately from proof overhead. This proposed measurement plan makes a speed claim interpretable and exposes whether the bottleneck is arithmetic, cryptography, communication, or round coordination.

Continue with [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning), [Privacy and Threat Model](Privacy-and-Threat-Model), [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle), and [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation).

## Primary sources

1. Circom 2 documentation. [Basic Operators](https://docs.circom.io/circom-language/basic-operators/).
2. Jacob et al. *Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference* (2017; CVPR 2018). [Paper](https://arxiv.org/abs/1712.05877).
3. ONNX documentation. [QuantizeLinear operator and version history](https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html).
4. Circom 2 documentation. [Constraint Generation](https://docs.circom.io/circom-language/constraint-generation/).
5. Liu, Xie, and Zhang. *zkCNN: Zero Knowledge Proofs for Convolutional Neural Network Predictions and Accuracy* (CCS 2021). [Paper](https://eprint.iacr.org/2021/673).
6. Sun, Bai, Li, and Zhang. *zkDL: Efficient Zero-Knowledge Proofs of Deep Learning Training* (2023). [Paper](https://arxiv.org/abs/2307.16273).
7. PyTorch documentation. [Reproducibility](https://docs.pytorch.org/docs/stable/notes/randomness.html).

[1]: https://docs.circom.io/circom-language/basic-operators/
[2]: https://arxiv.org/abs/1712.05877
[3]: https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html
[4]: https://docs.circom.io/circom-language/constraint-generation/
[5]: https://eprint.iacr.org/2021/673
[6]: https://arxiv.org/abs/2307.16273
[7]: https://docs.pytorch.org/docs/stable/notes/randomness.html
