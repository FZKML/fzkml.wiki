# Personalized Federated Learning and Client Heterogeneity

> **Scope:** This chapter proposes research designs for FZKML. The methods cited are prior research, and the experiments and proof relations below are conceptual proposals rather than claims of implemented project capabilities.

A federation may need a family of useful models rather than one shared prediction rule. Personalization makes that choice explicit: participants can share statistical information while retaining parameters or adaptation procedures tailored to their tasks. It changes what is optimized, what constitutes a deployable artifact, and what a proof of correct training should mean.

The basic shared objective is introduced in [Federated Learning Foundations](Federated-Learning-Foundations). Here the central question is which differences should remain local and which should contribute to shared learning.

## 1. Choose the object being learned

| Design | Shared object | Participant-specific object |
|---|---|---|
| Global model | One parameter vector | None unless an adaptation stage is added |
| Local-only baseline | No learned parameters | Entire model |
| Multi-task learning | Structure relating tasks | A model for each task |
| Clustered learning | Several group models | Assignment to a group, possibly followed by adaptation |
| Meta-learning | An initialization or learning procedure | Parameters after adaptation |
| Partial personalization | Selected layers or representations | Local head, normalization state, or other parameters |

These are different objectives and deployment contracts. MOCHA develops federated multi-task learning with statistical relationships between tasks and systems constraints. [1] IFCA alternates cluster assignment and model optimization; its guarantees depend on the problem assumptions, rather than establishing that every federation contains discoverable stable clusters. [2] Per-FedAvg instead seeks an initialization that supports rapid local adaptation. [3]

An experiment should identify its intended deployment case before selecting among these designs. Existing clients with persistent state and new clients with only a few adaptation examples are different populations.

## 2. Separate statistical and systems heterogeneity

Statistical heterogeneity includes differences in feature distributions, label frequencies, conditional relationships, dataset size, and temporal drift. Systems heterogeneity includes compute capacity, connectivity, memory, availability, and support for particular numerical operations. MOCHA explicitly treats several systems challenges alongside statistical task relationships. [1]

A slower device does not necessarily need a different prediction rule. Conversely, identical devices may serve different populations. Treating these axes separately helps expose scheduling bias: if fast participants appear more frequently, the effective training population can change even when the nominal client weights do not.

For a proposed FZKML study, vary statistical shift while holding participation fixed, then vary participation while holding the data partition fixed. Include their combination only after the individual effects are measurable.

## 3. Regularized personalization: similar formulas, different objectives

Let $F_i(v)$ denote client $i$'s empirical loss. For $\lambda>0$, one useful family links a personal model $v_i$ to a shared reference $w$ through a penalty:

$$
F_i(v_i)+\frac{\lambda}{2}\lVert v_i-w\rVert_2^2.
$$

The role of $w$ distinguishes methods. In an equal-client-weight formulation, pFedMe optimizes a shared variable through locally minimized regularized objectives:

$$
\min_w\frac{1}{K}\sum_{i=1}^{K}
\min_{v_i}\left\{F_i(v_i)+\frac{\lambda}{2}\lVert v_i-w\rVert_2^2\right\}.
$$

The inner minimum forms a Moreau-envelope objective. The shared target therefore reflects this personalized optimization problem, with practical computation using approximate local solves. [4]

Ditto separates a global learning objective from personal regularized objectives. For the standard weighted global-loss choice, it can be expressed as:

$$
w^*\in\arg\min_w\sum_i q_iF_i(w),
\qquad
v_i^*\in\arg\min_v\left\{F_i(v)+\frac{\lambda}{2}\lVert v-w^*\rVert_2^2\right\},
$$

where $q_i\geq0$ and $\sum_iq_i=1$. Its global target need not equal pFedMe's. Ditto studies accuracy, performance disparities, and poisoning robustness, including theory for a class of linear problems; this is not a universal fairness or attack-resistance guarantee. [5]

### A hypothetical quadratic example

Suppose three equally weighted clients have losses $F_i(v)=\tfrac12(v-a_i)^2$ with $a_i\in\{0,4,8\}$. The ordinary global minimizer is $w=4$. With this reference fixed and $\lambda=1$, differentiating the personal objective gives:

$$
v_i=\frac{a_i+\lambda w}{1+\lambda},
\qquad (v_1,v_2,v_3)=(2,4,6).
$$

Mean unregularized local loss falls from $16/3$ at the shared model to $4/3$ at these personalized models. This calculation illustrates shrinkage toward a common reference; it is not a generalization result. With noisy finite datasets, weaker regularization can increase overfitting. Larger $\lambda$ pulls the models closer to $w$, while the limit toward zero removes that coupling.

## 4. Compatibility extends beyond matching tensor shapes

Aggregation needs agreed parameter meanings. Two models can have identical shapes while their hidden neurons represent permuted features. FedMA explicitly explores matching hidden elements before averaging, showing why coordinate compatibility deserves attention. [6] Model version, feature encoding, label semantics, and initialization belong in the aggregation contract.

Partial personalization adds a second contract: which state is shared and which remains local. FedBN retains local batch-normalization components to address feature-distribution differences in its studied setting. It should not be treated as a general remedy for all label or concept shifts. [7]

For a FedBN-style design, a shared checkpoint alone may be insufficient to reproduce a participant's predictions; the appropriate local normalization state is also needed. Similarly, a personalized adapter requires the correct base model and compatible local components. See [Federated Generative Models and Adapter Training](Federated-Generative-Models-and-Adapter-Training).

