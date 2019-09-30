The `index_factory` function interprets a string to produce a composite Faiss index. The string is a comma-separated list of components. 
It is intended to facilitate the construction of index structures, especially if they are nested. 
The `index_factory` argument typically includes a preprocessing component, and inverted file and an encoding component. 
This page summarizes the `index_factory` components and arguments.

## Prefixes 




## Vector transforms

For vector preprocessing, `index_factory` supports: 

- PCA: "PCA64" means reduce dimension to 64D by PCA (implemented with a `PCAMatrix`). "PCAR64" means doing the PCA, followed with a random rotation. Useful when followed with a Flat index.

- OPQ: "OPQ16" corresponds to an `OPQMatrix` that prepares for a PQ or IVFPQ to 16-byte codes. Implemented with an `OPQMatrix`. Useful for some types of data when followed with a PQ but slow to train. 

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