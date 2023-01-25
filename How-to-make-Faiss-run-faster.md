This page contains all the options and tricks to make Faiss run faster, including speed-vs-accuracy tradeoffs.

# Huge memory pages pages

It is a typical situation that Faiss uses the random access pattern to reach the data that it needs. The most typical example is the access to codebooks. As a result, TLB cache operates under a very heavy pressure. It was observed that the use of 2M / 1G [huge memory pages](https://en.wikipedia.org/wiki/Page_(computer_memory)#Multiple_page_sizes) helps in certain cases. In particular, the use of 2M / 1G pages allowed to gain up to 20% speed increase in our certain vector codec experiments on x86-64 platform. Unfortunately, Faiss does not contain a built-in support for marking certain allocated memory blocks as huge-pages-are-important-here ones. So, the simpliest way to try out huge memory pages in your application is to use memory allocators that support ones, such as [mimalloc](https://github.com/microsoft/mimalloc).

We did not conduct any experiments with huge memory pages on ARM platform yet.

**The recipe:** try a memory allocator that supports huge memory pages and try to run your application with ones being enabled. Please be aware that huge memory pages is a scarce resources and it needs to be managed carefully.

# NUMA nodes

The core team is aware that Faiss does not use support the operation under the multiple NUMA nodes. This means that Faiss does not have certain internal facilities that, for example, coordinate memory allocations in order to minimize the traffic between the NUMA nodes. As an example, we had an observation where running times on a single 12C/24T NUMA node ('taskset -c 0-23 benchmark') and on four NUMA nodes ('taskset -c 0-95 benchmark') of the same benchmark would yield the same running time!

**The recipe:** try playing with the number of cpu resources that you allocate for your application. 

# MKL

Faiss uses Intel MKL library  