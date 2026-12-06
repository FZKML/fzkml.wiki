# Verifiable Inference and Model Serving

> **Scope:** This chapter proposes serving protocols and research tests for FZKML. It does not describe an implemented inference service. See [Project Status and Evidence](Project-Status-and-Evidence) for demonstrated capabilities.

A federated training process eventually produces a model that someone serves. A training proof does not establish that a later API response used that model. Verifiable inference addresses this separate question: did the returned result follow the authorized computation on the agreed input? Research such as zkLLM explores proving large neural computations while keeping model parameters private, but a serving protocol must additionally connect proofs to actual requests, deployment policy, and returned bytes. [1]

## 1. Define the complete serving contract

Represent a deterministic request as

$$
u=P_v(b),\qquad z=F_{\theta,v}(u),\qquad y=Q_v(z).
$$

Here $b$ is the submitted byte string, $P_v$ is versioned preprocessing, $F_{\theta,v}$ is the encoded model, and $Q_v$ is postprocessing. The version includes numerical semantics, feature order, tokenizer or image processing, and label mapping. A proof covering only $F$ leaves transformations before and after it outside the statement.

A proposed public request descriptor contains the deployment identifier, authorized model commitment, program identifier, input commitment, output commitment or output, request nonce, and policy version. Its encoding must be canonical and domain separated. The verifier must obtain the permitted verification key and model identifier through an authenticated deployment policy; accepting whichever key accompanies a proof lets the server choose the statement it proves.

For hidden inputs or outputs, the relation checks openings of suitable hiding commitments. The requester must know which input was committed: a server-selected commitment proves only that *some* input produced the result. Similarly, a commitment to an output requires an authenticated opening delivered to the intended recipient, or a relation linking an encrypted output to the result and recipient key. A proof about one commitment cannot authenticate unrelated JSON returned beside it.

This is a proposed application contract built on the statement-binding principles in [Zero-Knowledge Proofs for Machine Learning](Zero-Knowledge-Proofs-for-Machine-Learning).

## 2. Specify who sees the model and input

“Private inference” is incomplete without naming the observer. The following matrix describes disclosure to a proof verifier; it does not imply that the prover lacks the witness.

| Model visible to verifier | Input visible to verifier | Possible proof arrangement | Important boundary |
|---|---|---|---|
| Yes | Yes | Prove the agreed public computation | Outputs and inputs remain public |
| No | Yes | Model owner proves using committed weights | Outputs still reveal model behavior |
| Yes | No | Input owner proves with a private input | The verifier learns the statement and disclosed result |
| No | No | A prover possessing both proves against commitments | Both are hidden from the verifier, not automatically from that prover |

If the client wants to hide its input from a server that holds secret weights, merely making both values private circuit inputs is insufficient. Ordinary local proving requires access to its witness. A different arrangement, such as MPC, homomorphic encryption, or an appropriately trusted execution environment, must supply the missing confidentiality boundary. See [Hybrid Privacy Architectures](Hybrid-Privacy-Architectures-MPC-FHE-and-TEEs).

Zero knowledge also does not make a public prediction confidential. A public diagnosis, score, or generated answer is an intentional disclosure even when every intermediate value is hidden. Public commitments, request sizes, timing, and proof metadata require a separate leakage review.

## 3. Make numerical and interface semantics executable

Authorize the actual integer or fixed-point model, including scales, zero points, rounding, clipping, and supported shapes. ONNX's `QuantizeLinear`, for example, specifies rounding and saturation behavior; exporting a model under an operator name does not justify substituting different arithmetic in its proof. [2] Pin operator versions and inspect the exported graph rather than relying on a model's marketing name.

Separate two evaluations: exact agreement between proof execution and the authorized encoded model, and predictive agreement between that model and its floating-point ancestor. The first is a correctness requirement; the second measures an approximation's utility. A valid proof cannot repair quantization-induced accuracy loss.

The interface belongs in this boundary. Define image channel order, resizing, missing-value handling, feature normalization, tokenizer vocabulary, special tokens, prompt templates, and output label order. Either prove these transformations or explicitly identify the authenticated component responsible for them. [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics) develops the underlying range and overflow constraints.

## 4. A proposed exact inference example

Start with two signed integer features $x_0,x_1\in[-8,7]$ and a public model:

$$
W=\begin{bmatrix}2&-1\\-1&2\end{bmatrix},\qquad
b=\begin{bmatrix}-1\\1\end{bmatrix},\qquad
h_j=\max(0,(Wx+b)_j).
$$

Return the index of the larger $h_j$, choosing index zero on a tie. For $x=(3,-2)$, the affine result is $(7,-6)$, the activation is $(7,0)$, and the class is zero. Reversing feature order gives $x=(-2,3)$ and class one, illustrating why input schema is part of the model contract.

