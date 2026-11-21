# DAPG: Distance-Aware Pruning for Dynamic Graph-Based Approximate Nearest Neighbor Search

> **Anonymous ICLR 2027 submission**

DAPG is a dynamic graph-based approximate nearest neighbor (ANN) index for high-dimensional vector search. It constructs an LSH-seeded single-layer proximity graph and applies a two-stage pruning strategy during graph construction:

1. **Local distance-aware pruning** using a node-specific percentile threshold τ<sub>i</sub> before graph refinement.
2. **Global sparsification** using a degree cap T′ after refinement to control residual high-degree nodes.

For dynamic workloads, DAPG performs localized insert/delete maintenance on affected neighborhoods instead of rebuilding the full index.

---

## Key Results

The current evaluation covers **seven datasets** and **twelve representative ANN baselines**, including static, query-adaptive, and dynamic methods.

- **Static search:** up to **65.6% lower query latency** in the evaluated sweep comparison with LSH-APG.
- **Matched k = 50 comparison on SIFT1M:** **0.9738 recall** at **0.921 ms**, corresponding to **62.0% lower query latency** than LSH-APG.
- **Dynamic maintenance:** up to **715× lower maintenance time** than rebuild-based baselines.
- **MS-MARCO-1M matched-recall comparison with Wolverine++:** DAPG and Wolverine++ achieve mean Recall@100 of **0.9594** and **0.9590**, respectively. DAPG provides **91.5× higher deletion throughput** and **2.78× higher insertion throughput**, while Wolverine++ provides **6.51× higher search throughput**.
- **MS-MARCO-1M comparison with IP-DiskANN:** DAPG and IP-DiskANN both achieve mean Recall@100 of approximately **0.9594**. DAPG provides **1.06× higher deletion throughput** and near-equal insertion throughput, while IP-DiskANN provides **3.37× higher search throughput**.

These results demonstrate a clear trade-off between search throughput and dynamic maintenance performance.


## DAPG Construction Overview

<p align="center">
  <img src="docs/figures/dapg_construction.jpg" width="450">
</p>

<p align="center">
  <em>DAPG construction. LSH provides candidate neighborhoods, local distance-aware pruning filters candidates using node-specific thresholds, and global degree control produces the final sparse proximity graph.</em>
</p>

---

## Method Overview

### 1. LSH-Seeded Candidate Generation

LSH is used as the candidate-generation backend. During graph construction, each node v<sub>i</sub> obtains an LSH-derived candidate set.

### 2. Local Distance-Aware Pruning

For each node v<sub>i</sub>, let

**D(v<sub>i</sub>) = { δ(v<sub>i</sub>, v<sub>j</sub>) | v<sub>j</sub> ∈ N(v<sub>i</sub>) }.**

DAPG computes the node-specific percentile threshold

**τ<sub>i</sub> = Percentile<sub>p</sub>(D(v<sub>i</sub>)).**

The locally retained neighborhood is

**N′(v<sub>i</sub>) = { v<sub>j</sub> ∈ N(v<sub>i</sub>) | δ(v<sub>i</sub>, v<sub>j</sub>) ≤ τ<sub>i</sub> }.**

Because τ<sub>i</sub> is computed from the local candidate-distance distribution, edge retention can adapt to heterogeneous neighborhood geometry.

Importantly, the local filter is applied **before graph refinement**. The retained candidates are used to seed `SearchInBuilding`, which may discover additional graph candidates.

### 3. Graph Refinement

The locally retained candidates seed graph exploration during index construction.

Rather than directly using the locally pruned candidate list as the final neighborhood, DAPG performs graph refinement through `SearchInBuilding`.

This allows the local pruning stage to control the input to graph refinement while still allowing graph search to discover additional candidates.

### 4. Global Sparsification

After graph refinement, DAPG applies global degree control to the refined neighborhood.

For the refined neighborhood N′(v<sub>i</sub>):

**N″(v<sub>i</sub>) = N′(v<sub>i</sub>) if |N′(v<sub>i</sub>)| ≤ T′, otherwise the T′ closest neighbors are retained.**

The adaptive formulation uses

**T′ = ⌈α d̄<sub>local</sub>⌉.**

For controlled static comparisons reported in the paper, a fixed degree cap of **T′ = 48** is used.

The resulting graph satisfies

**|N″(v<sub>i</sub>)| ≤ T′**

and

**d̄<sub>DAPG</sub> ≤ T′.**

