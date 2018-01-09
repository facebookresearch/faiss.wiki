# Faiss 

Faiss is a library for efficient similarity search and clustering of dense vectors. It contains algorithms that search in sets of vectors of any size, up to ones that possibly do not fit in RAM. It also contains supporting code for evaluation and parameter tuning. Faiss is written in C++ with complete wrappers for Python (versions 2 and 3). Some of the most useful algorithms are implemented on the GPU. It is developed by [Facebook AI Research](https://research.fb.com/category/facebook-ai-research-fair/).

# Research foundations of Faiss

Faiss is based on years of research. Most notably it implements: 

* The inverted file from [“Video google: A text retrieval approach to object matching in videos.”](http://ieeexplore.ieee.org/abstract/document/1238663/), Sivic & Zisserman, ICCV 2003. This is the key to non-exhaustive search in large datasets. Otherwise all searches would need to scan all elements in the index, which is prohibitive even if the operation to apply for each element is fast

* The product quantization (PQ) method from [“Product quantization for nearest neighbor search”](http://ieeexplore.ieee.org/abstract/document/5432202/), Jégou & al., PAMI 2011. This can be seen as a lossy compression technique for high-dimensional vectors, that allows relatively accurate reconstructions and distance computations in the compressed domain.

* The three-level quantization (IVFADC-R aka `IndexIVFPQR`) method from ["Searching in one billion vectors: re-rank with source coding"](https://arxiv.org/pdf/1102.3828), Tavenard & al., ICASSP'11. 

* The inverted multi-index from [“The inverted multi-index”](http://ieeexplore.ieee.org/abstract/document/6248038/), Babenko & Lempitsky, CVPR 2012. This method greatly improves the speed of inverted indexing for fast/less accurate operating points.

* The optimized PQ from [“Optimized product quantization”](http://ieeexplore.ieee.org/abstract/document/6678503/), He & al, CVPR 2013. This method can be seen as a linear transformation of the vector space to make it more amenable for indexing with a product quantizer.

* The pre-filtering of product quantizer distances from [“Polysemous codes”](http://link.springer.com/chapter/10.1007/978-3-319-46475-6_48), Douze & al., ECCV 2016. This technique performs a binary filtering stage before computing PQ distances. 

* The GPU implementation and fast k-selection is described in [“Billion-scale similarity search with GPUs”](https://arxiv.org/abs/1702.08734), Johnson & al, ArXiv 1702.08734, 2017 

* The HNSW indexing method from ["Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs"] (https://arxiv.org/abs/1603.09320), Malkov & al., ArXiv 1603.09320, 2016

# This wiki

This wiki contains high-level information about Faiss and a tutorial. Navigate it using the sidebar.

Most examples are in Python for brievity, but the C++ API is exactly the same, so the translation for one to the other is trivial most of the times.