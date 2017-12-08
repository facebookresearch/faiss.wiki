For the following, we assume Faiss is installed. We provide code examples in C++<!--, Lua --> and Python. The code can be run by copy/pasting it or running it from the [`tutorial/`](https://github.com/facebookresearch/faiss/tree/master/tutorial) subdirectory of the Faiss distribution.

## Getting some data

Faiss handles collections of vectors of a fixed dimensionality d, typically a few 10s to 100s. These collections can be stored in matrices. We assume row-major storage, ie. the j'th component of vector number i is stored in row i, column j of the matrix. Faiss uses only 32-bit floating point matrices.

We need two matrices:

 - `xb` for the database, that contains all the vectors that must be indexed, and that we are going to search in. Its size is nb-by-d
 - `xq` for the query vectors, for which we need to find the nearest neighbors. Its size is nq-by-d. If we have a single query vector, nq=1.

In the following examples we are going to work with vectors that are drawn form a uniform distribution in d=64 dimensions. Just for fun, we add small translation along the first dimension that depends on the vector index.

### In Python

```python
import numpy as np
d = 64                           # dimension
nb = 100000                      # database size
nq = 10000                       # nb of queries
np.random.seed(1234)             # make reproducible
xb = np.random.random((nb, d)).astype('float32')
xb[:, 0] += np.arange(nb) / 1000.
xq = np.random.random((nq, d)).astype('float32')
xq[:, 0] += np.arange(nq) / 1000.
```

<!--
### In Lua

```lua
  d = 64                           -- dimension
  nb = 100000                      -- database size
  nq = 10000                       -- nb of queries
  torch.manualSeed(1234)           -- make reproducible
  xb = torch.FloatTensor(nb, d):uniform()
  xb:select(2, 1):add((torch.range(1, nb) / 1000):float());
  xq = torch.FloatTensor(nq, d):uniform()
  xq:select(2, 1):add((torch.range(1, nq) / 1000):float());
```
-->

### In C++

```c++
    int d = 64;                            // dimension
    int nb = 100000;                       // database size
    int nq = 10000;                        // nb of queries
    float *xb = new float[d * nb];
    float *xq = new float[d * nq];
    for(int i = 0; i < nb; i++) {
        for(int j = 0; j < d; j++) xb[d * i + j] = drand48();
        xb[d * i] += i / 1000.;
    }
    for(int i = 0; i < nq; i++) {
        for(int j = 0; j < d; j++) xq[d * i + j] = drand48();
        xq[d * i] += i / 1000.;
    }
```

This example uses plain arrays, because this is the lowest common denominator all C++ matrix libraries support. Faiss can accommodate any matrix library, provided it provides a pointer to the underlying data. For example `std::vector<float>`'s internal pointer is given by the `data()` method.


## Building an index and adding the vectors to it

Faiss is built around the `Index` object. It encapsulates the set of database vectors, and optionally preprocesses them to make searching efficient. There are many types of indexes, we are going to use the simplest version that just performs brute-force L2 distance search on them: `IndexFlatL2`.

All indexes need to know when they are built which is the dimensionality of the vectors they operate on, `d` in our case. Then, most of the indexes also require a training phase, to analyze the distribution of the vectors. For `IndexFlatL2`, we can skip this operation.

When the index is built and trained, two operations can be performed on the index: `add` and `search`.

To add elements to the index, we call `add` on `xb`. We can also display the two state variables of the index: `is_trained`, a boolean that indicates whether training is required and `ntotal`, the number of indexed vectors.

Some indexes can also store integer IDs corresponding to each of the vectors (but not `IndexFlatL2`). If no IDs are provided, `add` just uses the vector ordinal as the id, ie. the first vector gets 0, the second 1, etc.

### In Python

```python
import faiss                   # make faiss available
index = faiss.IndexFlatL2(d)   # build the index
print index.is_trained
index.add(xb)                  # add vectors to the index
print index.ntotal
```

<!--
### In Lua

```lua
  faiss = require 'faiss'
  index = faiss.IndexFlatL2(d)  -- build the index
  print(index.is_trained)
  index:add(xb)                 -- add vectors to the index
  print(index.ntotal)
```
-->

### In C++

```c++
    faiss::IndexFlatL2 index(d);           // call constructor
    printf("is_trained = %s\n", index.is_trained ? "true" : "false");
    index.add(nb, xb);                     // add vectors to the index
    printf("ntotal = %ld\n", index.ntotal);
```

### Results

This should just display true (the index is trained) and 100000 (vectors are stored in the index).

## Searching

The basic search operation that can be performed on an index is the `k`-nearest-neighbor search, ie. for each query vector, find its `k` nearest neighbors in the database.

The result of this operation can be conveniently stored in an integer matrix of size `nq`-by-`k`, where row i contains the IDs of the neighbors of query vector i, sorted by increasing distance. In addition to this matrix, the `search` operation returns a `nq`-by-`k` floating-point matrix with the corresponding distances.

As a sanity check, we can first search a few database vectors, to make sure the nearest neighbor is indeed the vector itself.

### In Python

```python
k = 4                          # we want to see 4 nearest neighbors
D, I = index.search(xb[:5], k) # sanity check
print I
print D
D, I = index.search(xq, k)     # actual search
print I[:5]                    # neighbors of the 5 first queries
print I[-5:]                   # neighbors of the 5 last queries
```

<!--
### In Lua

```lua
  k = 4                          -- we want to see 4 nearest neighbors
  D, I = index:search(xb:sub(1, 5), k) -- sanity check
  print(I)
  print(D)
  D, I = index:search(xq, k)     -- actual search
  print(I:sub(1, 5))             -- neighbors of the 5 first queries
  print(I:sub(-5, -1))           -- neighbors of the 5 last queries
```
-->
### In C++

```c++
    int k = 4;
    {       // sanity check: search 5 first vectors of xb
        long *I = new long[k * 5];
        float *D = new float[k * 5];
        index.search(5, xb, k, D, I);
        printf("I=\n");
        for(int i = 0; i < 5; i++) {
            for(int j = 0; j < k; j++) printf("%5ld ", I[i * k + j]);
            printf("\n");
        }
        ...
        delete [] I;
        delete [] D;
    }
    {       // search xq
        long *I = new long[k * nq];
        float *D = new float[k * nq];
        index.search(nq, xq, k, D, I);
        ...
    }
```

The extract is edited because otherwise the C++ version becomes very verbose, see the full code in the [`tutorial/cpp`](https://github.com/facebookresearch/faiss/tree/master/tutorial/cpp) subdirectory of Faiss.

### Results

The output of the sanity check should look like

```
[[  0 393 363  78]
 [  1 555 277 364]
 [  2 304 101  13]
 [  3 173  18 182]
 [  4 288 370 531]]

[[ 0.          7.17517328  7.2076292   7.25116253]
 [ 0.          6.32356453  6.6845808   6.79994535]
 [ 0.          5.79640865  6.39173603  7.28151226]
 [ 0.          7.27790546  7.52798653  7.66284657]
 [ 0.          6.76380348  7.29512024  7.36881447]]
```

ie. the nearest neighbor of each query is indeed the index of the vector, and the corresponding distance is 0. And within a row, distances are increasing.<!-- Note that in Lua, indexing starts at 1, so the first column of the matrix will have an added 1. -->

The output of the actual search is similar to

```
[[ 381  207  210  477]
 [ 526  911  142   72]
 [ 838  527 1290  425]
 [ 196  184  164  359]
 [ 526  377  120  425]]

[[ 9900 10500  9309  9831]
 [11055 10895 10812 11321]
 [11353 11103 10164  9787]
 [10571 10664 10632  9638]
 [ 9628  9554 10036  9582]]
```

Because of the value added to the first component of the vectors, the dataset is smeared along the first axis in d-dim space. So the neighbors of the first few vectors are around the beginning of the dataset, and the ones of the vectors around ~10000 are also around index 10000 in the dataset.


## This is too slow, how can I make it faster?

Executing the search above takes about 3.3s on a 2016 machine.

To speed up the search, it is possible to segment the dataset into pieces. We define Voronoi cells in the d-dimensional space, and each database vector falls in one of the cells. At search time, only the database vectors y contained in the cell the query x falls in and a few neighboring ones are compared against the query vector.


This is done via the `IndexIVFFlat` index. This type of index requires a training stage, that can be performed on any collection of vectors that has the same distribution as the database vectors. In this case we just use the database vectors themselves.

The `IndexIVFFlat` also requires another index, the quantizer, that assigns vectors to Voronoi cells. Each cell is defined by a centroid, and finding the Voronoi cell a vector falls in consists in finding the nearest neighbor of the vector in the set of centroids. This is the task of the other index, which is typically an `IndexFlatL2`.

There are two parameters to the search method: `nlist`, the number of cells, and `nprobe`, the number of cells (out of `nlist`) that are visited to perform a search. The search time roughly increases linearly with the number of probes plus some constant due to the quantization.


### In Python

```python
nlist = 100
k = 4
quantizer = faiss.IndexFlatL2(d)  # the other index
index = faiss.IndexIVFFlat(quantizer, d, nlist, faiss.METRIC_L2)
       # here we specify METRIC_L2, by default it performs inner-product search
assert not index.is_trained
index.train(xb)
assert index.is_trained

index.add(xb)                  # add may be a bit slower as well
D, I = index.search(xq, k)     # actual search
print I[-5:]                   # neighbors of the 5 last queries
index.nprobe = 10              # default nprobe is 1, try a few more
D, I = index.search(xq, k)
print I[-5:]                   # neighbors of the 5 last queries
```

<!--
### In Lua

```lua
  nlist = 100
  k = 4
  quantizer = faiss.IndexFlatL2(d) -- the other index
  index = faiss.IndexIVFFlat(quantizer, d, nlist, faiss.METRIC_L2)
         -- here we specify METRIC_L2, by default it performs inner-product search
  assert(not index.is_trained)
  index:train(xb)
  assert(index.is_trained)

  index:add(xb)                  -- add may be a bit slower as well
  D, I = index:search(xq, k)     -- actual search
  print(I:sub(-5, -1))           -- neighbors of the 5 last queries
  index.nprobe = 10              -- default nprobe is 1, try a few more
  D, I = index:search(xq, k)
  print(I:sub(-5, -1))           -- neighbors of the 5 last queries
```
-->
### In C++

```c++
    int nlist = 100;
    int k = 4;
    faiss::IndexFlatL2 quantizer(d);       // the other index
    faiss::IndexIVFFlat index(&quantizer, d, nlist, faiss::METRIC_L2);
    // here we specify METRIC_L2, by default it performs inner-product search
    assert(!index.is_trained);
    index.train(nb, xb);
    assert(index.is_trained);
    index.add(nb, xb);
    {       // search xq
        long *I = new long[k * nq];
        float *D = new float[k * nq];
        index.search(nq, xq, k, D, I);
        printf("I=\n");                    // print neighbors of 5 last queries
        ...
        index.nprobe = 10;                 // default nprobe is 1, try a few more
        index.search(nq, xq, k, D, I);
        printf("I=\n");
        ...
    }
```

### Results

For nprobe=1, the result looks like

```
[[ 9900 10500  9831 10808]
 [11055 10812 11321 10260]
 [11353 10164 10719 11013]
 [10571 10203 10793 10952]
 [ 9582 10304  9622  9229]]

```

The values are similar, but not exactly the same as for the brute-force search (see above). This is because some of the results were not in the exact same Voronoi cell. Therefore, visiting a few more cells may prove useful.

Increasing nprobe to 10 does exactly this:

```
[[ 9900 10500  9309  9831]
 [11055 10895 10812 11321]
 [11353 11103 10164  9787]
 [10571 10664 10632  9638]
 [ 9628  9554 10036  9582]]
```

which is the correct result. Note that getting a perfect result in this case is merely an artifact of the data distribution, as it is has a strong component on the x-axis which makes it easier to handle. The nprobe parameter is always a way of adjusting the tradeoff between speed and accuracy of the result. Setting nprobe = nlist gives the same result as the brute-force search (but slower).

## This uses too much memory, how can I shrink the storage?

The indexes we have seen, `IndexFlatL2` and `IndexIVFFlat` both store the full vectors. To scale up to very large datasets, Faiss offers variants that compress the stored vectors with a lossy compression based on product quantizers.

The vectors are still stored in Voronoi cells, but their size is reduced to a configurable number of bytes m (d must be a multiple of m).

The compression is based on a [Product Quantizer](https://hal.archives-ouvertes.fr/file/index/docid/514462/filename/paper_hal.pdf), that can be seen as an additional level of quantization, that is applied on sub-vectors of the vectors to encode.

In this case, since the vectors are not stored exactly, the distances that are returned by the search method are also approximations.

### In Python

```python
nlist = 100
m = 8                             # number of bytes per vector
k = 4
quantizer = faiss.IndexFlatL2(d)  # this remains the same
index = faiss.IndexIVFPQ(quantizer, d, nlist, m, 8)
                                    # 8 specifies that each sub-vector is encoded as 8 bits
index.train(xb)
index.add(xb)
D, I = index.search(xb[:5], k) # sanity check
print I
print D
index.nprobe = 10              # make comparable with experiment above
D, I = index.search(xq, k)     # search
print I[-5:]
```

<!--
### In Lua

```lua
  nlist = 100
  m = 8                             -- bytes per vector
  k = 4
  quantizer = faiss.IndexFlatL2(d)  -- this remains the same
  index = faiss.IndexIVFPQ(quantizer, d, nlist, m, 8)
                                    -- 8 specifies that each sub-vector is encoded as 8 bits
  index:train(xb)
  index:add(xb)
  D, I = index:search(xb:sub(1, 5), k) -- sanity check
  print(I)
  print(D)
  index.nprobe = 10              -- make comparable with experiment above
  D, I = index:search(xq, k)     -- search
  print(I:sub(-5, -1))
```
-->
### In C++

```c++
    int nlist = 100;
    int k = 4;
    int m = 8;                             // bytes per vector
    faiss::IndexFlatL2 quantizer(d);       // the other index
    faiss::IndexIVFPQ index(&quantizer, d, nlist, m, 8);

    index.train(nb, xb);
    index.add(nb, xb);
    {       // sanity check
        ...
        index.search(5, xb, k, D, I);
        printf("I=\n");
        ...
        printf("D=\n");
        ...
    }
    {       // search xq
        ...
        index.nprobe = 10;
        index.search(nq, xq, k, D, I);
        printf("I=\n");
        ...
    }
```

### Results

The results look like:

```
[[   0  608  220  228]
 [   1 1063  277  617]
 [   2   46  114  304]
 [   3  791  527  316]
 [   4  159  288  393]]

[[ 1.40704751  6.19361687  6.34912491  6.35771513]
 [ 1.49901485  5.66632462  5.94188499  6.29570007]
 [ 1.63260388  6.04126883  6.18447495  6.26815748]
 [ 1.5356375   6.33165455  6.64519501  6.86594009]
 [ 1.46203303  6.5022912   6.62621975  6.63154221]]
```

We can observe that the nearest neighbor is found correctly (it is the vector ID itself), but the estimated distance of the vector to itself is not 0, although it is significantly lower than the distance to the other neighbors. This is due to the lossy compression.

Here we compress 64 32-bit floats to 8 bytes, so the compression factor is 32.

When searching on real queries, the results look like:

```
[[ 9432  9649  9900 10287]
 [10229 10403  9829  9740]
 [10847 10824  9787 10089]
 [11268 10935 10260 10571]
 [ 9582 10304  9616  9850]]
```

They can be compared with the `IVFFlat` results above. For this case, most results are wrong, but they are in the correct area of the space, as shown by the IDs around 10000. The situation is better for real data because:

- uniform data is very difficult to index because there is no regularity that can be exploited to cluster  or reduce dimensionality

- for natural data, the semantic nearest neighbor is often significantly closer than irrelevant results.

### Simplifying index construction

Since building indexes can become complicated, there is a factory function that constructs them given a string. The indexes above can be obtained with the following shorthand:

```python
index = faiss.index_factory(d, "IVF100,PQ4")
```

```c++
faiss::Index *index = faiss::index_factory(d, "IVF100,PQ4");
```
Replace `PQ4` with `Flat` to get an `IndexFlat`. The factory is particularly useful when preprocessing (PCA) is applied to the input vectors. For example, the factory string to preprocess reduce the vectors to 23D by PCA projection is: `"PCA32,IVF100,Flat"`. 

## Moving to the GPU

GPU indexes are apparently similar to CPU indexes. They take normal CPU vectors on input for the usual methods and do not require explicit synchronization. They store the data on GPU and perform add and search computations on GPU. 

Some initializations must be performed before an index can be put on GPU. The initialization consists in building a `StandardGpuResources` object that represents temporary memory. Each GPU index uses this object. Several GPU indexes can share the same GPU resources, but in this case they should not perform operations concurrently.

The flat index is changed as follows. Of course, Faiss should be compiled with GPU support.

### In Python

```python
print "number of GPUs:", faiss.get_num_gpus()

index = faiss.IndexFlatL2(d)   # initialize the index

resources = faiss.StandardGpuResources()  
index = faiss.index_cpu_to_gpu(resources, 0, index) # move the index to GPU 0, using the provided resources

index.add(xb)                  # add vectors to the index
...
del index
del resources
```
A few remarks: 

- if GPU support is not compiled in (or if there are not NVIDIA GPUs in the machine), `get_num_gpus` returns 0. 

- the resources should not be deallocated if an index is still using the object, this will result in a crash.

- in the example above, the CPU index is replaced with the GPU index when `index_cpu_to_gpu` returns. This is ok, no reference to the source index is kept.

### In C++ 



### Results

The result looks like: 
```
[[ 381  207  210  477]
 [ 526  911  142   72]
 [ 838  527 1290  425]
 [ 196  184  164  359]
 [ 526  377  120  425]]
[[ 9900 10500  9309  9831]
 [11055 10895 10812 11321]
 [11353 11103 10164  9787]
 [10571 10664 10632  9638]
 [ 9628  9554 10036  9582]]
```
this is the same result as for the CPU version. Note that there are sometimes slight differences due to roundoff errors.

## Using multiple GPUs

Indexes can use multiple GPUs in two modes: 

- replication: the same index is copied to all GPUs. This is useful to speed up batch searches, because the batch for query vectors is split in sub-batches that are processed in parallel by the GPUs.

- sharding: the dataset is split in parts, searches are performed in each shards and search results are merged. This is more memory efficient, but it does not reduce the search time.

Both types of multiple GPU are implemented via meta-indexes ([`IndexProxy`](https://rawgit.com/facebookresearch/faiss/master/docs/html/classfaiss_1_1gpu_1_1IndexProxy.html) and [`IndexShards`](https://rawgit.com/facebookresearch/faiss/master/docs/html/structfaiss_1_1IndexShards.html)) that dispatch and collect the calls to the actual GPU indexes. 

Managing these indexes is tedious, so there is a function that constructs them for you.

### In Python



### In C++ 

## Further reading

Explore the next sections to get more specific information about the types of indexes, GPU faiss, coding structure, etc.