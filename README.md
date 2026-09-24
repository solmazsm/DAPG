# DAPG: Distance-Aware Pruning for Dynamic Graph-Based Approximate Nearest Neighbor Search

> **Anonymous ICLR 2027 submission**

DAPG is a dynamic graph-based approximate nearest neighbor (ANN) index for high-dimensional vector search. It constructs an LSH-seeded single-layer proximity graph and applies two-stage pruning:

1. **Local distance-aware pruning** using a node-specific percentile threshold $\tau_i$.
2. **Global sparsification** using a degree cap $T'$ to control residual high-degree nodes.

For dynamic workloads, DAPG performs localized insert/delete maintenance on affected neighborhoods instead of rebuilding the full index.

---

## Key Results

The current evaluation covers **seven datasets** and **eleven representative ANN baselines**, including static, query-adaptive, and dynamic methods.

- **Static search:** up to **65.6% lower query latency** in the evaluated sweep comparison with LSH-APG.
- **Matched $k=50$ comparison on SIFT1M:** **0.9738 recall** at **0.921 ms**, corresponding to **62.0% lower query latency** than LSH-APG.
- **Dynamic maintenance:** up to **715× lower maintenance cost** than rebuild-based baselines.
- **MS-MARCO1M:** average Recall@100 of **0.9680** versus **0.9485** for Wolverine++, with approximately **11.0× higher deletion throughput**.

These results should be interpreted together with the parameter settings and workload definitions used in the paper.

---

## Method Overview

### 1. LSH-seeded candidate generation

LSH is used as the candidate-generation backend. For each node $v_i$, DAPG obtains a candidate neighborhood $N(v_i)$.

### 2. Local distance-aware pruning

For node $v_i$, let

$$
\mathcal{D}(v_i)=\{\delta(v_i,v_j)\mid v_j\in N(v_i)\}.
$$

DAPG computes

$$
\tau_i = \mathrm{Percentile}_p(\mathcal{D}(v_i)).
$$

and retains

$$
N'(v_i)=\{v_j\in N(v_i)\mid \delta(v_i,v_j)\le \tau_i\}.
$$

Because $\tau_i$ is computed from the local candidate-distance distribution, edge retention can adapt to heterogeneous neighborhood geometry.

### 3. Global sparsification

After local pruning, DAPG applies

$$
N''(v_i)=
\begin{cases}
N'(v_i), & |N'(v_i)|\le T',\\
\mathrm{Top}_{T'}(N'(v_i)), & |N'(v_i)|>T'.
\end{cases}
$$

The general adaptive formulation uses

$$
T'=\alpha \bar d_{\mathrm{local}}.
$$

For the controlled static comparisons reported in the paper, a fixed cap $T'=48$ is used to maintain a common degree budget.

The resulting graph satisfies

$$
|N''(v_i)|\le T',
\qquad
\bar d_{\mathrm{DAPG}}\le T'.
$$

This establishes a sparsity bound. It does **not** by itself guarantee graph connectivity, so post-pruning reachability is evaluated empirically.

---

## Query Processing

DAPG performs LSH-seeded best-first traversal over the pruned graph. Given a query $q$, LSH produces a candidate set and seed set, after which traversal expands retained neighborhoods using a bounded search frontier.

The expected traversal cost is characterized as

$$
C_Q^{\mathrm{DAPG}}=O\!\left(\bar d_{\mathrm{DAPG}}\beta(\ell)\right)
$$

---

## Dynamic Maintenance

DAPG supports localized insertion and deletion.

### Insertion

1. Retrieve LSH candidates for the new vector.
2. Form an initial top-$k$ neighborhood.
3. Apply local pruning.
4. Apply global sparsification.
5. Add retained edges.
6. Reapply global pruning only to affected neighbors when needed.

### Deletion

1. Remove the target vertex and its incident edges.
2. Identify affected neighbors.
3. Recompute local and global pruning only for those neighborhoods.

The amortized update cost used in the paper is

$$
\mathbb{E}[T_{\mathrm{upd}}]=O\!\left(dC_Q+\bar d_{\mathrm{DAPG}}\log n\right).
$$

---


## Theoretical Properties

The paper analyzes three properties:

- **Degree and sparsity bound**
- **Traversal-work decomposition**
- **Conditional recall preservation**

The recall analysis is conditional on candidate access, local edge preservation, and post-pruning reachability.

DAPG does not claim an unconditional recall or graph-connectivity guarantee.

---

## Build and Space Complexity