This establishes a sparsity bound. It does not by itself guarantee graph connectivity, so post-pruning reachability is evaluated empirically.

---

## Query Processing

DAPG performs LSH-seeded best-first traversal over the pruned graph.

For a query q, the LSH backend generates candidate points. The result heap is initialized with up to `ef` LSH candidates, while graph expansion begins from the closest seed.

Search then expands retained neighborhoods using a frontier ordered by distance to the query.

The expected traversal work is characterized as

**C<sub>Q</sub><sup>DAPG</sup> = O(d̄<sub>DAPG</sub> β(ℓ)).**

Here, d̄<sub>DAPG</sub> is the expected graph out-degree and β(ℓ) is the expected number of graph expansions needed to reach the relevant k-NN region under probe budget ℓ.

The evaluated query variants share the same pruned graph but differ in traversal initialization and entry-point selection:

- DAPG-PSEUDO
- DAPG-AWARE
- DAPG-ANCHOR
- DAPG-LEARNED

---

## Dynamic Maintenance

DAPG supports localized insertion and deletion without full-index reconstruction.

### Insertion

For a new object:

1. Retrieve an LSH candidate set.
2. Construct an initial top-k neighborhood.
3. Apply local pruning.
4. Apply global pruning.
5. Store the retained adjacency list.
6. Add reciprocal edges.
7. Reapply global degree control to affected neighbors when necessary.

### Deletion

For a deleted object:

1. Mark the target vertex inactive.
2. Remove the target from the LSH buckets.
3. Identify the vertices in the target's current adjacency list.
4. Clear the target adjacency list.
5. Remove the target from the identified adjacent neighborhoods.
6. Reapply local pruning to those neighborhoods.
7. Reapply global pruning to those neighborhoods.

DAPG does not maintain a complete reverse-adjacency index and does not generate replacement edges during deletion.

Therefore, stale incoming references outside the identified affected set may remain. Inactive vertices are excluded from query traversal.

The amortized update cost used in the paper is

**E[T<sub>upd</sub>] = O(dC<sub>Q</sub> + d̄<sub>DAPG</sub> log n).**

---

## Theoretical Properties

The paper analyzes three main theoretical properties.

### Degree and Sparsity Bound

After local and global pruning,

**|N″(v<sub>i</sub>)| ≤ min{|N′(v<sub>i</sub>)|, T′} ≤ T′.**

Consequently,

**d̄<sub>DAPG</sub> ≤ T′**

and

**|E″| ≤ |V|T′.**

This guarantees graph sparsity but does not independently guarantee graph connectivity.

### Traversal-Work Decomposition

For LSH-seeded best-first graph search,

**C<sub>Q</sub><sup>DAPG</sup> = O(d̄<sub>DAPG</sub> β(ℓ)).**

This separates traversal work into the average branching factor and the number of graph expansions.

### Conditional Recall Preservation

The recall analysis considers:

- ρ<sub>cand</sub>: candidate coverage
- ρ<sub>loc</sub>: local-pruning preservation
- ρ<sub>reach</sub>: post-pruning reachability

Under the stated sufficient conditions,

**Pr[S(q,G′) = N<sub>k</sub>(q)] ≥ ρ<sub>cand</sub> ρ<sub>loc</sub> ρ<sub>reach</sub>.**

This is a conditional recovery result rather than an unconditional recall or graph-connectivity guarantee.

---

## Build and Space Complexity

Let C<sub>Q</sub> denote the expected number of candidates examined per point during candidate generation and graph refinement.

DAPG construction has complexity

**O(ndC<sub>Q</sub> + nC<sub>Q</sub> log C<sub>Q</sub> + nd̄<sub>DAPG</sub>).**

The three terms correspond to:

1. candidate generation and graph-refinement distance computations,
2. distance sorting for local percentile pruning,
3. materialization of the final pruned adjacency lists.

The graph component requires

**O(nd̄<sub>DAPG</sub>)**

space.

When T′ is fixed,

**d̄<sub>DAPG</sub> ≤ T′,**

so the graph component requires **O(n)** space, excluding vector storage and the underlying LSH structures.

---

## Pruning Ablation

The SIFT1M ablation separates the effects of local and global pruning.

| Variant | Avg. Degree | Max Recall@100 | Rt@0.95 (ms) |
|---|---:|---:|---:|
| Full DAPG | 36.5528 ± 0.0019 | 0.9800 ± 0.0009 | **0.848 ± 0.038** |
| Global-only | 36.5529 ± 0.0020 | 0.9800 ± 0.0009 | 0.881 ± 0.035 |

