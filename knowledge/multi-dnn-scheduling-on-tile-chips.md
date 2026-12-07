---
type: concept
tags: [scheduling, multi-dnn, colocation, tile-based, real-time, compiler, runtime, recent]
sources: [../resources/co-optimization/ads-tile-scheduling.md]
---
# Scheduling colocated DNNs with end-to-end deadlines on a tile-based chip

## Summary
When many DNNs share one tile-based chip and form chains with one end-to-end (E2E) deadline each, a scheduler can change how many tiles a task uses (its degree of parallelism, DoP), but every change stalls work to move data between tiles. One source so far, [ADS-Tile](../resources/co-optimization/ads-tile-scheduling.md) (autonomous driving, simulated chip), splits the job into an offline compiler that fixes partitions and per-task reservations, and a runtime that adjusts tiles inside each partition. This note lays out each stage as a diagram and a table so the pipeline can be read quickly: the design space; the offline stages; the runtime loop; how one reallocation is carried out; which tools stand in for each stage in the evaluation; open points the source leaves unspecified. Background on reservations, EDF and partitioned scheduling is in [real-time scheduling basics](real-time-scheduling-basics.md). Everything below restates the source; nothing is derived.

## Design space: where and when tiles may move
ADS-Tile frames scheduling as choosing, for each task, a tile count and a time budget, and frames prior schedulers as two corners of that space ([source §II-C5, §IV-B](../resources/co-optimization/ads-tile-scheduling.md)).

| Scheduler                                  | Where tiles may move (space)                     | When tasks may be rescheduled (time)                                                                                     | Stated cost                                            |
| ------------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Cyc. (static reservation)                  | nowhere: fixed tiles per task and partition      | never: fixed slots, overruns killed                                                                                      | idle reserved capacity; no slack sharing               |
| Tp-driven (work-conserving, Planaria-like) | anywhere on the chip                             | on every arrival or completion                                                                                           | frequent chip-wide reallocation stalls                 |
| ADS-Tile                                   | inside a partition only (configurable isolation) | after a task's Earliest-Ready-Time, when a trigger fires; minimum tiles that meet the sub-deadline (elastic reservation) | idle tiles of other partitions cannot be used (§IV-B1) |

## Offline: from models to a reservation table
```text
OFFLINE, once per workload (GHA compiler)
+------------------+    +----------------------------------------------------+
| DNN models       |--> | multi-version compile (IV-D2): DoP candidates      |
| (per task v)     |    | c_v, chunk boundaries, resharding maps, profiles   |
|                  |    | L_v(q, c_v)                                        |
+------------------+    +----------------------------------------------------+
  | + inputs: DAG, D_e2e per chain, q, M tiles
  v
+----------------------------------------------------------------------------+
| Phase I  chain by chain, in priority order (x chains):                     |
|   min max c_v  s.t. budgets fit D_e2e, l_v >= L_v(q, c_v);                 |
|   tasks shaped by an earlier chain keep their (c_v, l_v)                   |
+----------------------------------------------------------------------------+
  | shapes (c_v, l_v) + start offsets, one bin per chain instance
  v
+----------------------------------------------------------------------------+
| Phase II  times frozen: merge bins -> partitions x_vs, |B_s|               |
|   min w1*capacity - w2*affinity + w3*imbalance                             |
+----------------------------------------------------------------------------+
  | partitions (their total may still exceed M tiles)
  v
+----------------------------------------------------------------------------+
| Phase III  map frozen: scale sizes to fit M, repack in time                |
|   (first-fit decreasing; a task may switch DoP version)                    |
+----------------------------------------------------------------------------+
  | reservation table: x_vs, ERT t_v, sub-deadline ddl_sub,v
  v
+----------------------------------------------------------------------------+
| binding  guillotine-cut the mesh into rectangles; each                     |
|   partition bound to its nearest memory controller                         |
+----------------------------------------------------------------------------+
```
Symbols are the source's: c_v tiles and l_v time budget of task v (not the wiki's latency (l)), L_v(q, c_v) its q-quantile latency bound, x_vs its partition, |B_s| partition size, M tiles on the chip.

| Stage                 | Decides                                                    | Rule                                                                                                                                                                                   | Kept fixed             | Output                                               | Source                   |
| --------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------- | ------------------------ |
| Multi-version compile | DoP candidates, operator-chunk boundaries, resharding maps | dataflow-mapping search per DoP; drop candidates that do not cut latency by a threshold                                                                                                | the models             | implementations and latency profiles L_v(q, c_v)     | §IV-D2                   |
| Phase I               | each task's (c_v, l_v)                                     | per chain, minimise peak tiles so the chain meets D_e2e; chains in priority order; already-shaped tasks keep their shape and their budget is subtracted from the next chain's deadline | earlier chains' shapes | shapes and start offsets; one bin per chain instance | §III-B2, Eq. 3-5, Alg. 1 |
| Phase II              | partition of each task, partition sizes                    | with times frozen, cut the timeline into windows; capacity must hold in every window; weigh total size, affinity (DAG edges kept inside a partition) and utilisation balance           | shapes, start times    | partitions                                           | §III-B3, Eq. 6-7         |
| Phase III             | final sizes and start times                                | scale sizes so they sum to M, then first-fit-decreasing repacking inside each partition; tasks may be reshaped                                                                         | partition of each task | reservation table (partition, ERT, sub-deadline)     | §III-B4                  |
| Binding               | physical tiles per partition                               | guillotine cuts into rectangles; nearest memory controller                                                                                                                             | partition sizes        | partition layout                                     | §III-B5                  |

The same GHA output also configures the two baselines: one partition for Tp-driven, partitions without time overlap for Cyc. (§III-B3).

