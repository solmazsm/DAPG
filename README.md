# DAPG
DAPG
# DAPG: Distance-Aware Pruned Graph

## Key Features

- **Distance-Aware Local Pruning:** Adapts edge filtering based on local percentile distances.
- **Sparsity Control:** Limits node degree while preserving connectivity in sparse regions.
- **Improved Recall–Latency Tradeoff:** Reduces query time without degrading recall.
- **Compatible with ANN frameworks.**

---

## Method Comparison

| Component / Feature | HNSW | LSH-APG | DAPG (Ours) |
|---|---|---|---|
| Graph structure | Multi-layer hierarchical proximity graph | Single-layer LSH-assisted proximity graph | Single-layer distance-aware pruned graph |
| Entry point | Entry point from upper graph layers | LSH-selected entry candidates | LSH-selected seed set with collision-aware multi-start |
| Neighbor selection | Heuristic neighbor selection with degree parameter M | LSH-assisted neighbor selection with pruning conditions | Node-local percentile threshold τᵢ with global cap T′ |
| Pruning rule | Heuristic pruning to limit degree and preserve diversity | LSH-based pruning with fixed/global degree control | Local distance-aware pruning using node-specific thresholds |
| Adaptivity to density | Limited through heuristic neighbor selection | Limited — pruning is mainly global/static | High — τᵢ adapts to local distance distributions |
| Search algorithm | Greedy/best-first traversal with efSearch | LSH-seeded graph traversal on APG | LSH-seeded best-first traversal on the DAPG-pruned graph |
| Degree control | Controlled by M and M\_max | Controlled by global caps and pruning conditions | Controlled by local percentile pruning and global cap T′ |
| Index size | Higher due to multiple layers | Moderate | Similar to or lower than LSH-APG due to fewer redundant edges |
| Memory usage | Higher due to hierarchical layers | Lower than multi-layer graph methods | Similar to or lower than LSH-APG |
| Parameters exposed | M, M\_max, efConstruction, efSearch | K, L, T, T′, p, W | p, T′, LSH parameters, seed size s, and query budget ef |
| Navigability | Hierarchical small-world routing | Single-layer LSH-assisted traversal | Single-layer traversal with density-aware sparsification |
| Tuning sensitivity | Moderate | High — global parameters must be tuned | Lower — local thresholds adapt to neighborhood scale |
| Dense regions | May retain redundant local links | May over-connect or prune uniformly | Removes redundant dense-region edges using local thresholds |
| Sparse regions | Hierarchy can help long-range routing | May under-connect due to global pruning | Preserves broader connectivity through adaptive thresholds |
| Dynamic updates | Incremental insertion supported | Insert/delete maintenance supported | Localized insert/delete maintenance without full rebuilds |

---

## Update Mode Summary

| Method | Mode | Key Point |
|---|---|---|
| **HNSW** | Incremental | Multi-layer graph with heuristic neighbor selection; high recall but higher memory. |
| **LSH-APG** | Incremental | LSH-assisted APG construction with update support; efficient but uses fixed/global pruning. |
| **DAPG (Ours)** | Batch + Dynamic | LSH-seeded graph with local percentile pruning and localized insert/delete maintenance. |

---

## Complexity and Efficiency Comparison

> **Lemma 3**, supported by **Lemma 2**, shows that DAPG achieves expected query complexity
> **O(d̄\_DAPG β(ℓ))**, where the average degree is bounded by
> **d̄\_DAPG ≤ min{p d̄\_LSH, T′}**.

DAPG improves efficiency by combining local percentile pruning with adaptive global sparsification. This reduces redundant edges, preserves graph reachability, and lowers traversal cost.

| Method | Build Complexity | Query Complexity | Notes |
|:---|:---:|:---:|:---|
| HNSW | Õ(n log n · d̄\_HNSW) | O(L d̄ β(ℓ)) | Multi-layer graph; higher structural overhead |
| LSH-APG | O(nd C\_Q) + O(n d̄\_LSH) | O(d̄\_LSH β(ℓ)) | Fixed-degree pruning |
| **DAPG (Ours)** | O(nd C\_Q) + O(nk log k) + O(n d̄\_DAPG) | **O(d̄\_DAPG β(ℓ))** | Local percentile pruning + adaptive cap T′ |

### Key Benefits

- Fewer redundant edges → faster traversal
- Adaptive pruning → lower average degree
- Single-layer graph → avoids multi-layer structural overhead
- Localized updates → no full index reconstruction
- Empirically: up to **2.9× faster** and **3.3% higher recall**

