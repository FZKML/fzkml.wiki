# Privacy Attacks and Leakage Evaluation

> **Scope:** A proposed research protocol for evaluating leakage in FZKML designs, using controlled synthetic or appropriately licensed public data. This chapter reports no attacks against real users and no implemented FZKML privacy guarantees. Sources checked on 6 December 2026.

A leakage evaluation asks what an observer can infer from a defined interface and budget. “The attack failed” may mean the interface protected data, the attacker lacked information, optimization failed, or the experiment measured the wrong outcome.

This chapter extends [Privacy and Threat Model](Privacy-and-Threat-Model) with experimental design. It treats empirical attacks as evidence about particular conditions, alongside the formal guarantees discussed in [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

## 1. Fix the observer before choosing an attack

Different interfaces expose different information. Do not give an evaluation attacker access that the claimed deployment withholds without labeling that experiment as a stronger threat model.

| Observer | Potential access | Distinction to record |
|---|---|---|
| Model API user | Labels, probabilities, generated text, or selected log probabilities | Query limits, output precision, and adaptive querying |
| Model recipient | Downloaded weights and architecture | White-box inspection versus a restricted API |
| Honest-protocol coordinator | Authorized aggregates, model states, cohort metadata | No unilateral alteration of the agreed computation |
| Malicious coordinator | Whatever model, cohort, or protocol choices the design permits | Active manipulation must be evaluated separately |
| Participating client | Its data, updates, received models, and public transcript | Colluding identities and access to intermediate states |
| Infrastructure operator | Logs, cached witnesses, memory, or stored artifacts | This may exceed the cryptographic observer model |

For each experiment, record auxiliary data, known labels, known batch size, candidate records, public pretrained models, and any supplied secrets. A result obtained with the exact training labels and batch composition is not interchangeable with one obtained from generated text alone.

## 2. Gradient inversion: reconstruction under an explicit view

Gradient inversion attempts to recover inputs or their attributes from observed gradients or updates. Geiping and colleagues demonstrate reconstruction under several neural-network settings; Huang and colleagues show that evaluation assumptions can substantially alter attack effectiveness. Neither supports a universal claim that every federated update can—or cannot—be inverted. [1], [2]

An evaluation should distinguish a gradient from one minibatch, a sum of gradients, a multi-step model delta, and an aggregate across clients. Specify the initial model, optimizer, number of local steps, precision, clipping, compression, and whether batch-normalization statistics or labels are known. These choices change the inverse problem.

Use reconstruction metrics appropriate to the protected asset. Pixel error measures one kind of similarity; recovering a sensitive attribute is another. Report exact-record matching separately from recognizable class features. Compare against a public-data nearest-neighbor or generative-prior baseline: a plausible-looking image need not identify the actual training example.

Allocate the same restart, iteration, and compute budget when comparing defenses. Publish failed runs and the distribution of reconstruction quality, not only the best image. A defense that makes optimization harder for one attack is empirical evidence under that budget, not a proof of non-reconstructability.

## 3. Membership inference: evaluate the decision, not just accuracy

Membership inference asks whether a candidate was included in training. It is distinct from reconstructing an unknown record. The candidate itself, its label, and the attacker's prior information may already contain substantial knowledge.

Carlini and colleagues' LiRA work argues for measuring true-positive rates at low false-positive rates because average attack accuracy can conceal whether any individual membership prediction is reliable. [3] A proposed evaluation should report ROC curves, selected low-FPR operating points, precision, and confidence intervals, with thresholds chosen on separate calibration data.

Member and nonmember examples must be comparable. If training records come from one year and nonmembers from a different population, an attack can detect distribution shift rather than training membership. Deduplicate related records and keep people or organizations separated where their correlation would otherwise leak the label.

### Worked example: the base rate changes the conclusion

Suppose only 0.1% of a candidate population truly belongs to the training set. An illustrative detector has 80% true-positive rate and 1% false-positive rate on that population. Bayes' rule gives

$$
\mathrm{PPV}=
\frac{\mathrm{TPR}\,p}{\mathrm{TPR}\,p+\mathrm{FPR}(1-p)}
=\frac{0.8(0.001)}{0.8(0.001)+0.01(0.999)}
\approx0.0741.
$$

Among 100,000 candidates, the expected counts are 80 true positives and 999 false positives. Only about **7.41% of positive predictions** are true members. These are hypothetical values, not FZKML measurements. A balanced research dataset with 50% members would imply a very different precision, even with unchanged TPR and FPR.

The relevant prior and operating point should therefore accompany any claim about individual risk. At very low FPR, a small test set cannot estimate errors precisely; zero observed false positives does not establish a zero false-positive probability.

## 4. Property inference is not the same as record membership

An attacker may infer a property of a participant's dataset that the learning task never intended to expose. Melis and colleagues study passive and active inference from collaborative-learning updates, including properties distinct from the target task. [4]

For a controlled experiment, define the property before training and construct populations that vary it while controlling obvious confounders. Separate “this participant has more examples of class A” from “this participant used a different data-collection device.” Report both property prevalence and attacker access.

A model can legitimately learn population correlations while the system is intended to protect individual participation. Record-level differential privacy does not promise to conceal every aggregate property of a large group. Conversely, a successful property attack may reveal a commercially sensitive fact even when it identifies no individual record. Evaluate the asset actually promised protection.

## 5. Memorization and extraction require provenance checks

Carlini and colleagues demonstrate training-data extraction from a language model through queries. [5] This makes generated outputs a separate leakage interface even when all training messages were protected.

Use synthetic canaries or public records with known provenance for experiments. Vary repetition, uniqueness, context length, and the amount of a candidate sequence supplied in the prompt. Report exactly how many tokens the attacker knew beforehand. Recovering a completion after providing almost the entire sequence is a different result from extracting an unknown sequence.

Check whether apparent extraction could come from an accessible retrieval index, prompt context, or publicly pretrained backbone. Match extracted text to the designated training source and compare with a model trained without that source. A model producing a common phrase does not establish memorization of one person's record.

Avoid publishing reconstructed sensitive content as evidence. Aggregate statistics, synthetic examples, and restricted review artifacts can support reproducibility without creating an additional disclosure.

## 6. Active server attacks test protocol composition

An honest-but-curious observer follows the agreed protocol. A malicious server may exploit its permitted choices or violate assumptions about model consistency. Pasquini and colleagues show attacks based on inconsistent model inputs in federated learning with secure aggregation. [6]

An evaluation should separately test whether clients reject an unauthorized model, incompatible parameters, changed cohort context, and conflicting manifests. If the protocol prevents the manipulation, report that rejection as a control outcome. Do not silently disable the control to demonstrate an attack and then describe the result as a failure of the protected deployment.

Valid ZK proofs can coexist with leakage when the approved statement is itself too revealing or permits an adversarially chosen computation. The audit should inspect authorization and public inputs as well as proof verification.

## 7. Aggregates and cohort metadata remain observable

Secure aggregation changes the observer's view; it does not make an exact sum information-free. Test plausible collusion and auxiliary knowledge, including whether participants can reveal their own contributions or whether repeated releases use nearly identical cohorts.

The elementary difference between sums over $S$ and $S\setminus\{j\}$ reveals $u_j$ only when the other contributions are unchanged. Real training may alter them, so an audit must demonstrate its conditions rather than assume that algebra applies across arbitrary rounds.

Timing, participation counts, dropout messages, and validation outcomes can also correlate with private properties. The proposed audit should preserve these channels when they exist in the deployment, then measure the effect of justified minimization. See [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation).

## 8. Empirical privacy audits complement formal analysis

Differential privacy provides a bound for a specified mechanism and observation model. An empirical audit searches for observable distinctions and can produce statistically justified evidence of leakage. Jagielski and colleagues develop empirical auditing methods; Nasr and colleagues demonstrate stronger auditing under explicitly stated access assumptions, including visibility of training updates. [7], [8]

A successful audit may establish a lower bound on privacy loss under its statistical procedure and chosen adjacency. A weak or unsuccessful attack does not establish a universal upper bound. Numerical disagreement with an accountant demands examination of implementation, accounting assumptions, observer access, and statistical uncertainty—not an automatic declaration that either result is correct.

An audit with access to every intermediate update cannot be presented as measuring the same interface as a final-model-only API without explanation. Likewise, attack calibration data must not silently include confidential information withheld from the declared adversary.

## 9. Proposed reproducible reporting protocol

Before running experiments, fix the protected unit, observer, candidate population, attack family, budget, and success criterion. Use separate development, threshold-calibration, and final evaluation sets. Include a deliberately exposed positive control and a baseline without the alleged leakage channel, so an ineffective attack implementation is detectable.

For each result, publish the model and data versions, feature access, prior assumptions, query and compute budget, randomization, sample counts, failures, uncertainty, utility impact, and known limitations. Keep attack selection and repeated tuning visible; reporting only the best result after many attempts changes its interpretation.

The final claim should name what was demonstrated: reconstruction under a particular view, membership discrimination at a stated operating point, or an implementation inconsistency with a formal mechanism. That precision makes leakage evidence actionable without turning one experiment into a blanket privacy verdict.

## References

1. Geiping et al. (2020), [Inverting Gradients—How easy is it to break privacy in federated learning?][1], NeurIPS.
2. Huang et al. (2021), [Evaluating Gradient Inversion Attacks and Defenses in Federated Learning][2], NeurIPS.
3. Carlini et al. (2022), [Membership Inference Attacks From First Principles][3], IEEE Symposium on Security and Privacy.
4. Melis et al. (2019), [Exploiting Unintended Feature Leakage in Collaborative Learning][4], IEEE Symposium on Security and Privacy.
5. Carlini et al. (2021), [Extracting Training Data from Large Language Models][5], USENIX Security.
6. Pasquini et al. (2022), [Eluding Secure Aggregation in Federated Learning via Model Inconsistency][6], ACM CCS.
7. Jagielski, Ullman, and Oprea (2020), [Auditing Differentially Private Machine Learning: How Private is Private SGD?][7], NeurIPS.
8. Nasr et al. (2023), [Tight Auditing of Differentially Private Machine Learning][8], USENIX Security.

[1]: https://proceedings.neurips.cc/paper/2020/hash/c4ede56bbd98819ae6112b20ac6bf145-Abstract.html
[2]: https://proceedings.neurips.cc/paper/2021/hash/3b3fff6463464959dcd1b68d0320f781-Abstract.html
[3]: https://arxiv.org/abs/2112.03570
[4]: https://arxiv.org/abs/1805.04049
[5]: https://www.usenix.org/conference/usenixsecurity21/presentation/carlini-extracting
[6]: https://arxiv.org/abs/2111.07380
[7]: https://proceedings.neurips.cc/paper/2020/hash/fc4ddc15f9f4b4b06ef7844d6bb53abf-Abstract.html
[8]: https://www.usenix.org/conference/usenixsecurity23/presentation/nasr

[Wiki home](Home) · [Federated Machine Unlearning and Data Withdrawal](Federated-Machine-Unlearning-and-Data-Withdrawal)
