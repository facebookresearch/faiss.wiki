### Known issues

- The error reporting facility in Faiss is `assert` which is not very friendly. Some errors can be hard to interpret. This might be fixed in the future to expose errors to the user in a more appropriate manner.

- Memory management and ownership of sub-objects is fragile. There is no reference counting, just raw pointer management (thus, in some cases, objects need to be destroyed in the proper order manually). A better ownership model that is SWIG-compatible will be considered.

- For GPU faiss, `add` and `search` API calls need to be restructured somewhat to handle massive inputs in some cases, due to 32/64 bit integer confusion in various places. 32 bit integer math is much faster on the GPU, and this fact sadly leaked to the CPU side of GPU faiss. This is on the TODO list. Ideally, GPU faiss will handle any paging needed (so you can, say, pass a pointer to a 1 TB region of memory-mapped vectors to `add` or `search` and it would just work), but this requires some cleanup.

- Excessive memory requests on the GPU do not produce friendly errors (e.g., attempting to enable precomputed codes on massive databases with a large number of coarse centroids, which may require 5+ GB of free storage). We will try to intercept this and make it friendlier in the future.

- CPU faiss aims to be C++03 compatible, while GPU faiss uses C++11 features. The GPU headers for the end-user API (and thus, exposed to SWIG) try to be C++03 compatible; C++11 features are hidden internally to the GPU library.