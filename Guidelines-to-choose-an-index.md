Choosing an index is not obvious, so here are a few essential questions that can help in the choice of an index. They are mainly applicable for L2 distances. We indicate:

- the `index_factory` string for each of them.

- if there are parameters, we indicate them as the corresponding `ParameterSpace` argument.

# Do you need exact results?

## Then: `"Flat"` 

The only index that can guarantee exact results is the IndexFlatL2 or IndexFlatIP. It provides the baseline for results for the other indexes. It does not compress the vectors, but does not add overhead on top of them. It does not support adding with ids (`add_with_ids`), only sequential adds, so if you need `add_with_ids`, use `"IDMap,Flat"`. The flat index does not require training and does not have parameters.

_Supported on GPU: yes_

# Is memory a concern? 

Keep in mind that all Faiss indexes are stored in RAM. The following considers that if exact results are not required, RAM is the limiting factor, and that within memory constraints we optimize the precision-speed tradeoff.

## If not: `"HNSWx"` 

If you have a lots of RAM or the dataset is small, HNSW is the best option, it is a very fast and accurate index. The 4 <= `x` <= 64 is the number of links per vector, higher is more accurate but uses more RAM. The speed-accuracy tradeoff is set via the `efSearch` parameter. The memory usage is (d * 4 + x * 2 * 4) bytes per vector.

HNSW does only support sequential adds (not `add_with_ids`) so here again, prefix with `IDMap` if needed. HNSW does not require training and does not support removing vectors from the index. 

_Supported on GPU: no_

## If somewhat, then `"...,Flat"` 

`"..."` means a clustering of the dataset has to be performed beforehand (read below). After clustering, `"Flat"` just organizes the vectors into buckets, so it does not compress them, the storage size is the same as that of the original dataset. The tradeoff between speed and accuracy is set via the `nprobe` parameter.

_Supported on GPU: yes (but see below, the clustering method must be supported as well)_

## If quite important, then `"PCARx,...,SQ8"` 

If storing the whole vectors is too expensive, this performs two operations: 

- a PCA to dimension `x` to reduce the dimension

- a scalar quantization of each vector component into 1 byte. 

Therefore the total storage is `x` bytes per vector. 

_Supported on GPU: no_

## If very important, then `"OPQx_y,...,PQx"`

`PQx` compresses the vectors using a product quantizer that outputs `x`-byte codes. `x` is typically <= 64, for larger codes SQ is usually as accurate and faster. OPQ is a linear transformation of the vectors to make them easier to compress. `y` is a dimension such that:

- `y` is a multiple of `x` (required)
- `y` <= d, with d the dimension of the input vectors (preferable)
- y <= 4*x (preferable)

_Supported on GPU: yes (note: the OPQ transform is done in software, but it is not performance critical)_

# How big is the dataset? 

This question is used to fill in the clustering options (the `...` above). The dataset is clustered into buckets and at search time, only a fraction of the buckets are visited (`nprobe` buckets). The clustering is performed on a representative sample of the dataset vectors, typically a sample of the dataset. We indicate the optimal size for this sample.

## If below 1M vectors: `"...,IVFx,..."` 

Where x is `4*sqrt(N)` to `16*sqrt(N)`, with N the size of the dataset. This just clusters the vectors with k-means. You will need between `30*x` and `256*x` vectors for training (the more the better).

_Supported on GPU: yes_

## If 1M - 10M: `"...,IMI2x10,..."` 

(here `x` is a literal x, not a number)

IMI also performs k-means with 2^10 centroids on the training vectors, but it does so independently on the first half and the second half of the vectors. This increases the number of clusters to 2^(2*10). You will need around 64 * 2^10 vectors for training.

_Supported on GPU: no_

## If 10M - 100M: `"...,IMI2x12,..."` 

Same as above, replace 10 with 12.

_Supported on GPU: no_

## If 100M - 1B: `"...,IMI2x14,..."` 

Same as above, replace 10 with 14.

_Supported on GPU: no_