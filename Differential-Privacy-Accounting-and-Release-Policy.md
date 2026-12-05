# Differential Privacy Accounting and Release Policy

[Home](Home) · [Privacy and Threat Model](Privacy-and-Threat-Model) · [Numerical Semantics](Proof-Engineering-and-Numerical-Semantics)

> **Scope:** Advanced conceptual guidance for designing and reviewing a future FZKML privacy mechanism. The formulas and policies below are illustrative; this chapter does not establish a deployed DP guarantee or report a project benchmark.

## 1. Account for the mechanism an observer actually sees

The privacy question is about the distribution of an observer's complete view. A final checkpoint is one possible release. Intermediate models, validation scores, participant lists, rejection reasons, abort notifications, and timing may also be observable. A correct accountant for one numerical query does not automatically describe this larger interaction. NIST's evaluation guidance explicitly places the privacy unit, trust model, security, and side channels within the review boundary. [1]

A proposed release manifest should therefore identify the observer and enumerate its transcript. For a public model user, the view might contain only an approved model and a coarse report. For a coordinator, it might additionally include client identities, completion events, and protected aggregation messages. Those are different claims. Cryptography may make some parts of the view simulatable under computational assumptions; it does not make the released aggregate disappear.

## 2. Adjacency determines the accounting unit

Choose the neighboring relation before selecting a noise scale. One changed record, one person's full history, and one organization's complete contribution are different units. Also distinguish adding or removing a unit from replacing one unit's data. A guarantee for a patient represented at one clinic does not automatically protect that patient's combined records at several clinics. User-level federated language modeling provides a concrete example of treating a user's collection of records as the unit. [2]

Document what remains fixed between neighbors: eligibility, public weights, model initialization, denominators, preprocessing, and output schema. If those objects change with protected data, their effects belong in the sensitivity and transcript analysis. Declaring a quantity “metadata” does not remove its dependence on private information.

## 3. Weighted means require more than a clipping constant

Consider bounded vectors $u_k$ with $\lVert u_k\rVert_2\leq C$ and nonnegative weights $a_k\leq a_{\max}$. If normalization uses a fixed public constant $W_0>0$, define

$$
f(D)=\frac{\sum_{k\in D}a_ku_k}{W_0}.
$$

Adding or removing one bounded weighted contribution changes this function by at most $a_{\max}C/W_0$. Replacing a contribution can change it by at most $2a_{\max}C/W_0$. These follow directly from the triangle inequality, assuming other contributions and the public normalization remain fixed.

The result changes when normalization uses the sum of participating weights. Let $\mu$ be the weighted mean including a contribution of weight $a$ and value $u$, and let $\mu'$ be the mean without it. If total weight before removal is $W$ and both denominators are positive, then

$$
\mu-\mu'=\frac{a}{W}(u-\mu'),\qquad
\lVert\mu-\mu'\rVert_2\leq\frac{2aC}{W}.
$$

The bound uses the fact that $\mu'$ is a convex combination of bounded vectors. To obtain a uniform sensitivity bound, specify a lower bound on $W$ and how empty or undersized cohorts behave. One cannot substitute the realized denominator into a noise formula without analyzing its data dependence. Publishing an exact denominator can itself disclose participation or counts under some adjacency definitions.

This elementary derivation is a design aid, not a complete analysis of sampled, weighted FedAvg. Clipping after weighting, clipping before weighting, and changing weights based on private sample counts define different mechanisms.

## 4. Amplification is conditional on the sampling experiment

Subsampling can improve a DP bound, but the theorem must match the selection procedure. Poisson sampling, fixed-size sampling without replacement, and deterministic scheduling are different experiments. Research on subsampled Rényi DP derives amplification bounds for specified sampling and adjacency models. [3]

For a federated deployment, ask:

- Is selection independent of the protected data, conditional on the permitted history?
- Does the observer see the selection decision or identities?
- Is the nominal sampling probability also the probability of inclusion in the released result?
- Does dropout depend on private records, model behavior, or the result being proved?

For example, selecting 10% of eligible clients and keeping only those whose local metric passes an unprotected threshold is not simply “10% sampling.” The threshold changes both the accepted population and potentially the observer's information. Likewise, a theorem for hidden subsampling cannot automatically be applied to an observer who learns membership. Analyze the joint transcript under the actual neighboring relation; do not assume that every form of disclosed participation has the same effect.

## 5. Rényi accounting and adaptive execution

Suppose that, conditional on every permitted prior transcript, mechanism $t$ satisfies a fixed order-$\alpha$ RDP bound $\rho_t(\alpha)$ for $\alpha>1$. These bounds add under sequential composition. A standard conversion yields

$$
\varepsilon(\delta)\leq
\min_{\alpha>1}\left[
\sum_t\rho_t(\alpha)+\frac{\log(1/\delta)}{\alpha-1}
\right].
$$

A finite set of evaluated orders gives a valid, potentially looser minimum over that set. Every term must use the same privacy unit and compatible adjacency. Mironov's RDP framework supplies the composition and conversion foundations. [4]

Adaptively choosing the next query from previous private outputs differs from freely choosing privacy parameters or stopping rules after inspecting additional raw information. Privacy filters enforce a valid stopping policy; privacy odometers track privacy loss through an interaction. The original work on these objects and later fully adaptive composition results explain why a fixed-horizon formula should not simply be reused after arbitrary adaptive stopping. [5], [6]

A proposed FZKML accountant should name the theorem used for its parameter-selection and stopping policy. A ledger recording a retrospectively small number is insufficient if the selection rule itself falls outside that theorem.

