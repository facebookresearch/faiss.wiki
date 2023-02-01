This is a series of experiments on how to best exploit GPUs for large IVF indexes. 

## Setup

Unless stated otherwise, they are performed on a Xeon E5-2698 v4 @ 2.20GHz with 1 to 4 Volta-class GPUs with 32 GB RAM.

The test dataset is BigANN, 1B database vectors, 100k queries (obtained by duplicating the 10k standard queries). 
The query batches are intentionally large because this is the regime where the GPU is the most efficient.
The dataset was built beforehand with the factory string `OPQ16_128,IVF1048576_HNSW32,PQ16`, ie. there are 1M centroids and the PQ compression is set to 16 bytes (this is so that an index fits on a single GPU). The accuracy measure is 1-recall@1. Due to the strong compression, the maximum recall @ 1 that can be obtained is ~0.352 (with maximum `nprobe`). 

The results are obtained by varying the runtime parameters of the search, see [Auto-tuning the runtime parameters](https://github.com/facebookresearch/faiss/wiki/Index-IO,-cloning-and-hyper-parameter-tuning#auto-tuning-the-runtime-parameters), but using a different autotuning implementation. 

## Single GPU experiments

On a single GPU, the degrees of freedom are: 

* run the coarse quantization on CPU or GPU. On GPU the coarse quantizers are limited. 

* run the inverted list scanning on CPU or GPU. 

* if they are run on different platforms, then it is possible to run them in parallel by tiling the computations, ie. when the coarse quantizer processes queries 1000..1999, the scanning code processes 0..999. 

The achievable tradeoffs are: 

![](img/hybrid_cpu_gpu/hybrid_cpu_gpu_1GPU.png)

Observations: 
* CPU scanning is not competitive -- the index should be on GPU
* A non-exhaustive coarse quantizer is important for almost all operating points: can be a GPU IVFFlat or a HNSW
* Tiling the computation helps only marginally (there are 100k queries so need already pretty large tiles)
* The indexes that work out-of-the-box are indicated with `*`. Others are simulated in Python with `search_precomputed`. 



## Multiple GPU experiments 