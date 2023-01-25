This page contains all the options and tricks to make Faiss run faster, including speed-vs-accuracy tradeoffs.

# Huge memory pages pages

It is a typical situation that Faiss uses the random access pattern to reach the data that it needs. The most typical example is the access to codebooks. As a result, TLB cache operates under a very heavy pressure. It was observed that the use of 2M / 1G [huge memory pages](https://en.wikipedia.org/wiki/Page_(computer_memory)#Multiple_page_sizes) helps in certain cases. In particular, the use of 2M / 1G pages allowed to gain up to 20% speed increase in our certain vector codec experiments on x86-64 platform. Unfortunately, Faiss does not contain a built-in support for marking certain allocated memory blocks as huge-pages-are-important-here ones. So, the simpliest way to try out huge memory pages in your application is to use memory allocators that support ones, such as [mimalloc](https://github.com/microsoft/mimalloc).

We did not conduct any experiments with huge memory pages on ARM platform yet.

**The recipe:** try a memory allocator that supports huge memory pages and try to run your application with ones being enabled. Please be aware that huge memory pages is a scarce resources and it needs to be managed carefully.

# NUMA nodes

The core team is aware that Faiss does not use support the operation under the multiple NUMA nodes. This means that Faiss does not have certain internal facilities that, for example, coordinate memory allocations in order to minimize the traffic between the NUMA nodes. As an example, we had an observation where two runs the same benchmark on a single 12C/24T NUMA node and on four NUMA nodes on the same machine would yield the same running time!

**The recipe:** try playing with the number of cpu resources that you allocate for your application. 

# Intel MKL library

Faiss uses [Intel MKL library](https://www.intel.com/content/www/us/en/develop/documentation/get-started-with-mkl-for-dpcpp/top.html), if possible. MKL uses OpenMP library under the hood. According to the MKL manual, it runs the best if the number of threads equals to the number of physical codes ([for example](https://community.intel.com/t5/Intel-oneAPI-Math-Kernel-Library/MKL-no-of-threads-vs-no-of-processor/td-p/1072982)).

**The recipe:** try setting the number of used OMP threads to the number of physical CPU cores, unless you're using a version of Faiss without any multithreading. So, on a 12C/24T machine run your application as 'OMP_NUM_THREADS=12 my-application'.

# The sizes of various buffers

Faiss is optimized for working with batches of samples. So, if one passes a huge dataset, then it might be possible that the dataset is going to be processed in chunks inside Faiss. It is possible to speedup the overall processing by increasing the sizes of chunks, thus increasing the effectiveness of cache and linear algebra operations, but increasing the amount of RAM for the allocated chunks. Here is the list of various buffer sizes that one can vary:

(todo: add)

# Intrinsics and AVX-512

Faiss uses certain custom kernels that involve the usage AVX2 or ARM NEON intrinsics. Currently, Faiss does not provide specialized AVX-512 kernels (except for faiss/utils/distances_fused/avx512.h, which needs to be enabled manually). Historically, there are three reasons for this:
* AVX-512 computations lead to CPU downclocking, which typically result in a lower performance (compared vs AVX2 version). 
* AVX-512 kernels needs developer time and dedication. Kernels might be tricky, say, in case of PQ4fs.
* AVX-512 increases the compilation time.
Also, Faiss may use Intel MKL library that can use AVX-512 if it decides to, and typically GEMM operations take the most of the time.

As of today (Jan 2023):
* AVX-512 downclocking seems to be fixed in a new generation of Intel CPUs. 
* AMD Zen4 seems to provide support for AVX-512 instructions.
* BF16 comes to AVX-512, which can be used for certain cases, such as Additive Quantizers.

Faiss may use Intel MKL library, which allows to enable/disable certain instruction sets via [the following](https://www.intel.com/content/www/us/en/develop/documentation/onemkl-developer-reference-c/top/support-functions/miscellaneous/mkl-enable-instructions.html).