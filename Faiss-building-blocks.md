Faiss is built on a few basic algorithms with very efficient implementations: k-means clustering, PCA, PQ encoding/decoding.

## Clustering 

Faiss provides an efficient k-means implementation. Cluster a set of vectors stored in a given 2-D tensor `x` is done as follows: 

```python
ncentroids = 1024
niter = 20
verbose = true
d = x.shape[1]
kmeans = faiss.Kmeans(d, ncentroids, niter, verbose)
kmeans.train (x)
```

The resulting centroids are in `kmeans.centroids`. 

The values of the objective function (total square error in case of k-means) along iterations is stored in the variable `kmeans.obj`.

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

Clustering on one or several GPUs requires to adapt the indexing object a bit. 

## Computing a PCA 

Let's reduce 40D vectors to 10D.

```python
# random training data 
mt = np.random.rand(1000, 40).astype('float32')
mat = faiss.PCAMatrix (40, 10)
mat.train(mt)
assert mat.is_trained
tr = mat.apply_py(mt)
# print this to show that the magnitude of tr's columns is decreasing
print (tr ** 2):sum(0)
```

Note that in C++, `apply_py` is replaced with `apply` (apply is a reserved word in Python).

### PQ encoding / decoding

The `ProductQuantizer` object can be used to encode or decode vectors to codes. In C++ the interface should be straightforward:

```python
d = 32  # data dimension
cs = 4  # code size (bytes)

# train set 
nt = 10000
xt = np.random.rand(nt, d).astype('float32')

# dataset to encode (could be same as train)
n = 20000
x = np.random.rand(n, d).astype('float32')

pq = faiss.ProductQuantizer(d, cs, 8)
pq.train(nt, faiss.swig_ptr(xt))

# encode 
codes = np.zeros((n, cs), dtype='uint8')
pq.compute_codes(faiss.swig_ptr(x), faiss.swig_ptr(codes), n)

# decode
x2 = np.zeros((n, d), dype='float32')
pq.decode(faiss.swig_ptr(codes), faiss.swig_ptr(x2), n)

# compute reconstruction error
avg_relative_error = (x2 - x)**2 / torch.norm(x) #### FIXME
```



Note that in this case, the reconstruction error is not very good (around 25% error), because the data is random, so there is no data regularity the PQ can build on.