## 6. A deliberately simple composition example

**Hypothetical example:** assume five training releases each satisfy $(0.2,10^{-6})$-DP conditional on previous outputs, and one additional validation release satisfies $(0.1,10^{-6})$-DP. All protect the same unit; all other observable outputs are either already covered or valid post-processing. Basic sequential composition gives

$$
\varepsilon_{\mathrm{total}}=5(0.2)+0.1=1.1,
\qquad
\delta_{\mathrm{total}}=6\times10^{-6}.
$$

This is an upper bound, not a measured FZKML privacy budget, and it makes no amplification claim. A tighter accountant may improve the bound when supplied with the actual mechanism. Replacing a public model with a new independently randomized release does not erase the first release's cost. Publishing the same already released bytes again adds no new data-dependent information in this simplified model. Basic composition and post-processing justify these distinctions. [7]

## 7. Numerical noise is part of the guarantee

Mironov demonstrated that apparently minor floating-point sampling behavior can invalidate privacy claims made about an ideal continuous mechanism. [8] A numerical implementation therefore needs a distributional analysis, not only a histogram that looks Gaussian.

The discrete Gaussian literature gives constructions and exact sampling methods for integer-valued queries. [9] Distributed discrete Gaussian work additionally analyzes quantization and modular aggregation, including interactions among accuracy, communication, and privacy. [10] Its theorem cannot be replaced by “every client adds something approximately Gaussian.”

Specify finite integer ranges, overflow handling, tail treatment, quantization, minimum honest noise participation, and how collusion changes the observer's residual uncertainty. A timeout or fixed iteration cap in a sampler may alter the mechanism and needs analysis. A ZK proof can enforce an encoded relation; it cannot establish honest entropy merely because a seed is a private witness.

## 8. Retries, rejection, and model selection

An interrupted computation need not consume the same privacy cost as a completed release, but the decision depends on what became observable. A retry that exposes another noisy aggregate creates another release. A retry that resends the same protected artifact has a different information profile. An abort conditioned on an unprotected local metric can disclose information even without a model update.

Treat candidate selection similarly. Publishing the best of several privately evaluated models requires accounting for the evaluation and selection procedure. Raw-data-dependent threshold tuning is not free. Adaptive clipping research illustrates one principled approach: estimate an update-norm quantile privately and include that estimation in the joint analysis. [11]

For research experiments, compare a predeclared retry cap, an accountant-approved adaptive policy, and a deliberately naive “retry until accuracy passes” policy. The comparison should expose where observer information and claimed accounting diverge, without using real private data.

## 9. A reviewable release transaction

The following is a proposed operational contract:

| Stage | Required evidence |
|---|---|
| Plan | Privacy unit, observer, mechanism, sampling rule, parameter policy, and budget ceiling |
| Reserve | Authorization for the next potential release under the selected accounting theorem |
| Execute | Versioned numerical mechanism and evidence that its required assumptions hold |
| Commit | Durable linkage among the released artifact, transcript, and accounting state |
| Recover | Policy preventing rollback or duplicate fresh releases from escaping the ledger |

Test crashes before release, after release but before acknowledgment, and during accounting persistence. Review whether an operator can restore a model checkpoint while silently restoring an older privacy ledger. Protect noise seeds and private logs separately from public reproducibility artifacts. Finally, retain the complete assumptions with the model: an isolated epsilon value is not an interpretable guarantee.

## Continue reading

- [Secure Aggregation and Input Validation](Secure-Aggregation-and-Input-Validation)
- [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle)
- [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation)
- [Poisoning Resistance and Robust Learning](Poisoning-Resistance-and-Robust-Learning)

## Primary references

1. NIST (2025), [SP 800-226: Guidelines for Evaluating Differential Privacy Guarantees][1].
2. McMahan et al. (2018), [Learning Differentially Private Recurrent Language Models][2].
3. Wang, Balle, and Kasiviswanathan (2019), [Subsampled Rényi Differential Privacy and Analytical Moments Accountant][3].
4. Mironov (2017), [Rényi Differential Privacy][4].
5. Rogers et al. (2016), [Privacy Odometers and Filters: Pay-as-you-Go Composition][5].
6. Whitehouse et al. (2023), [Fully-Adaptive Composition in Differential Privacy][6].
7. Dwork and Roth (2014), [The Algorithmic Foundations of Differential Privacy][7].
8. Mironov (2012), [On Significance of the Least Significant Bits for Differential Privacy][8].
9. Canonne, Kamath, and Steinke (2020; revised 2024), [The Discrete Gaussian for Differential Privacy][9].
10. Kairouz, Liu, and Steinke (2021), [The Distributed Discrete Gaussian Mechanism for Federated Learning with Secure Aggregation][10].
11. Andrew et al. (2021), [Differentially Private Learning with Adaptive Clipping][11].

[1]: https://csrc.nist.gov/pubs/sp/800/226/final
[2]: https://arxiv.org/abs/1710.06963
[3]: https://proceedings.mlr.press/v89/wang19b.html
[4]: https://arxiv.org/abs/1702.07476
[5]: https://arxiv.org/abs/1605.08294
[6]: https://proceedings.mlr.press/v202/whitehouse23a.html
[7]: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
[8]: https://www.microsoft.com/en-us/research/publication/on-significance-of-the-least-significant-bits-for-differential-privacy/
[9]: https://arxiv.org/abs/2004.00010
[10]: https://proceedings.mlr.press/v139/kairouz21a.html
[11]: https://papers.neurips.cc/paper_files/paper/2021/hash/91cff01af640a24e7f9f7a5ab407889f-Abstract.html