State availability is a design constraint. Federated Reconstruction studies partially local models with local parameters reconstructed for new users, addressing settings where persistent local state cannot be assumed. [8] A proposal should specify recovery after device replacement, local-state loss, or a base-model upgrade.

## 5. Evaluate both familiar and unseen participants

Two evaluation questions require different splits:

- **Seen-participant performance:** how well does each trained participant predict held-out observations?
- **Unseen-participant adaptation:** how well does the shared artifact support a participant whose data did not contribute to federation training?

For the second question, hold out entire participants before training. Within each evaluation participant, separate adaptation data from query data used to measure performance. Reusing query examples to select local step counts, regularization, clusters, or checkpoints turns the test into training feedback. For temporally ordered tasks, preserve the prediction timeline as well.

This proposed evaluation protocol follows the deployment distinction motivated by meta-learning and reconstruction methods, without assuming that their published benchmarks settle the appropriate split for FZKML. [3], [8] Define whether new clients have labels, how many examples they receive, and whether their adaptation changes the shared model.

Compare global inference, global-model fine-tuning, local-only training, and the proposed personal method under comparable data and compute budgets. Report performance before and after adaptation, client-weighted and example-weighted means, lower-tail performance, and variation across seeds. Also report the fraction of clients harmed relative to their local-only baseline. A higher federation-wide mean can coexist with substantial local losses.

Keep model selection on a separate validation population. A method that receives more local labels or more tuning trials has an advantage that should be visible in the comparison.

## 6. Personalization changes the privacy analysis

Keeping a head local reduces what is transmitted, but the head can still affect shared gradients or messages. Cluster assignments, adaptation metrics, and personalized predictions are potential disclosures. Describe the full observer transcript using [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

The privacy unit must remain explicit. Protecting one record is different from protecting an entire client's contribution. A client may affect the shared representation, a group model, and subsequent model-selection decisions. Count releases according to the mechanism and observer, not merely the number of globally published checkpoints.

The post-processing property of differential privacy applies when subsequent processing uses the protected output and no additional access to the protected data. [9] If a client fine-tunes a differentially private shared model on its own raw records and releases that personal model, privacy for those records does not follow solely from the shared model's guarantee. The new access and release require analysis. This distinction does not imply that purely local adaptation necessarily discloses anything to a remote observer; the observed outputs determine the question.

## 7. Define correctness for different local objectives

A proposed personalized-training proof should bind a client's authorized objective, regularization coefficient, shared checkpoint, local-state commitment, optimizer, numerical rules, and data commitment. The verifier must know which parameters are eligible for aggregation and which are retained privately.

Proving that every participant executed the same loss can be incorrect when the policy intentionally authorizes different local objectives. Conversely, accepting arbitrary client-selected objectives does not establish that the federation followed an agreed learning policy. Bind the policy identifier and its allowed variation.

The relation should also distinguish a prescribed finite optimization procedure from a claim of optimality. Correctly executing ten gradient steps does not prove a local or global minimum. A proof that a participant selected the lowest validation loss among candidates establishes only that comparison over the committed candidates and data; it does not establish future performance.

## 8. Proposed FZKML experiments

Begin with the quadratic example to validate objective and state binding, then use controlled feature, label, and conditional shifts. Compare a global model, local-only baseline, regularized personalization, and a partially local model. Vary adaptation-data quantity and client availability separately.

Add protocol tests that swap local-state commitments, mix base-model versions, change a regularization coefficient, or aggregate a parameter declared local. Measure which deviations the proof relation rejects. Finally, compare learning quality, personalization benefit distribution, shared versus local storage, communication, and proof cost. These experiments would establish a concrete scope of evidence for a personalized FZKML design.

## Continue reading

- [Asynchronous Federated Learning and State Consistency](Asynchronous-Federated-Learning-and-State-Consistency)
- [Privacy Attacks and Leakage Evaluation](Privacy-Attacks-and-Leakage-Evaluation)
- [Federated Machine Unlearning and Data Withdrawal](Federated-Machine-Unlearning-and-Data-Withdrawal)

## Primary references

1. Smith et al. (2017), [Federated Multi-Task Learning][1].
2. Ghosh et al. (2020), [An Efficient Framework for Clustered Federated Learning][2].
3. Fallah, Mokhtari, and Ozdaglar (2020), [Personalized Federated Learning with Theoretical Guarantees: A Model-Agnostic Meta-Learning Approach][3].
4. Dinh, Tran, and Nguyen (2020), [Personalized Federated Learning with Moreau Envelopes][4].
5. Li et al. (2021), [Ditto: Fair and Robust Federated Learning Through Personalization][5].
6. Wang et al. (2020), [Federated Learning with Matched Averaging][6].
7. Li et al. (2021), [FedBN: Federated Learning on Non-IID Features via Local Batch Normalization][7].
8. Singhal et al. (2021), [Federated Reconstruction: Partially Local Federated Learning][8].
9. Dwork and Roth (2014), [The Algorithmic Foundations of Differential Privacy][9].

[1]: https://arxiv.org/abs/1705.10467
[2]: https://arxiv.org/abs/2006.04088
[3]: https://proceedings.neurips.cc/paper_files/paper/2020/hash/24389bfe4fe2eba8bf9aa9203a44cdad-Abstract.html
[4]: https://arxiv.org/abs/2006.08848
[5]: https://proceedings.mlr.press/v139/li21h.html
[6]: https://arxiv.org/abs/2002.06440
[7]: https://arxiv.org/abs/2102.07623
[8]: https://arxiv.org/abs/2102.03448
[9]: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
