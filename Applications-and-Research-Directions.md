# Applications and Research Directions

[Home](Home) · [Architecture](Reference-Architecture-and-Round-Lifecycle) · [Evaluation](Benchmarking-and-Reproducible-Evaluation)

**Scope:** proposed applications and research questions, not a list of delivered FZKML products. The published studies below motivate particular ideas; they do not validate an end-to-end FZKML deployment.

Federated ZKML is useful when parties need both collaboration and evidence about restricted computations. A sensible application starts with a concrete disagreement: whether an update used an approved model, respected a bound, represented an authorized contribution, or was included in the agreed aggregate. If no party needs to verify such a statement, adding a proof system may add cost without solving the actual problem.

## 1. Choose the learning problem before the cryptography

The following are hypothetical project designs. Each separates a possible benefit from the obligations a proof would leave unresolved.

| Setting | Collaborative learning goal | Candidate statement to verify | Additional evidence needed |
| --- | --- | --- | --- |
| Healthcare research federation | Learn from several institutions without building a single raw-record repository | A bounded update or evaluation statistic uses the approved model and preprocessing contract | Label validity, patient population coverage, access authority, calibration, and independent clinical validation |
| Cybersecurity consortium | Improve detection across organizations with different attack observations | An accepted update has a specified shape, bound, and model lineage | Reliable labels, privacy of telemetry, resistance to adversarial data, and performance under new attacks |
| Industrial maintenance | Learn across factories with different equipment and failure patterns | A local computation follows the agreed feature and update rules | Sensor calibration, timestamp integrity, operating-condition coverage, and local utility |
| Financial fraud research | Study shared patterns while retaining transaction custody | A contribution follows a defined preprocessing and optimization relation | Entity linkage, delayed labels, temporal evaluation, operational false-positive costs, and data-use authority |
| Scientific collaboration | Combine measurements held by independent laboratories | A statistic or model update is derived from a committed input under a declared relation | Measurement provenance, experimental design, reproducibility, and coverage of excluded observations |

These proposals build on the distributed-learning setting described in the FL literature. They are not claims that cryptography resolves the application-specific scientific or governance questions. [1]

### A published healthcare example, and its boundary

The EXAM study investigated federated prediction of clinical outcomes across 20 institutions. It is a useful example of cross-institution collaboration and external evaluation. The study concerns federated learning; it is not evidence that FZKML's proof machinery has been validated for healthcare. [2]

A proposed ZK extension could start with a small declared statistic or model update on public synthetic data. It would then need to answer a precise question: does the proof reduce an actual trust dependency, and is that improvement worth its cost? A mathematical guarantee about the encoded calculation would still leave measurement quality and clinical validity to the relevant evaluation process.

## 2. How this connects to generative AI

Generative modeling and federated learning describe different parts of a system. A generative model defines what is learned and produced. Federation defines where training takes place and how contributions are coordinated. Zero-knowledge verification defines which computations can be checked while hiding a witness. A language model or image model can therefore be a subject of federated research without making every part of its training or generation pipeline a practical proof target.

Potential research targets include restricted fine-tuning updates, aggregation of adapters, evaluation statistics, or a bounded inference operation. These are narrower than proving an entire pretraining run. For every target, specify the base model, tokenizer or encoder, numerical operators, optimizer state, randomness, and release policy. A model name alone is not a computational specification.

The ability to learn from previously separated datasets is a motivation, not a promised outcome. Heterogeneity, missing labels, privacy noise, participation bias, and proof cost may offset the benefit. The hypothesis must be tested against local-only and ordinary federated baselines.

## 3. Low-rank adaptation: smaller updates, careful aggregation

LoRA freezes base weights and represents trainable changes using low-rank matrices. For a layer with weight matrix $W$, a simplified representation is

$$
W'=W+sBA,
$$

where $A\in\mathbb{R}^{r\times d}$, $B\in\mathbb{R}^{m\times r}$, $r$ is the chosen rank, and $s$ is a declared scale. This can reduce the number of trainable parameters. It does not imply that the entire forward and backward computation has become equally cheap to prove. [3]

Here is an elementary aggregation issue, derived directly from the representation. For participant weights $p_i$, the average effective update is

$$
\Delta W=\sum_i p_i B_iA_i.
$$

In general this differs from

$$
\left(\sum_i p_iB_i\right)\left(\sum_i p_iA_i\right).
$$

The second expression introduces cross terms. A scalar example makes the difference visible: with equal weights, $(B_1,A_1)=(1,1)$ and $(B_2,A_2)=(3,3)$, the average product is 5, while the product of the averages is 4. This is algebraic reasoning, not an experimental finding from the LoRA paper.

