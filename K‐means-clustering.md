k-means clustering is an important operation in Faiss because it is at the foundation of quantization operations and IVF datasets.

## Simple Python interface 

Faiss provides an efficient k-means implementation. Cluster a set of vectors stored in a given 2-D tensor `x` is done as follows: 

```python
ncentroids = 1024
niter = 20
verbose = True
d = x.shape[1]
kmeans = faiss.Kmeans(d, ncentroids, niter=niter, verbose=verbose)
kmeans.train(x)
```

The resulting centroids are in `kmeans.centroids`. 

The values of the objective function (total square error in case of k-means) along iterations is stored in the variable `kmeans.obj`, and more extensive statistics in `kmeans.iteration_stats`.

To run it on GPU, add the option `gpu=True` to the Kmeans constructor. This will use all available GPUs on the machine.

### Additional options

The `Kmeans` object is mainly a layer of the C++ `Clustering` object (see below), and all fields of that object can be set via the constructor. 
The fields include: 

- `nredo`: run the clustering this number of times, and keep the best centroids (selected according to clustering objective)

- `verbose`: make clustering more verbose

- `spherical`: perform spherical k-means -- the centroids are L2 normalized after each iteration

- `int_centroids`: round centroids coordinates to integer

- `update_index`: re-train index after each iteration?

- `min_points_per_centroid` / `max_points_per_centroid`: below, you get a warning, above the training set is subsampled

- `seed`: seed for the random number generator


### Assignment 

To compute the mapping from a set of vectors `x` to the cluster centroids after kmeans has finished training, use:

```python
D, I = kmeans.index.search(x, 1)
```

This will return the nearest centroid for each line vector in `x` in `I`. `D` contains the squared L2 distances. 

For the reverse operation, eg. to find the 15 nearest points in `x` to the computed centroids, a new index must be used:

```python
index = faiss.IndexFlatL2 (d)
index.add (x)
D, I = index.search (kmeans.centroids, 15)
```

`I` of size (ncentroids, 15) contains the nearest neighbors for each centroid.

### Clustering on the GPU

Clustering on one or several GPUs can be done via the `gpu=True` (use all gpus) or `gpu=3` (use 3 gpus) constructor option in the `KMeans` object.

### Lower level C++ interface 

The C++ interface is based on the [`Clustering`](https://github.com/facebookresearch/faiss/blob/master/faiss/Clustering.h) object. It maintains the set of centroids, and offers a training method to perform the k-means iterations. 

See [this GPU k-means wiki](./GPU-k-means-example) on how to call the GPU k-means from C++. 

## Alternative indexes to perform assignment

The most expensive k-means operation is the assignment of the training vectors to the current set of centroids, which is a nearest-neighbor search problem. Therefore, the `Clustering::train()` method takes an index as argument. This index can be a CPU index (like the basic `IndexFlat`) or a GPU index or another approximate index. 

In the experiment below (from [bench_hnsw.py](https://github.com/facebookresearch/faiss/blob/main/benchs/bench_hnsw.py)), the assignment step in k-means is performed with a HNSW index instead of a flat assignment: 

```
  performing kmeans on the sift1M vectors (baseline)
  Clustering 1000000 points in 128D to 16384 clusters, redo 1 times, 10 iterations
    Preprocessing in 0.17 s
    Iteration 9 (612.53 s, search 612.18 s): objective=3.85228e+10 imbalance=1.235 nsplit=0

  performing kmeans on the sift1M using HNSW assignment
  Clustering 1000000 points in 128D to 16384 clusters, redo 1 times, 10 iterations
    Preprocessing in 0.17 s
    Iteration 9 (74.63 s, search 73.46 s): objective=3.85232e+10 imbalance=1.234 nsplit=0
```

ie. the clustering is 8.2x times faster than with an exhaustive assignment, without impacting the objective value or increasing the number of empty clusters (nsplit) or imbalance factor, both are signs of unhealthy clusters.

## 2-level clustering 

This is one very simple approach was suggested by Harsha Simhadri, from Microsoft, who organizes the [billion-scale ANN challenge](https://big-ann-benchmarks.com/). It simply consists in doing a two-level hierachical clustering to obtain the centroids. However, the centroids are then considered in a full table (ie. there is no hierarchical routing at assignment time).

This is a cheap and alternative to the full clustering when distributed clustering and/or GPUs are not available. 
It is implemented in the Faiss contrib as [`two_level_clustering`](https://github.com/facebookresearch/faiss/blob/main/contrib/clustering.py#L26).
The accuracy impact is very limited, see eg. [this comparison or coarse quantizers](https://github.com/facebookresearch/faiss/wiki/Additive-quantizers#evaluation-2). 



## Pure Python implementation of k-means and distributed k-means 

The pure Python implementation of k-means abstracts the dataset as a class [`DatasetAssign`](https://github.com/facebookresearch/faiss/blob/main/contrib/clustering.py#L216) that offers the following operations: 

- sample a set of points from the dataset (`get_subset`)

- assign the dataset points to a given set of centroids (`perform_search`)

- accumulate the per-cluster training point sums (`assign_to`)

The function [`kmeans`](https://github.com/facebookresearch/faiss/blob/main/contrib/clustering.py#L435) uses this `DatasetAssign` to perform the iterations. 

This allows, for example, to cluster sparse vectors with a [`DatasetAssignSparse`](https://github.com/facebookresearch/faiss/blob/main/contrib/clustering.py#L336).

The k-means clustering is easy to distribute over several machines (or GPUs). 
The training set is sharded the machines, and a central machine keeps track of the centroids via a `DatasetAssign` object. 

This has been implemented [here](https://github.com/facebookresearch/faiss/blob/main/benchs/distributed_ondisk/README.md#distributed-k-means) to cluster 500M points to 10M centroids. 

