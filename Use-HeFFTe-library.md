HeFFTe (highly efficient FFTs for Exascale, pronounced “hefty”) enables multinode and GPU-based multidimensional fast Fourier transform (FFT) capabilities in single- and double-precision.[1] Multidimensional FFTs can be implemented as a sequence of low-dimensional FFT operations in which the overall scalability is excellent (linear) when running in large node count instances. 

The HeFFTe source code is available in the following repo:
`https://bitbucket.org/icl/heffte/src/master/`

## Building HeFFTe
HeFFTe is also integrated with the Spack package management tool. There is standard recipe in the central repo.

To build a HeFFTe for MURaM, the following configuration is recommended:
```
cmake 
      -D CMAKE_BUILD_TYPE=Release \
      -D CMAKE_CXX_FLAGS_RELEASE="-O3 -DNDEBUG" \
      -D BUILD_SHARED_LIBS=ON   \
      -D CMAKE_INSTALL_PREFIX=$INSTALL_DIR   \
      -D Heffte_ENABLE_FFTW=$FFTW   \
      -D FFTW_ROOT=$FFTW_HOME    \
      -D Heffte_ENABLE_CUDA=$CUDA   \
      -D CUDA_TOOLKIT_ROOT_DIR=$CUDA_HOME  \
      -D CMAKE_CXX_COMPILER=$CXX   \
      -D MPI_CXX_COMPILER=$MPICXX  ..
``` 

To implement the HeFFTe in MURaM, please check out one of the HeFFTe aware branched, such as “heffte” branch.
There is build script example under: `MURaM_main/lib/heffte`



