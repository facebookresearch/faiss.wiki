k-means clustering is an important operation in Faiss because it is at the foundation of quantization operations and IVF datasets.

## Simple interface (Python)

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

The `Kmeans` object is mainly a layer of the C++ [`Clustering`](https://github.com/facebookresearch/faiss/blob/master/faiss/Clustering.h) object, and all fields of that object can be set via the constructor. 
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


## Clustering with an auxiliary index 


## 2-level clustering 


## FAQ 