## Runtime: one local scheduler per partition
```text
RUNTIME
+----------------------------------------------------------------------------+
| host scheduler: sets up partitions from the reservation table,             |
|   routes data between sensor engines, DRAM and partitions                  |
+----------------------------------------------------------------------------+
  | event-time stamped inputs    one local scheduler per partition
  v                              (x S, on the RISC-V of its 1st tile)
+--------------------+  +----------------------------------------------------+
| stream buffer      |->| progress monitor: CheckAct (preds done),           |
| by event time      |  | Getddl (task and chain deadlines)                  |
+--------------------+  +----------------------------------------------------+
                          | Q_active (a task leaves on finish or E2E miss)
                          v
+----------------------------------------------------------------------------+
| at each scheduling point:                                                  |
| 1 admission: Q_ready = active tasks whose ERT t_v has passed               |
| 2 ChkTrigger(new arrivals, free tiles, now)?  no -> keep allocation        |
| 3 yes: sort Q_ready by sub-deadline                                        |
| 4 while tiles remain: FitQuota = smallest DoP that meets the               |
|     sub-deadline, from remaining load and slack                            |
| 5 leave the remaining tiles idle for coming urgent tasks                   |
| 6 PM.Reallocate(new allocation map)  -> reallocation diagram               |
+----------------------------------------------------------------------------+
 sub-deadlines are soft; tiles never cross partition boundaries
```

| Step               | What happens                                                                                                                                                 | Mechanism it belongs to                  | Source                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- | ------------------------- |
| Host set-up        | partitions created from the reservation table; data routes configured                                                                                        | offline baseline                         | §IV-C, Fig. 9a            |
| Progress monitor   | inputs buffered by event time; a task is activated when its predecessors are done; task and chain deadlines derived; a task leaves on completion or E2E miss | DAG awareness                            | §IV-C, Fig. 9b            |
| Admission          | only tasks past their ERT may share the partition's tiles                                                                                                    | elastic reservation (when)               | §IV-B2, Alg. 2 line 5     |
| Trigger            | decides whether to reschedule at all, from new arrivals, free tiles and time                                                                                 | elastic reservation (when)               | Alg. 2                    |
| Quota              | tasks in sub-deadline order get the smallest DoP that meets their sub-deadline                                                                               | elastic reservation (how much)           | §IV-B2, Alg. 2 lines 9-15 |
| Residual           | leftover tiles stay idle for coming urgent tasks, instead of being handed out                                                                                | elastic reservation; non-work-conserving | §IV-B2                    |
| Soft sub-deadlines | a late task may use slack of later stages while the E2E deadline allows                                                                                      | slack sharing along DAG edges            | §IV-C                     |
| Boundary           | no task or tile crosses a partition                                                                                                                          | configurable isolation (where)           | §IV-B1                    |

## One reallocation, step by step
```text
REALLOCATION inside one partition (only at operator-chunk boundaries)

time ->
task A  [ chunk k, DoP a   ][ stall ][ chunk k+1, DoP b  ]  rescheduled
task B  [ running          ][ stall ][ running ...       ]  not rescheduled
                               |
                               v
+----------------------------------------------------------------------------+
| stall of the whole partition:                                              |
|   1 checkpoint A's partial results held in the old tiles' SRAM             |
|   2 reshard and migrate them over the NoC (pattern compiled offline)       |
|   3 L2P table: place A's logical tiles near their previous tiles           |
+----------------------------------------------------------------------------+
then every task in the partition resumes
```
- All tasks in the partition stall during a reallocation, including those whose allocation does not change ([source §IV-D1](../resources/co-optimization/ads-tile-scheduling.md)).
- Switching happens only at operator-chunk boundaries (a chunk is a contiguous run of operators, not an action chunk). Because of this, the compiler precomputes the resharding between every pair of DoP versions of adjacent chunks, and a chunk runs unpreempted, so no register backup or runtime compilation of migration traffic is needed (§IV-D2).
- A logical-to-physical tile table inside each partition lets the runtime put a task on any free tiles and choose a placement close to the previous one, which the source says reduces migration (§IV-D3).

## How the evaluation stands in for each stage
The source has no chip and no released compiler; its results come from simulation, with existing tools producing the inputs of its own algorithms ([source §V-A](../resources/co-optimization/ads-tile-scheduling.md)).

| Stage                                                    | What fills it in the evaluation                                                                                                                                                                               | Origin of the tool                                           | Source       |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------ |
| Mapping search and per-DoP profiling, giving L_v(q, c_v) | per-operator latency tables: CoSA generates a dataflow mapping for each operator at each tile count, evaluated on Timeloop (§IV-D2 itself names no tool)                                                      | existing frameworks (CoSA, ISCA 2021; Timeloop, ISPASS 2019) | §IV-D2, §V-A |
| Interference term I_v of Eq. 1                           | ADS-like packet traffic injected into a 2D-mesh BookSim model from idle to saturation; per-hop latency distributions fitted                                                                                   | existing NoC simulator                                       | §II-C3, §V-A |
| GHA Phases I-III                                         | the authors' own algorithms                                                                                                                                                                                   | this paper                                                   | §III-B       |
| Runtime scheduler and reallocation cost                  | run inside Tile-stream, the authors' event-driven simulator (microsecond granularity); reallocation cost = decision (under 10 us) + checkpoint to DRAM + NoC migration scaled linearly with checkpoint volume | this paper; not stated as released                           | §V-A         |

## Open questions
Points the source does not specify:
- the rule inside ChkTrigger that decides whether a reschedule is worth its cost (Alg. 2);
- how Phase I's SolveSubChain is solved, and the priority function that orders chains (Alg. 1);
- the Phase II weights w1 to w3, the affinity coefficients and how the partition count S is searched (Eq. 7).