DAPG construction has complexity

$$
O\left(
ndC_Q
+
nk\log k
+
n\bar{d}_{\mathrm{DAPG}}
\right)
$$

The graph component requires

$$
O\left(n\bar{d}_{\mathrm{DAPG}}\right)
$$

space.

When $T'$ is fixed,

$$
\bar{d}_{\mathrm{DAPG}}\le T'
$$

so the graph component requires $O(n)$ space, excluding vector storage and the underlying LSH structures.

---

## Baselines

The evaluation includes eleven representative ANN baselines:

- DB-LSH
- LSH-APG
- HNSW
- HCNNG
- NSG
- FastNSG
- FastHNSW
- RNNDescent
- GATE
- Wolverine++
- FreshDiskANN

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
| MS-MARCO1M | 1M passage embeddings, dynamic evaluation | Cosine |
| SIFT100M | 100M descriptors | L2 |

---

## Static Comparison with LSH-APG

### Evaluated Sweep Summary

| Dataset | Method | Recall | Query Time (ms) | Index Size (MB) | Build Time (s) | Pruning Rate |
|---|---|---:|---:|---:|---:|---:|
| Deep1M | LSH-APG | 0.9590 | 3.43 | 250 | 230.1 | 0.267 |
| Deep1M | DAPG | 0.9632 ± 0.0057 | 2.30 ± 0.20 | 449 | 98.3–121.5 | 0.30–0.32 |
| MNIST | LSH-APG | 0.9972 | 0.682 | 10 | 6.4 | 0.410 |
| MNIST | DAPG | 0.9984 ± 0.0010 | 0.560 ± 0.29 | 27.77 | 3.2–4.5 | 0.50–0.53 |
| SIFT1M | LSH-APG | 0.9580 | 2.42 | 468 | 105 | 0.210 |
| SIFT1M | DAPG | 0.9870 ± 0.0025 | 0.83 ± 0.00 | 455 | 70–103 | 0.54–0.55 |

The DAPG sweep covers $k=10$ to $100$, while the reproduced LSH-APG values are reported at $k=50$.

The matched-$k$ comparison below therefore provides the direct same-setting comparison.

### Matched Comparison at $k=50$

| Dataset | Method | Recall | Query Time (ms) |
|---|---|---:|---:|
| Deep1M | LSH-APG | 0.9590 | 3.43 |
| Deep1M | **DAPG** | **0.9615** | **2.30** |
| MNIST | LSH-APG | 0.9972 | 0.682 |
| MNIST | **DAPG** | **0.9984** | **0.560** |
| SIFT1M | LSH-APG | 0.9580 | 2.42 |
| SIFT1M | **DAPG** | **0.9738** | **0.921** |

At $k=50$, the SIFT1M comparison corresponds to a **1.65% relative recall improvement** and a **62.0% query-time reduction**.

---

## Dynamic Evaluation

Dynamic experiments include:

- FIFO sliding-window updates on SIFT1M
- random delete-and-new-insert updates on SIFT1M
- FIFO sliding-window updates on MS-MARCO1M
- update-intensity sensitivity
- 50-round long-horizon evaluation
- comparison with Wolverine++
- comparison with FreshDiskANN
- DAPG-LAZY
- DAPG-BATCH
- DAPG+HYBRID

For rebuild-based NSG and GATE comparisons, the baselines are rebuilt after each update window, while DAPG performs localized maintenance.

---

## MS-MARCO1M Dynamic Evaluation

Per-round results for the DAPG and Wolverine++ comparison are included in

```text
docs/result/msmarco1m_dynamic_dapg_wolverine_rounds.csv
```

The reported averages include:

- DAPG Recall@100: **0.9680**
- Wolverine++ Recall@100: **0.9485**
- DAPG deletion throughput: approximately **11.0× higher**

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

---

## Reproducibility

The anonymous repository contains:

- DAPG index construction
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

- Recall@$k$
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

### Search Throughput and Cost Efficiency

<p align="center">
  <img src="docs/figures/dapg_efficiency_figure.png" width="550">
</p>
<p align="center">
  <em>DAPG search and index-construction efficiency across the evaluated datasets.</em>
</p>

### MS-MARCO1M Dynamic Evaluation

<p align="center">
  <img src="docs/figures/msmarco_dynamic.png" width="600">
</p>

<p align="center">
  <em>Dynamic maintenance results on MS-MARCO1M.</em>
</p>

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

## Anonymous repository:

```text
https://anonymous.4open.science/r/DAPG
```
