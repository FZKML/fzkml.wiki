# Scalability and Distributed Proving

**Scope:** This chapter proposes a method for studying scale in federated zero-knowledge machine learning. It does not report FZKML throughput, production capacity, or an implemented distributed prover. Numerical examples below are illustrative calculations. See [Project Status and Evidence](Project-Status-and-Evidence) for demonstrated repository capabilities.

Scaling a system means preserving its intended guarantees while increasing a specified workload. Increasing client count, model dimension, local training steps, proof concurrency, and history length stresses different components. A faster verifier does not imply faster training, lower prover memory, or greater participation by resource-constrained clients.

## 1. Name the dimension being scaled

| Dimension | Likely pressure to measure |
| --- | --- |
| Eligible and active clients | Enrollment, scheduling, communication, cohort agreement, verification queue |
| Model and update dimension | Local computation, witness size, commitments, range checks, aggregation traffic |
| Local examples and optimizer steps | Execution trace length, witness construction, proof time, memory |
| Concurrent proof jobs | Memory contention, accelerator utilization, disk and network bandwidth |
| Training rounds and history | Checkpoints, release records, recursive state, replay protection |
| Number of observers or verifiers | Proof distribution, public-input availability, artifact caching |
| Failure and retry rate | Wasted work, recovery state, privacy accounting, tail latency |

FedScale provides research infrastructure for studying federated datasets, realistic partitions, and heterogeneous execution. Its broader lesson for an FZKML experiment is to evaluate learning and system behavior together: a fast run over a convenient simulated population may not characterize the target federation. [1]

## 2. Distinguish four kinds of parallelism

These approaches solve different problems and have different trust boundaries.

| Approach | Work being distributed | Security and systems question |
| --- | --- | --- |
| Independent client proofs | Different clients prove separate local transitions | Are all jobs bound to the correct round, model, policy, and eligibility? |
| Distributed proof generation | Several workers cooperate on one proof computation | Which workers see the witness, and how are faulty workers handled? |
| Collaborative private proving | Parties jointly prove a statement over secrets held by different parties | What MPC, corruption, abort, and communication assumptions apply? |
| Recursive composition or proof aggregation | Prior proofs are combined or verified within another proof | What relation, coverage, and public inputs does the final object establish? |

DIZK studies distributing proof generation across a cluster, including the memory limitations of a single machine. The deVirgo system in zkBridge exploits data-parallel structure with a distributed proof protocol. These results motivate research directions; their workloads and measurements do not establish the performance of an arbitrary ML circuit. [2], [3]

Collaborative zkSNARKs address a different setting: mutually distrusting parties use secure multiparty computation to prove knowledge of a joint witness without pooling all its secrets in one place. Outsourcing ordinary witness construction or proving to a cluster does not acquire that privacy property automatically. [4]

Likewise, recursive compression can reduce the verifier's final work while adding prover computation. Read [Recursive Proofs and Verifiable Training History](Recursive-Proofs-and-Verifiable-Training-History) before treating “one final proof” as evidence of one cheap training job.

## 3. Measure the complete critical path

A proposed round contains local training, quantization, witness construction, commitment generation, proving, upload, verification, secure aggregation, and release processing. Some stages overlap; others wait for a cohort threshold. Adding their average times can misrepresent the actual critical path.

An illustrative decomposition for one job is:

$$
T(p)=T_{\mathrm{fixed}}+\frac{T_{\mathrm{parallel}}}{p}+T_{\mathrm{coord}}(p).
$$

Here $p$ is the number of effective workers, and the expression assumes ideal division of the parallel portion before separately accounting for coordination. It is a planning model, not a prediction.

Suppose a 100-second job contains 20 seconds that remain serial and 80 seconds of perfectly parallelizable proving work. Eight workers reduce the ideal total to $20+80/8=30$ seconds, a speedup of about $3.33$. If communication and coordination add eight seconds, the total becomes 38 seconds and the speedup about $2.63$. The accelerator improved one stage by a factor of eight; the complete job did not improve by that factor.

Pipeline throughput is another quantity. A prover may finish jobs quickly while an overloaded verifier queue delays acceptance. Conversely, batching verification may increase throughput while delaying individual releases. Report both completed contributions per unit time and the distribution of time from admission to accepted release.

## 4. Treat memory and communication as first-class costs

A useful initial concurrency bound for independent jobs is:

$$
N_{\mathrm{jobs}}\leq
\left\lfloor\frac{M_{\mathrm{available}}-M_{\mathrm{reserve}}}{M_{\mathrm{peak\ per\ job}}}\right\rfloor.
$$

This is an approximate capacity check under a simple additive-memory assumption. Shared parameters, allocator behavior, simultaneous peaks, accelerator memory, and caching can change the actual limit. Measure peak resident and device memory under concurrent load rather than multiplying a single isolated run without checking.

For distributed proving, distinguish input upload, witness exchange, intermediate polynomial or trace data, proof bytes, and public outputs. A short final proof can coexist with substantial internal network traffic. Moving work to another machine can solve local memory pressure while creating a bandwidth bottleneck or exposing private witness material.

Cache public parameters and verification artifacts only under their exact version and integrity identifiers. Any proposed caching of private witnesses needs an explicit retention, tenant-isolation, and access policy. Clearing an application reference is not evidence that all temporary copies, logs, or crash dumps have disappeared.

## 5. Scheduling changes the learning population

Oort studies participant selection that balances statistical utility with execution efficiency. In a system that also requires proofs, completion time includes proof construction and upload. Selecting only fast provers can change which clients contribute, even when every accepted proof is valid. [5]

