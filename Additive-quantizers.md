# Additive Quantizers

An additive quantizer approximates a vector x in dimension d as 

x ~= T_1(i_1) + ... + T_M(i_M)

where T_m is a table of d-dimensional vectors indexed by i_m. 
The size of table m is K_m. 
The code that is stored to represent x is [i_1,..., i_M]. It is of size ceil(log_2(K_1)) + ... + ceil(log_2(K_M)). 

As usual with data-adaptive quantizers, the tables T_1, ..., T_M are determined on a training set. 

The product quantization can be considered as a special case of additive quantization where only a subvector of size d/M is non-zero in table T_m. 

A good introduction to additive quantization is [Additive quantization for extreme vector compression](https://www.cv-foundation.org/openaccess/content_cvpr_2014/html/Babenko_Additive_Quantization_for_2014_CVPR_paper.html), Babenko and Lempitsky, CVPR'14.

## Faiss implementation

The Faiss implementation is based on the [`AdditiveQuantizer`](https://github.com/facebookresearch/faiss/blob/master/faiss/impl/AdditiveQuantizer.h) object.

The Faiss implementation imposes that K_m is a power of two. 
It does not in general impose that the K_m's are all identical. 

The decoding of an additive quantizer is unambiguous. 
However there is no universal 



### The residual quantizer 


### The Local Search Quantizer



## As a codec 


## At search time 

### LUT implementation 

### The issue with L2 search and storing the norm