Across five paired builds under matched degree budgets, Full DAPG and Global-only produce nearly identical average degree and maximum recall.

At matched Recall@100 = 0.95, Full DAPG reduces mean latency from **0.881 ms** to **0.848 ms**, corresponding to a **3.76% reduction**.

These results indicate that local pruning provides a modest matched-recall efficiency benefit at this operating point, while global pruning primarily controls final graph sparsity.

---

## Baselines

The evaluation includes **twelve representative ANN baselines**.

### LSH-Based

- DB-LSH
- LSH-APG

### Graph-Based

- HNSW
- HCNNG
- NSG
- FastNSG
- FastHNSW
- RNNDescent

### Query-Adaptive

- GATE

### Dynamic ANN

- Wolverine++
- FreshDiskANN
- IP-DiskANN

---

## Datasets

The paper evaluates DAPG on seven datasets:

| Dataset | Scale / Role | Similarity |
|---|---|---|
| Audio | Small-scale audio features | L2 |
| MNIST | Small-scale image vectors | L2 |
| Deep1M | 1M embeddings | Cosine |
| SIFT1M | 1M descriptors | L2 |
| Text2Image1M | 1M multimodal embeddings | Cosine |
| MS-MARCO-1M | 1M passage embeddings, dynamic evaluation | Cosine |
| SIFT100M | 100M descriptors | L2 |

---

## Static Comparison with LSH-APG

### Evaluated Sweep Summary

| Dataset | Method | Recall | Query Time (ms) | Index Size (MB) | Build Time (s) | Pruning Rate |
|---|---|---:|---:|---:|---:|---:|
| Deep1M | LSH-APG | 0.9590 | 3.43 | 250 | 230.1 | 0.267 |
| Deep1M | DAPG | 0.9632 ± 0.0057 | 2.30 ± 0.20 | 449 | 98.3-121.5 | 0.30-0.32 |
| MNIST | LSH-APG | 0.9972 | 0.682 | 10 | 6.4 | 0.410 |
| MNIST | DAPG | 0.9984 ± 0.0010 | 0.560 ± 0.29 | 27.77 | 3.2-4.5 | 0.50-0.53 |
| SIFT1M | LSH-APG | 0.9580 | 2.42 | 468 | 105 | 0.210 |
| SIFT1M | DAPG | 0.9870 ± 0.0025 | 0.83 ± 0.00 | 455 | 70-103 | 0.54-0.55 |

The DAPG sweep covers k = 10 to 100, while the reproduced LSH-APG values are reported at k = 50.

The matched-k comparison below therefore provides the direct same-setting comparison.

### Matched Comparison at k = 50

| Dataset | Method | Recall | Query Time (ms) |
|---|---|---:|---:|
| Deep1M | LSH-APG | 0.9590 | 3.43 |
| Deep1M | **DAPG** | **0.9615** | **2.30** |
| MNIST | LSH-APG | 0.9972 | 0.682 |
| MNIST | **DAPG** | **0.9984** | **0.560** |
| SIFT1M | LSH-APG | 0.9580 | 2.42 |
| SIFT1M | **DAPG** | **0.9738** | **0.921** |

At k = 50, the SIFT1M comparison corresponds to a **1.65% relative recall improvement** and a **62.0% query-time reduction**.

---

## Dynamic Evaluation

Dynamic experiments include:

- FIFO sliding-window updates on SIFT1M
- random delete-and-new-insert updates on SIFT1M
- FIFO sliding-window updates on MS-MARCO-1M
- update-intensity sensitivity
- 50-round long-horizon evaluation
- Wolverine++ comparison
- FreshDiskANN comparison
- IP-DiskANN comparison
- DAPG-LAZY
- DAPG-BATCH
- DAPG+HYBRID

For rebuild-based NSG and GATE comparisons, the baselines are rebuilt after each update window, while DAPG performs localized maintenance.

---

## MS-MARCO-1M Dynamic Evaluation

The matched-recall MS-MARCO-1M comparison uses normalized 384-dimensional passage embeddings and a FIFO update workload.

The index begins with 900K active passages. Ten update rounds are performed, with 10K passages removed and 10K new passages inserted in each round.

### Matched-Recall Results