For a proposed study, record invitations, acceptances, completed training, valid proofs, and final inclusion separately. Compare those rates across the workload-relevant client groups. A dataset concentrated on slower devices can be systematically underrepresented after a deadline, so report utility on the intended population and on affected groups as well as aggregate accuracy.

Scheduling also affects privacy claims. Random invitations do not imply a uniform final cohort after data-dependent selection, client dropout, or proof failure. The sampling model used by an accountant must match what the relevant observer sees and what the release mechanism actually does. See [Differential Privacy Accounting and Release Policy](Differential-Privacy-Accounting-and-Release-Policy).

A deadline is therefore a protocol decision. Define whether the round aborts, waits, or releases with a smaller cohort, and whether the secure aggregation and privacy assumptions still hold in that case.

## 6. Bound work before expensive verification

The following are proposed operational controls to evaluate with the [Reference Architecture and Round Lifecycle](Reference-Architecture-and-Round-Lifecycle):

- Authenticate admission and reject wrong round identifiers, unsupported versions, oversized encodings, and malformed public inputs before expensive processing where possible.
- Limit queued jobs and per-participant resource use, with an explicit policy for fair scheduling and overload.
- Use identifiers that distinguish a computation attempt from an accepted contribution, so retrying a request does not silently count it twice.
- Record accepted results durably before acknowledging completion when crash recovery depends on that decision.
- Define cancellation, timeout, and worker-failure behavior without publishing partial private state.
- Keep retry behavior consistent with the randomness and privacy policy; generating a fresh noisy result repeatedly is not merely a transport retry.

These controls do not establish proof soundness. They reduce the chance that otherwise valid protocol traffic or cheap malformed inputs exhaust the system before cryptographic checks can do their job.

## 7. Preserve the statement across optimizations

A proposed distributed implementation should maintain the following invariants:

1. Every worker uses the intended relation, arithmetic rules, model version, and public-parameter set.
2. Partitioning does not omit operations, change rounding order, or silently loosen range bounds.
3. Intermediate artifacts are bound to the same job and cannot be mixed across clients or rounds.
4. The final proof verifies under the authorized key and exposes the expected public inputs.
5. The aggregation layer includes exactly the accepted, appropriately weighted contributions.
6. Failure recovery does not change eligibility, duplicate contributions, or authorize an unaccounted release.

Changing an arithmetic reduction order can change a fixed-point or floating-point result. Replacing a subcomputation with an approximate kernel changes the relation unless the approximation is explicitly specified and checked. Performance comparisons therefore need a statement-equivalence argument, not only matching model architecture names. See [Proof Engineering and Numerical Semantics](Proof-Engineering-and-Numerical-Semantics).

## 8. Design experiments that expose the bottleneck

The following matrix is a proposed extension to [Benchmarking and Reproducible Evaluation](Benchmarking-and-Reproducible-Evaluation):

| Experiment | Keep fixed | Vary and report |
| --- | --- | --- |
| Proof concurrency | Relation, model, security parameters, job distribution | Job count, throughput, latency quantiles, peak memory, failures |
| Worker scaling | Exact logical proof workload and hardware class | Workers, total CPU/GPU time, network bytes, coordination overhead |
| Federation scaling | Per-client computation and admission policy | Active clients, final cohort, verification backlog, release latency |
| Heterogeneity | Dataset partition and evaluation protocol | Compute/network distribution, deadlines, inclusion rates, utility |
| Failure recovery | Protocol and release rules | Dropouts, worker restarts, duplicate requests, wasted work, correctness |
| History growth | Transition semantics and verification target | Steps, checkpoint costs, recursive prover work, final verification |

Separate cold setup from reusable preprocessing, but report both and state the amortization assumption. Include hardware, dependency versions, memory limits, numerical formats, proof-system parameters, and exact claim coverage. Compare implementations at equivalent guarantees; a proof of an update bound and a proof of every training step are different workloads.

## 9. A proposed progression for FZKML research

Start with bounded synthetic workloads and measure every stage. Next test concurrent independent proof jobs while preserving the reference result. Add heterogeneous completion times and failure recovery before increasing federation size. Explore a distributed prover when evidence identifies a memory or compute bottleneck that it can address. Study collaborative private proving only when the intended trust model requires secrets to remain split across parties.

This sequence makes each expansion answer a concrete question. The research outcome might be a useful throughput improvement, a memory limit, a communication bottleneck, or a finding that another stage dominates. Each result is valuable when its workload and guarantees are precisely stated.

## References

1. Lai et al., [FedScale: Benchmarking Model and System Performance of Federated Learning at Scale][1] (ICML 2022).
2. Wu et al., [DIZK: A Distributed Zero Knowledge Proof System][2] (USENIX Security 2018).
3. Xie et al., [zkBridge: Trustless Cross-chain Bridges Made Practical][3] (CCS 2022), including deVirgo.
4. Ozdemir and Boneh, [Experimenting with Collaborative zk-SNARKs: Zero-Knowledge Proofs for Distributed Secrets][4] (USENIX Security 2022).
5. Lai et al., [Oort: Efficient Federated Learning via Guided Participant Selection][5] (OSDI 2021).

[1]: https://proceedings.mlr.press/v162/lai22a.html
[2]: https://www.usenix.org/conference/usenixsecurity18/presentation/wu
[3]: https://arxiv.org/abs/2210.00264
[4]: https://www.usenix.org/conference/usenixsecurity22/presentation/ozdemir
[5]: https://www.usenix.org/conference/osdi21/presentation/lai