The proposed public statement contains the model identifier, input commitment, class, and request nonce. The witness contains the input, commitment randomness, and intermediate values. Constraints check the opening, signed input ranges, both affine calculations, ReLU comparisons, and the exact tie rule. The affine values lie within $[-24,23]$; these bounds must be enforced through a sound integer encoding, not inferred from unconstrained field arithmetic.

Publishing only the class avoids deliberately publishing both scores, although the class itself leaks information. This example proves a computation over committed features. It does not prove those features accurately describe a real person, sensor, or event.

## 5. Generative inference is a stateful protocol

Autoregressive serving adds more than repeated matrix multiplication. Generation frameworks expose sampling, beam search, logit transformations, length limits, and stopping rules. [3] KV caches retain representations of previous tokens to avoid recomputing them. [4] Consequently, a proof of one forward pass is not yet a proof of the complete returned text.

A proposed per-token state includes the model and adapter identities, prompt commitment, generated token prefix, position and attention-mask semantics, cache commitment, decoding configuration, randomness state, and termination status. A transition must connect the preceding state to the next token and cache. An initial cache must be derived from the authorized prompt or connected to a previously verified state; an arbitrary cache witness could change the computation.

For greedy decoding, define tie-breaking exactly. For sampling, bind the probability approximation, temperature and filtering order, random generator, and seed policy. Showing that *some* seed could produce a selected token does not establish unbiased sampling: a prover may search seeds until it obtains a preferred output. If unpredictability matters, specify how randomness is jointly generated or committed before selection, including what happens when a party aborts.

Bind the stop reason as well as the prefix: an end-of-sequence token, maximum length, stop string, or service timeout has different meaning. External retrieval, tools, moderation, and text cleanup must either enter the verified relation or have an explicit separate trust boundary. Token IDs require a fixed decoding rule before a proof can authenticate displayed text.

Cache reuse across requests needs authenticated equivalence of the relevant model and prefix state, plus tenant isolation. A mathematically reusable prefix does not authorize disclosing another tenant's cache. Recursive proofs could connect token transitions, subject to the limits in [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History).

## 6. Design for serving latency and failure

Define when an answer becomes accepted. A service can deliver an answer together with its proof, or stream provisional content and verify later. Applications acting on an unverified token must not describe that action as already protected by a later proof. A final verification failure also needs a defined client response.

Batching may amortize proof work while increasing queueing delay. A batch statement must bind each request identifier to its input, output, and position, with inclusion evidence for an individual response. Specify cancellation, duplicate requests, padding, failed members, and whether one malformed request stalls the entire batch. Aggregate proof size alone does not measure user experience.

Correctness supplies no availability guarantee. A server can withhold a proof, reject expensive requests, or serve only favorable inputs. Report timeouts and rejected requests alongside successful verification, and authenticate any fallback to a different model. A fallback requires its own permitted deployment identity and acceptance rule.

## 7. Evaluate leakage and operational usefulness

Keeping weights out of a proof transcript does not prevent learning them through queries. Tramèr and colleagues demonstrate model extraction through prediction APIs; reducing output detail can change an attack without eliminating the general problem. [5] Authentication, rate limits, abuse detection, and deliberate output design remain operational controls. They are not consequences of proof soundness. Training-data leakage requires the separate analysis in [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

For an initial FZKML experiment, publish exact reference outputs for the small classifier, then test wrong feature order, out-of-range values, changed weights, wrong class, swapped output commitments, stale nonces, and unauthorized keys. Establish deterministic agreement before expanding model size.

A serving report should include preprocessing and witness-generation time, proving and verification time, peak memory, proof and response bytes, cold-start cost, batch occupancy, network delay, and median and tail time to an *accepted* answer. For generation, report prompt length, output length, verified-token throughput, cache policy, and interruption behavior. Compare systems only under matched model semantics and disclosure requirements; zkLLM's research results do not establish performance for an arbitrary serving pipeline. [1]

Related chapters: [Federated Generative Models and Adapter Training](Federated-Generative-Models-and-Adapter-Training), [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation), and [Privacy and Threat Model](Privacy-and-Threat-Model).

## Primary sources

[1]: https://arxiv.org/abs/2404.16109
[2]: https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html
[3]: https://huggingface.co/docs/transformers/main_classes/text_generation
[4]: https://huggingface.co/docs/transformers/cache_explanation
[5]: https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/tramer

1. Sun, Li, and Zhang. [zkLLM: Zero Knowledge Proofs for Large Language Models][1]. CCS, 2024.
2. ONNX. [QuantizeLinear operator specification][2]. Official documentation; pin the operator version used in an experiment.
3. Hugging Face. [Transformers generation reference][3]. Official documentation; pin the library and generation configuration.
4. Hugging Face. [How caching works][4]. Official documentation.
5. Tramèr et al. [Stealing Machine Learning Models via Prediction APIs][5]. USENIX Security, 2016.