| Method | Recall@100 ↑ | Search OPS ↑ | Delete OPS ↑ | Insert OPS ↑ |
|---|---:|---:|---:|---:|
| **DAPG** | **0.9594** | 238 | **71,120** | 2,393 |
| Wolverine++ | 0.9590 | **1,550** | 777 | 860 |
| IP-DiskANN | **0.9594** | 804 | 66,963 | **2,464** |

### DAPG vs. Wolverine++

DAPG and Wolverine++ achieve mean Recall@100 of **0.9594** and **0.9590**, respectively.

At this matched recall:

- DAPG provides **91.5× higher deletion throughput**.
- DAPG provides **2.78× higher insertion throughput**.
- Wolverine++ provides **6.51× higher search throughput**.

The comparison therefore exposes a search and update trade-off rather than uniform dominance by either method.

### DAPG vs. IP-DiskANN

DAPG and IP-DiskANN both achieve mean Recall@100 of approximately **0.9594**.

At this matched recall:

- DAPG provides **1.06× higher deletion throughput**.
- Insertion throughput differs by only **1.03×**.
- IP-DiskANN provides **3.37× higher search throughput**.

The reported operating points therefore show comparable update throughput with substantially different search throughput.

---

## Wolverine++ Dynamic Evaluation

Supporting code used for the Wolverine++ streaming evaluation is included under

```text
third_party/Wolverine/
```

including

```text
third_party/Wolverine/stream_test.cpp
```

Third-party components remain subject to their original licenses and attribution requirements.

---

## Long-Horizon Graph Robustness

The 50-round SIFT1M evaluation reports:

- average live degree
- zero-degree active nodes
- stale edges
- live edges
- Recall@100
- search throughput
- insertion throughput
- deletion throughput

These measurements characterize graph behavior under repeated dynamic updates rather than establish a formal connectivity guarantee.

DAPG maintains Recall@100 above 0.97 for most rounds and above 0.95 after prolonged updates in the reported experiment.

The percentage of zero-degree active nodes remains below 0.4% under the evaluated update workloads.

---

## Reproducibility

The anonymous repository contains:

- DAPG index construction
- local and global pruning
- graph refinement
- query and search implementation
- localized insertion and deletion maintenance
- dynamic workload drivers
- experiment scripts
- raw CSV outputs
- processed results
- plotting code
- per-round dynamic metrics
- graph statistics
- selected baseline evaluation code

---

## Compilation

The implementation is written in C++ and uses OpenMP for parallel index construction.

Queries are executed serially in the reported experiments.

### Linux

```bash
cd cppCode/DAPG
make
```

### Run

```bash
./dapg <datasetName>
```

Example:

```bash
./dapg sift
```

Dataset-specific paths and experiment parameters should be configured according to the scripts included with the repository.

---

## Dataset Format

The expected binary vector format is:

```text
{int: float size in bytes}
{int: number of vectors}
{int: dimension}
{float[]: vector values stored sequentially}
```

Place converted datasets under the repository dataset directory using the naming expected by the experiment scripts.

---

## Experiment Metrics

### Static Search

Static-search experiments report:

- Recall@k
- query latency
- index size
- build time
- pruning rate
- matched-recall latency
- search throughput
- traversal path length

### Dynamic Search

Dynamic experiments additionally report:

- Recall@100 on the active set
- Search OPS
- Insert OPS
- Delete OPS
- maintenance time
- recall-aware cost efficiency
- graph statistics

---

## Search Throughput and Cost Efficiency

<p align="center">
  <img src="docs/figures/dapg_efficiency_figure.png" width="800">
</p>

<p align="center">
  <em>DAPG search and index-construction efficiency across the evaluated datasets.</em>
</p>

---

## MS-MARCO-1M Dynamic Evaluation

<p align="center">
  <img src="docs/figures/thread_DAPG.png" width="800">
</p>

<p align="center">
  <em>Dynamic maintenance results on MS-MARCO-1M.</em>
</p>

---

## Repository Layout

```text
.
├── cppCode/
│   └── DAPG/
│       ├── Makefile
│       └── src/
│           ├── divGraph.h
│           ├── dapgalg.h
│           ├── Preprocess.h
│           ├── Query.cpp
│           ├── main.cpp
│           └── indexes/
├── dataset/
├── docs/
│   └── result/
├── third_party/
│   └── Wolverine/
├── tools/
├── LICENSE
└── README.md
```

---

## Anonymous Repository

```text
https://anonymous.4open.science/r/DAPG
```
