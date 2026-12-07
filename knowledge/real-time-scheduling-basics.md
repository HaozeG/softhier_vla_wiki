---
type: concept
tags: [real-time, scheduling, deadline, wcet, edf, reservation, multiprocessor, background, community]
sources: [https://docs.kernel.org/scheduler/sched-deadline.html, https://www-users.york.ac.uk/~rd17/papers/MPSurveyv5.0.pdf, https://en.wikipedia.org/wiki/Real-time_computing, https://en.wikipedia.org/wiki/Worst-case_execution_time, https://en.wikipedia.org/wiki/Cyclic_executive, https://en.wikipedia.org/wiki/Rate-monotonic_scheduling, https://en.wikipedia.org/wiki/Earliest_deadline_first_scheduling, https://en.wikipedia.org/wiki/Work-conserving_scheduler, ../resources/co-optimization/ads-tile-scheduling.md]
---
# Real-time scheduling basics

## Summary
Real-time scheduling decides when and where each job of a set of recurring tasks runs so that timing constraints are met, and analyses whether they always will be. This note collects the standard vocabulary and design families needed to read scheduling papers for DNN workloads such as [ADS-Tile](../resources/co-optimization/ads-tile-scheduling.md). Layout: the task model; how strict a deadline is (hard, firm, soft); single-processor designs (time-triggered cyclic executive, fixed priority, earliest deadline first); reservation servers; work-conserving or not; multiprocessor designs (partitioned, global, hybrid) and the assumptions classical theory makes; end-to-end chains; and where ADS-Tile places itself.

Sources and evidence: the Linux kernel SCHED_DEADLINE documentation (primary, a development snapshot), the Davis and Burns survey of multiprocessor hard real-time scheduling (ACM Computing Surveys 2011, author version), Wikipedia pages (community tier; marked "(Wikipedia)" below) and the ADS-Tile source note. Nothing here is derived; each claim names its source.

```text
real-time scheduling designs
|
|-- one processor: when does each job run?
|   |-- time-triggered: cyclic executive
|   |     slots fixed offline in a table, no runtime decisions
|   |-- priority-driven (decided online)
|   |     |-- fixed task priority: RM, DM
|   |     `-- fixed job priority: EDF
|   `-- reservation-based: budget per period
|         CBS (SCHED_DEADLINE) throttles overruns;
|         GRUB lets others reclaim unused budget
|
`-- many processors: where may a job run?
    |-- partitioned: task pinned to one CPU
    |     allocation is bin packing; not work-conserving
    |-- hybrid: semi-partitioned (split a few tasks),
    |           clustered (global inside a cluster)
    `-- global: any job on any CPU (job-level migration)
          migration and shared-queue overhead
```

## Task model
The vocabulary below is shared by the kernel documentation (§3.1) and Davis and Burns (§2.2).

| Term                                       | Meaning                                                                                                                                    | Source                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| task, job                                  | A task gives rise to a potentially infinite sequence of invocations; each invocation is a job                                              | Davis and Burns §2.2                  |
| periodic, sporadic                         | Periodic: jobs arrive strictly every period. Sporadic: a job may arrive any time after a minimum inter-arrival time since the previous one | Davis and Burns §2.2; kernel §3.1     |
| relative deadline D, absolute deadline     | D is measured from a job's arrival; the absolute deadline is arrival plus D                                                                | kernel §3.1                           |
| implicit, constrained, arbitrary deadlines | D equal to the period; D at most the period; D unrestricted                                                                                | Davis and Burns §2.2                  |
| WCET (worst-case execution time) C         | The longest the task can take on a given platform; the kernel defines it as the maximum job computation time                               | kernel §3.1; Wikipedia                |
| utilisation, bandwidth                     | C divided by the period; the kernel also calls runtime over period "bandwidth"                                                             | Davis and Burns §2.2; kernel §3.1, §4 |
| worst-case response time R                 | Longest time from a job's arrival to its completion                                                                                        | Davis and Burns §2.2                  |
| hyperperiod                                | Least common multiple of the task periods; after it the arrival pattern repeats                                                            | Davis and Burns §2.2                  |

**Why WCET is hard to obtain (Wikipedia).** WCET comes from static analysis (reasoning over the code plus a hardware timing model) or from measurement of code segments on the real hardware. Caches, pipelines and branch prediction improve the average case but make the worst case hard to model, tasks that share a cache affect each other's WCET, and multicore analysis is called "particularly difficult". Estimates are therefore pessimistic.

## How strict is a deadline
| Class | Definition (Wikipedia, Real-time computing)                                                                      | Examples given                          |
| ----- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| hard  | Missing a deadline is a total system failure                                                                     | engine control, pacemakers              |
| firm  | Infrequent misses are tolerable but may degrade quality of service; a result is worth nothing after its deadline | an assembly line that ejects a bad part |
| soft  | A result's usefulness degrades after its deadline, degrading quality of service                                  | live audio and video, video games       |

The kernel documentation does not define these classes. It speaks of a "hard schedulability property" (§3.4) that holds when a task's reserved runtime is at least its WCET and admission control passes.

## Single-processor designs
- **Time-triggered cyclic executive.** A repeating sequence of activities at a set frequency, organised as a major cycle containing minor cycles (Wikipedia). ADS-Tile describes the reservation form it calls Cyc.: an offline reservation table pins each task to a fixed budget on fixed resources, preemption is forbidden, slot boundaries are enforced by a timed switch, and a task that overruns is terminated so it cannot delay others; scheduling overhead is negligible and latency does not depend on load ([ADS-Tile §III-A1](../resources/co-optimization/ads-tile-scheduling.md)).
- **Fixed task priority: rate monotonic (RM).** Shorter period gets higher priority. Among static-priority schemes RM is optimal: if any can meet all deadlines, RM can. Liu and Layland's sufficient test is utilisation at most n(2^(1/n) - 1), which tends to about 69% for many tasks; it assumes deadlines equal periods and free context switches (Wikipedia). Deadline monotonic is optimal when deadlines are at most periods (Wikipedia).
- **Fixed job priority: earliest deadline first (EDF).** The ready job with the nearest absolute deadline runs. On a preemptive uniprocessor EDF is optimal, and with deadlines equal to periods it meets all deadlines if and only if total utilisation is at most 1 (kernel §3.2; Wikipedia). With deadlines shorter than periods, utilisation alone is not enough; the kernel gives a sufficient density test and notes exact tests are too costly online (§3.2). Under overload, which jobs miss is "largely unpredictable", whereas fixed priority sheds the low-priority tasks (Wikipedia).

## Reservation servers
- **CBS (constant bandwidth server).** SCHED_DEADLINE is EDF plus CBS (kernel §1). Each task reserves a runtime per period; CBS computes a scheduling deadline for EDF and throttles a task that exhausts its runtime until its next period, so a task gets "at most its runtime every period", which the kernel calls bandwidth isolation (§2.1). Admission control caps the sum of runtime over period (§4).
- **GRUB (greedy reclamation of unused bandwidth).** With reclaiming enabled, running tasks use the bandwidth of tasks that are currently inactive (kernel §2.2). ADS-Tile groups CBS, IRIS and GRUB as dynamic reservation servers that reclaim unused time budget but keep each task's processing resources fixed ([ADS-Tile §I](../resources/co-optimization/ads-tile-scheduling.md)).

## Work-conserving or not
A work-conserving scheduler never leaves a processor idle while a ready job waits (Davis and Burns §2.3; Wikipedia). Non-work-conserving schedulers sometimes leave resources idle on purpose, which can improve predictability and reduce jitter (Wikipedia). Partitioned multiprocessor scheduling is not work-conserving, because a processor may idle while ready tasks are allocated elsewhere (Davis and Burns §2.3).

## Multiprocessor designs
Multiprocessor scheduling solves two problems: allocation (which processor) and priority (when, in what order) (Davis and Burns §2.3).

| Design           | Rule                                                                                                         | Main cost the survey names                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| partitioned      | No migration: each task is statically allocated to one processor, then scheduled by a uniprocessor algorithm | Allocation is analogous to bin packing and NP-hard (§5); heuristics such as first-fit decreasing are used; spare capacity fragments (§7.1) |
| global           | Jobs may migrate between processors (the survey's "global" means job-level migration)                        | Overheads of migration and a shared run queue (§9.2); the Dhall effect, later found to be a problem of high-utilisation tasks (§1.1)       |
| semi-partitioned | Partitioned, but a few tasks are split across processors to use fragmented spare capacity                    | (§7.1)                                                                                                                                     |
| clustered        | Global scheduling within a cluster of processors                                                             | Named as a direction: migration only within a limited cluster (§10.1)                                                                      |

- **Guarantee on many processors.** For global EDF, utilisation below the processor count does not guarantee that deadlines are met; the kernel instead states an upper bound on tardiness (§3.3).
- **Measured overheads.** On a 32-thread test bed, partitioned EDF worked best for hard real-time task sets and clustered EDF was effective for soft ones; global EDF suffered from global-queue overhead. The survey's conclusion: overheads are a significant issue (Davis and Burns §9.2).
- **Assumptions of the classical model.** A job runs on at most one processor at a time (no intra-task parallelism), and the cost of preemption, migration and scheduling is assumed negligible or folded into WCET (Davis and Burns §2.2). The survey lists as open issues task models that express the benefit and overhead of running parts of a task in parallel, such as phases with a speedup function of the degree of parallelism, and the need to account for migration overheads (§10.1).

## End-to-end chains
Many systems impose deadlines on chains of tasks rather than on single tasks. In ADS-Tile's workload model, each chain from a sensor to an actuator or display has one end-to-end deadline, which is split into per-task latency budgets and sub-deadlines; the DAG is unrolled over the hyperperiod into a static set of job instances ([ADS-Tile §II-C2](../resources/co-optimization/ads-tile-scheduling.md)). ADS-Tile cites response-time analysis of ROS 2 processing chains under reservation-based scheduling (Casini et al.) as prior work in this line.

## Where ADS-Tile places itself
ADS-Tile states that static reservation schedulers fix the degree of parallelism (tiles per task) to WCET and over-provision; reservation servers reclaim time but not space; work-conserving tile-accelerator schedulers assume reallocation is cheap; and all assume independent per-task deadlines ([ADS-Tile §I](../resources/co-optimization/ads-tile-scheduling.md)). It specifies timing as an end-to-end latency constraint with a probability guarantee on timeouts, "similar to firm real-time systems" (§II-B). Its offline and runtime stages are laid out in [scheduling colocated DNNs on a tile-based chip](multi-dnn-scheduling-on-tile-chips.md).

## Open questions
- **Firm or soft?** ADS-Tile calls its timing model similar to firm real-time. In the Wikipedia definition a firm result is worth nothing after its deadline. ADS-Tile's evaluation also tests a policy that lets late tasks keep running while downstream tasks wait for them, which treats late results as still useful, closer to the soft definition. Its two drop policies are named "Hard" and "Soft" (§V-C4), which are not the hard and soft classes above. Not resolved against a primary real-time text.
- **Davis and Burns is from 2011.** Later work on parallel (DAG and gang) real-time task models is not covered here.
