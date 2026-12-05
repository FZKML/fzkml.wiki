# Federated Generative Models and Adapter Training

> **Scope:** A research and design chapter extending the handbook to generative models. These methods and proposed experiments are not claims that FZKML implements LLMs, LoRA, retrieval, or private generative training. Sources checked on 6 December 2026.

Federating a generative model requires deciding what knowledge should be shared, which outputs are permitted, and what evidence matters. A consortium might share a domain adapter, retain separate local adapters, combine predictions, or provide retrieval over governed document collections. These choices create different learning objectives and privacy boundaries.

This chapter concentrates on adapter training because it exposes a subtle algebraic issue: **averaging two factors separately generally does not average their matrix products**.

## 1. Fix the objective and common model identity

For supervised language-model adaptation, a local objective may minimize negative log-likelihood of authorized target tokens given their contexts. The protocol must specify prompt formatting, token masking, truncation, sequence packing, and whether weights count users, examples, sequences, or tokens. Equal token weighting can give long documents more influence than short ones; the policy should be intentional.

Before combining parameters, bind the pretrained checkpoint, tokenizer vocabulary and special tokens, module names, tensor shapes, precision, quantization configuration, and adapter scaling. Equal tensor dimensions do not establish semantic compatibility. Two tokenizers can assign different meanings to the same token index, and two checkpoints can use the same architecture with different learned representations.

The following designs assume an aligned backbone and compatible module definitions. Distillation can connect some heterogeneous models through their outputs, but that is a different protocol.

## 2. What low-rank adaptation changes—and what remains

LoRA freezes pretrained weights and learns low-rank factors for selected weight updates. [1] For one adapted matrix, write

$$
W_i=W_0+\Delta W_i,\qquad
\Delta W_i=s_i B_i A_i,
$$

where $B_i$ has shape $m\times r_i$, $A_i$ has shape $r_i\times n$, and $s_i$ is an explicitly specified scale. The rank $r_i$ is positive. Fewer trainable parameters can reduce optimizer state and the size of transmitted adapters; the frozen backbone still participates in forward computation and gradient propagation needed to train those adapters.

QLoRA combines a quantized frozen backbone with trainable low-rank adapters. [2] This reduces particular memory costs; it does not remove activations, sequence-length effects, dequantization, or the cost of the underlying computation. A proof covering adapter training must still account for whichever backbone operations influence the proved update. Outsourcing that proof also requires an explicit witness-access policy; see [Scalability and Distributed Proving](Scalability-and-Distributed-Proving).

## 3. The factor-averaging trap

For aligned ranks and scales absorbed into the factors, let clients have weights $p_i$ summing to one. Elementary algebra gives

$$
\left(\sum_i p_i B_i\right)\left(\sum_j p_j A_j\right)
=\sum_{i,j}p_i p_j B_i A_j.
$$

The intended weighted effective update is instead $\sum_i p_i B_i A_i$. The first expression introduces cross-client products and changes the diagonal coefficients.

As a scalar illustration, two equally weighted clients have $(B_1,A_1)=(1,2)$ and $(B_2,A_2)=(3,4)$. Averaging their products gives $(2+12)/2=7$. Multiplying their averaged factors gives $2\times3=6$.

FLoRA studies this mismatch and proposes stacking for aggregation with heterogeneous ranks. [3] Separate factor averaging is still a definable algorithm; it simply must not be described as exact averaging of the effective matrix updates. Its utility requires evaluation under its actual semantics.

## 4. Exact stacking, then explicit recompression

For nonnegative weights $p_i$, define the stacked factors

$$
B_*=[p_1s_1B_1\;p_2s_2B_2\;\cdots\;p_ks_kB_k],
\qquad
A_*=\begin{bmatrix}A_1\\A_2\\\vdots\\A_k\end{bmatrix}.
$$

Their product is exactly

$$
B_*A_*=\sum_i p_i s_i B_iA_i.
$$

These identities concern real-valued algebra; finite-precision implementations need their own rounding contract. Different client ranks are compatible because each block keeps its own inner dimension. The stacked inner dimension grows to $\sum_i r_i$, so exact aggregation does not imply a permanently small adapter. [3]

A proposed implementation may then recompress the effective update to a chosen rank, for example using a specified truncated singular-value decomposition. Recompression creates an approximation. Record its target rank, algorithm, numerical tolerances, residual matrix error, and effect on downstream outputs. If the true aggregate rank exceeds the target, exact preservation generally cannot be promised.

Also define what is being averaged across rounds. If clients start from an existing global adapter, aggregate complete adapted states under a declared rule or aggregate changes relative to that common state. Adding a complete inherited adapter as though it were a fresh delta can count previous updates twice.

## 5. Shared factors enable a different exact aggregation

If every participant uses the same fixed $A_0$, then

$$
\sum_i p_i B_iA_0=\left(\sum_i p_i B_i\right)A_0.
$$

This identity allows exact aggregation of the effective updates through one factor, subject to common scaling and numerical semantics. FFA-LoRA freezes the randomly initialized factor and trains the other, examining benefits in private federated fine-tuning. [4]

The fixed basis restricts the available update subspace; it is a modeling choice rather than a free improvement. With heterogeneous ranks, participants need a specified shared basis and consistent column selection or padding policy. Arbitrary independently trained factors do not become aligned merely by padding them to the same shape.

## 6. Adapter compression is not update confidentiality

Sending all client factors to a coordinator for stacking reveals each client's effective update. Stacking provides an algebraic representation, not secure aggregation. The coordinator can multiply each pair of factors even if their representation is compact.

