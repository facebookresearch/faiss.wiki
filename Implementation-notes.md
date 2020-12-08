Here are a few notes on implementation details for which we sometimes get questions. 
We describe the tradeoffs and maybe a few unexpected design choices or results. 

# Matrix multiplication to do many L2 distance computations

A typical operation in `IndexFlatL2` is to exhaustively compare a set of `nq` query vectors and a set of `nb` database vectors in dimension d (then select the top-k smallest vectors).

Faiss has two implementations of this operation: 

1. direct implementation that loops over nq, nb and the dimension of the vectors. 

2. an implementation that uses the decomposition d(x, y) = ||x||^2 + ||y||^2 - 2 * <x, y>. 
This is faster because the most expensive operation in O(nq * nb * d) can be handed over to BLAS that normally does this efficiently. 

We use implementation 1 when nq < 20, and implementation 2 otherwise. 
The threshold 20 can be adjusted via global variable `faiss::distance_compute_blas_threshold` (accessible in Python via `faiss.cvar.distance_compute_blas_threshold`). 

Note that solution 2 may be less stable numerically than 1 for vectors of very different magnitudes, see discussion in issue [#297](https://github.com/facebookresearch/faiss/issues/297).

# k-means implementation

k-means is implemented in the [Clustering object](https://github.com/facebookresearch/faiss/blob/master/Clustering.h)

After initialization, the k-means iterates two operations: 
 
- assign training points to centroids

- recompute centroids as the center of mass of the points they are assigned to.

In terms of performance, the first operation is the most costly (by far). 
Incidentally, it can be performed by any index, since it is a nearest-neighbor search of the vectors to the centroids. 
Therefore the index is a parameter of the Clustering train method.
It can be replaced with a GPU index ([example](https://github.com/facebookresearch/faiss/blob/master/benchs/kmeans_mnist.py#L45)) or a HNSW index ([example](https://github.com/facebookresearch/faiss/blob/master/benchs/bench_hnsw.py#L172)). 

# Precomputed tables in IVFPQ 

PQ search boils down to doing look-ups in distance tables (as explained in the original paper [“Product quantization for nearest neighbor search”](https://hal.inria.fr/inria-00514462v2/document)). 

For the IVFPQ, an additional level of pre-computation can be done to speed up the construction of these tables. 
This is explained in ["Billion-scale similarity search with GPUs"](https://arxiv.org/abs/1702.08734), section 5.2. 
It is necessary only for L2 distance computations and residual encoding (which is the default).
There is a tradeoff between memory usage to store the additional tables and speed: 

- on CPU, it is governed by `IndexIVFPQ.use_precomputed_table`. It takes 4 possible values: -1=disable, 0=decide heuristically (default: use tables only if they are < `IndexIVFPQ::precomputed_tables_max_bytes`, set to 2GB by default); 1=enable (size 256 * nlist * M); 2=specific version for the `MultiIndexQuantizer` that is much more compact. 
Calling `precompute_table()` takes `use_precomputed_table` into account and updates the data for the next search.

- on GPU, precomputed tables are enabled if the `GpuIndexIVFConfig::usePrecomputedTables` is set to true at construction. 
The setting can be changed at runtime with `GpuIndexIVF::setPrecomputedCodes(bool enable)`. 

# PCA matrix computation

The PCA matrix is computed by: 

- if there are more training points than dimensions: compute the covariance matrix, then use the LAPACK dsyev to extract the eigenvalues and vectors.

- if there are more dimensions than training points: compute the Gram matrix (pairwise dot products of training vectors), and extract the eigenvalues and vectors from that. 

# Statistics for non-exhaustive search

Non-exhaustive search means that only part of the database vectors are compared with. 
This is the case with `IndexIVF` variants and `IndexHSNW` variants. 

The number of distances that are effectively computed are collected in global variables. 
For `IndexIVF` this is `indexIVF_stats.ndis`, for `HNSW` it is `hnsw_stats.ndis`. 
These statistics are guaranteed to be accurate only if the `search` function is not called from multiple threads.

To access the variables in Python, just prefix with `faiss.cvar`, eg. `faiss.cvar.indexIVF_stats.ndis` will contain the number of distances computed so far.


