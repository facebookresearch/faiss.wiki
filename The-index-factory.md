The `index_factory` function interprets a string to produce a composite Faiss index. The string is a comma-separated list of components. 
It is intended to facilitate the construction of index structures, especially if they are nested. 
The `index_factory` argument typically includes a preprocessing component, and inverted file and an encoding component. 
This page summarizes the `index_factory` components and arguments.

## Prefixes 

| String                                     | Class name      | Comments |
|--------------------------------------------|-----------------|----------|
| IDMap                                      | `IndexIDMap`    | Used to enable `add_with_ids` on indexes that do not support it, mainly the flat indexes. |


## Vector transforms

These strings map to `VectorTransform` objects that can be applied on vectors before they are indexed

| String | Class name | Output dimension | Comments |
|--------|------------|------------------|----------|
| PCA64, PCAR64, PCAW64, PCAWR64  | `PCAMatrix`  | 64 | Applies a PCA transform to reduce the number of dimensions. W = follow with whitening, R = follow with random rotation. The PCAR is especially useful as pre-processing with a Flat or scalar quantizer. |
| OPQ16, OPQ16_64  |  `OPQMatrix` | d, 64 | Rotates the vectors so that they can be encoded efficiently by a PQ to 16 subvectors. 64 is the output dimension, because it is often beneficial to also reduce the number of dimensions. If the output dimensions not specified, it is the same as the input dimension. |
| RR64             | `RandomRotation` | 64 | Random rotation on the input data. The dimension can increase or decrease wrt. the input |
| L2norm           | `NormalizationTransform` | d | L2-normalizes the input vectors |
| ITQ256, ITQ      | `ITQMatrix`              | 256, d | Applies an ITQ transformation to the input vectors, see ["Iterative quantization: A procrustean approach to learning binary codes for large-scale image retrieval" by Gong et al.](http://slazebni.cs.illinois.edu/publications/ITQ.pdf). This is useful when the vectors are further indexed with LSH. |
| Pad128           | `RemapDimensionsTransform` | 128 | Pad the input vectors with 0s to 128 dim |


## Inverted file components 

For the inverted file, it supports: 

- the flat index "IVF4096" means building an inverted file of size 4096 with a flat coarse quantizer `IndexFlatL2`.

- the inverted multi-index "IMI2x8" means building an inverted file of size 2^(2*8) with an inverted multi-index quantizer using 2x8 bits (uses a `MultiIndexQuantizer`)

- if you do not plan to use an inverted file but need `add_with_ids`, you can set "IDMap" to make `IndexIDMap` that encapsulates the index.


## Encodings

- with "Flat" stores the full vectors. Implemented with `IndexFlat` or `IndexIVFFlat`

- with "PQ16", uses 16 bytes of PQ refinement codes. Implemented with `IndexPQ` or `IndexIVFPQ`

- with "PQ8+16", works only after an inverted file option, using 8 bytes stored in the inverted index and 16 bytes of refinement. Implemented with `IndexIVFPQR`


## Suffixes