A proposed private design must choose what it protects. Securely summing full effective matrices can require communication proportional to the full matrix dimensions. Securely summing one factor is simpler when the other is genuinely fixed and shared. A construction that hides heterogeneous factors while verifying their products needs a separately analyzed protected computation and validation protocol.

Input validation should bind the adapter, its approved backbone, scaling, round, and actual protected contribution. A proof of a small adapter norm does not prove all local training steps. See [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation).

## 7. Define clipping in the space actually being protected

For an invertible matrix $Q$, $(BQ)(Q^{-1}A)=BA$. Even scalar rescaling $(cB,A/c)$ preserves the effective update while changing factor norms. Therefore, clipping factors is generally not equivalent to clipping the model change.

One proposed client-level mechanism can flatten the effective updates across approved layers into $u_i$ and clip that vector:

$$
\bar u_i=u_i\min\left(1,\frac{C}{\lVert u_i\rVert_2}\right),
$$

leaving zero unchanged. Apply any authorized weight consistently when determining the final contribution bound. The noise mechanism and accountant must then match the released representation, adjacency relation, sampling, and repeated releases. DP foundations supply these requirements; norm clipping alone supplies no DP guarantee. [5]

Factor-space differential privacy can also be valid when specified and analyzed as its own mechanism. The objection is to claiming an unproved equivalence. With fixed $A_0$, the inequality $\lVert\Delta B A_0\rVert_F\leq\lVert\Delta B\rVert_F\lVert A_0\rVert_2$ provides an explicit connection between factor changes and effective changes. It does not replace full privacy analysis.

Releasing factors, models, metrics, or prompts can create different observations. Training-data extraction research shows that generative-model outputs can expose memorized examples under studied conditions. [6] Securely hiding local updates therefore does not settle the privacy of the released model. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 8. Retrieval and distillation change the boundary

Retrieval-augmented generation combines a generator with retrieved external information. [7] A federation could retain local document collections and authorize retrieval separately, but document access control, query leakage, retrieved passages, and generated citations require their own policy. A proof that inference followed a retrieved context does not establish that the context is true or that access was authorized unless those conditions are checked.

Distillation transfers behavior through teacher outputs into a student. [8] It can avoid direct parameter averaging across incompatible architectures, but prompts, logits, and generated examples become the exchanged artifacts. These may disclose information; distillation is not inherently a privacy mechanism. Teacher and student objectives, sampling, filtering, and evaluation must be recorded.

## 9. A staged research program

The following is a proposed sequence, not a roadmap commitment:

1. **Establish algebraic conformance.** Test separate-factor averaging, exact effective averaging, shared-factor aggregation, and stacking on tiny matrices with independent reference calculations.
2. **Study a small generative task.** Fix one backbone and tokenizer; compare local-only, pooled authorized research, and federated adapters on public or synthetic data.
3. **Add representation constraints.** Specify integer encoding, ranks, scales, clipping, and any recompression. Prove a narrow contribution predicate before attempting full training proofs.
4. **Integrate privacy mechanisms.** Choose a compatible secure-aggregation construction and a separately specified DP mechanism; evaluate dropout and collusion assumptions.
5. **Expand proof scope only after measurement.** Include the actual backbone operations, optimizer state, and sampling obligations needed for the intended claim.

Retain model, tokenizer, adapter, configuration, and evaluation digests; record accepted participants and transformations without publishing sensitive traces. Evaluate held-out task performance, generation quality, memorization exposure, participant coverage, numerical disagreement, tokens processed, proof cost, memory, and total round latency. Label inference proofs, update-bound proofs, and training proofs separately so the evidence remains interpretable.

## References

1. Hu et al. (2021; ICLR 2022), [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685).
2. Dettmers et al. (2023), [QLoRA: Efficient Finetuning of Quantized LLMs](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1feb87871436031bdc0f2beaa62a049b-Abstract.html), NeurIPS.
3. Wang et al. (2024), [FLoRA: Federated Fine-Tuning Large Language Models with Heterogeneous Low-Rank Adaptations](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28312c9491d60ed0c77f7fff4ad86dd1-Abstract-Conference.html), NeurIPS.
4. Sun et al. (2024), [Improving LoRA in Privacy-preserving Federated Learning](https://proceedings.iclr.cc/paper_files/paper/2024/hash/4e243e95c913b367775d71d7182b99d9-Abstract-Conference.html), ICLR.
5. Dwork and Roth (2014), [The Algorithmic Foundations of Differential Privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf).
6. Carlini et al. (2021), [Extracting Training Data from Large Language Models](https://www.usenix.org/conference/usenixsecurity21/presentation/carlini-extracting), USENIX Security.
7. Lewis et al. (2020), [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://proceedings.neurips.cc/paper/2020/hash/6b493230-Abstract.html), NeurIPS.
8. Hinton, Vinyals, and Dean (2015), [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531).

[Wiki home](Home) · [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation)

[1]: https://arxiv.org/abs/2106.09685
[2]: https://proceedings.neurips.cc/paper_files/paper/2023/hash/1feb87871436031bdc0f2beaa62a049b-Abstract.html
[3]: https://proceedings.neurips.cc/paper_files/paper/2024/hash/28312c9491d60ed0c77f7fff4ad86dd1-Abstract-Conference.html
[4]: https://proceedings.iclr.cc/paper_files/paper/2024/hash/4e243e95c913b367775d71d7182b99d9-Abstract-Conference.html
[5]: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
[6]: https://www.usenix.org/conference/usenixsecurity21/presentation/carlini-extracting
[7]: https://proceedings.neurips.cc/paper/2020/hash/6b493230-Abstract.html
[8]: https://arxiv.org/abs/1503.02531