If all participants share a fixed factor $A$, then $\sum_i p_i B_iA=(\sum_i p_iB_i)A$. That special case suggests a smaller research relation, but it changes the training design and its expressiveness. A credible experiment should compare the chosen factor policy, aggregation semantics, numerical error, utility, communication, and proof cost. The repository's bounded fixed-factor example is described separately in [Project Status and Evidence](Project-Status-and-Evidence); it should not be read as general private language-model training.

## 4. Retrieval and generation have different disclosure paths

Retrieval-augmented generation combines a generator with retrieved information, making an index and retrieval procedure part of the computation. The original RAG work studies this architecture for knowledge-intensive language tasks. [4]

A proposed distributed retrieval system could retain document collections at separate institutions. That creates several distinct proof questions:

- Did a returned item belong to a committed index snapshot?
- Was a declared score computed correctly for that item?
- Were all relevant candidates searched, or only a claimed subset?
- Did the generator use the approved model and authorized retrieved material?

Proving membership of one document in an index does not prove that it was the best match or that no relevant document was omitted. Proving a model evaluation does not prove factual accuracy of generated text. Queries, retrieved passages, embeddings, access patterns, and outputs also require their own privacy treatment. These are proposed design implications of the pipeline, not guarantees supplied by RAG itself.

## 5. Correct generation can still disclose training information

Carlini and colleagues demonstrated training-data extraction from a language model under their evaluated attack setting. This is evidence that model outputs deserve a separate disclosure analysis; it is not a statement that every model always exposes every training record. [5]

For a proposed federated generator, assess local records, intermediate updates, released model parameters, prompts, and generated outputs separately. A zero-knowledge proof may conceal the witness used to generate a result while the result itself reveals sensitive information. Output filtering, access controls, and privacy mechanisms have different purposes and assumptions. Empirical extraction tests can reveal a problem but cannot establish a differential-privacy theorem.

## 6. Large datasets do not imply cheap proofs

Keeping large datasets local can change transfer requirements, but local preprocessing, training, witness construction, and proving still consume resources. Moving from ten thousand to ten million records changes the workload even if the transmitted proof has a compact representation. Likewise, recursively combining proofs can change verification cost without removing the work needed to construct the underlying evidence.

A useful research sequence is to measure where the cost actually lies: data preparation, model evaluation, optimizer computation, constraint construction, proof generation, communication, or repeated verification. Then choose an optimization that preserves the original claim. Proving one sampled minibatch, a compressed update, and a full training run are different claims and should receive different labels.

## 7. Research questions with clear completion criteria

| Proposed question | Useful experiment or deliverable |
| --- | --- |
| Can update validation coexist with protected aggregation? | A reviewed relation linking the same contribution across proof, commitment, and aggregation; adversarial mismatch tests. |
| Which operators dominate proving cost? | A profile by operator and phase, with a fixed relation, bit width, and hardware description. |
| How does prover speed affect participant coverage? | Compare admission and completion by resource group, then measure utility under the resulting participation distribution. |
| Does a low-rank update preserve useful collaboration? | Compare effective-update aggregation policies at matched privacy and proof scope. |
| What does private evaluation reveal over repeated runs? | A declared observer transcript and accountant that includes failed and adaptive evaluations. |
| What evidence supports an endpoint certificate? | A precise mathematical relation, numerical residual bounds, provenance assumptions, and cases where the certificate is insufficient. |

For each question, publish the unsupported conditions as well as the successful cases. The [benchmarking chapter](Benchmarking-and-Reproducible-Evaluation) explains how to retain this distinction in results. The [privacy chapter](Privacy-and-Threat-Model) explains why disclosure must be evaluated over a complete observer view.

## References

[1]: https://arxiv.org/abs/1912.04977
[2]: https://www.microsoft.com/en-us/research/publication/federated-learning-for-predicting-clinical-outcomes-in-patients-with-covid-19/
[3]: https://arxiv.org/abs/2106.09685
[4]: https://arxiv.org/abs/2005.11401
[5]: https://arxiv.org/abs/2012.07805

1. Kairouz et al., [Advances and Open Problems in Federated Learning][1], 2021.
2. Dayan et al., [Federated learning for predicting clinical outcomes in patients with COVID-19][2], Nature Medicine, 2021. Author-affiliated publication record linking the paper.
3. Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models][3], 2021 preprint; ICLR 2022.
4. Lewis et al., [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks][4], NeurIPS, 2020.
5. Carlini et al., [Extracting Training Data from Large Language Models][5], USENIX Security, 2021.
