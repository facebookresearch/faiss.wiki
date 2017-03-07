## Python errors

**ImportError: No module named swigfaiss**

This means that Faiss was not compiled. 

## SWIG error

```sh
cd ../python; swig -Doverride= -python -c++ -DGPU_WRAPPER -o ../python/swigfaiss_gpu_wrap.cxx ../swigfaiss.swig
../gpu/StandardGpuResources.h:67: Error: Syntax error in input(3).
make: *** [../python/swigfaiss_gpu_wrap.cxx] error 1
```

This is probably because the swig version is too old (swig 2.0 does not parse C++11 `>>`), and you may have erased the swig-generated files by doing `make clean`. You can restore them by

```sh
cd ../python
git checkout swigfaiss_gpu_wrap.cxx swigfaiss_gpu.py swigfaiss_wrap.cxx swigfaiss.py
```

Then `make py` again. 

## `NULL/nullptr/0`

C++ has changed several times how NULL pointers should be represented. In the C++ source, we use `nullptr`. To compile on C++03 compilers, we define `-Dnullptr=NULL` on the command line. This flag should be removed for newer compilers like GCC 6.3.1

## 