MURaM needs to be built from the source code. 
The MURaM needs a working 
```
- C compiler
- C++ compiler
- MPI Environment 
- fftw built with MPI 
``` 
The accelerated MURaM code is developed with the OpenACC framework, which requires the compiler which supports OpenACC.
```
- C compiler with OpenACC support
- C++ compiler with OpenACC support
- MPI Environment with CUDA/GPU support
- fftw built with MPI
- HEFFTE built with CUDA support
```

In the following, we will study the case on the Casper machine at NCAR as an example. 
Casper is a GPU equipped machine at NCAR, serving the need of advanced visualization, AI, machine learning/deep learning, and multi-node gpu accelerated scientific simulation/modeling.
On Casper, we rely on lmod to manage the modules and dependencies.

Here is an example of the modules needed to be loaded on Casper for running MURaM:
```
  1) ncarenv/1.3   3) ncarcompilers/0.5.0   5) netcdf/4.7.4
  2) nvhpc/20.11   4) openmpi/4.1.0         6) fftw/3.3.8

NVHPC - C/C++ compiler
OpenMPI - MPI library with CUDA support
FFTW - built with MPI enabled
```
