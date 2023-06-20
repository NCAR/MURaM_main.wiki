All the local programming environment information for compiling the MURaM code is specified in the **Make_defs** file under the MURaM_main folder. There are some examples for typical programming environments, such as gnu and intel, under the folder example_defs 

## User settings
- **MURaM_HOME_DIR** : the absolute path down to /MURaM_main level
- **FFTW3_HOME**: the absolute path down to the lib, include folders level, or the environment variable from the module setting. The FFTW library must be mpi aware, and should have both double precision and single precision versions.
- **PROGRAM**: executable name, by default set as mhd3d.x

- **For CPU only build**
`OPT = -O3 -std=c++11`

- **For GPU/OpenACC build**
`OPT =-O3 -acc -ta=tesla:cc70 -Minfo=accel -std=c++11 -DCACHE_SIZE=292`


- The `-std` flag defines the coding standard currently to be compatible with c++11.
- The `-ta` flag defines the version of the GPU hardware.  
- `-DCACHE` flag defines the size of the host cache.
- Additional flags can be defined under OPT to control the FFTW library implementation, for example, using the HEFFTE library, which is a GPU aware fftw solution.
- The PGI compiler provides the PCAST debugging tools to compare the run result on CPU and GPU, the flag to turn on/off PCAST should be added under the OPT, too.


- DBG: the flag controls the debug option, used to collected to debugger, set as “-g” or “-pg -g3”
- Compiler flags: the group of c compilers/linker, just define them according to the MPI implementation.
```
CC     = mpicc
LD     = mpic++
CCC    = mpic++
```
### Recommendation for build
Though editing the Make_defs file is sufficient to control all the settings of compiling MURaM, it is usually a best practice to write a build script to handle the build process, instead of running the make command manually. Also, the supercomputer center usually sets up modules to provide the programming environment. The modules and the environment variables should be set up in the build script. The following is a build script example  on the Casper computer cluster at NCAR:

```
#!/bin/bash -l
module purge
module load nvhpc/20.11 openmpi/4.1.0 fftw-mpi/3.3.8 arm-forge
module list
export PATH=/glade/u/apps/dav/opt/fftw-mpi/3.3.8/openmpi/4.0.5/nvhpc/20.11/bin/:$PATH
export LD_LIBRARY_PATH=/glade/u/apps/dav/opt/fftw-mpi/3.3.8/openmpi/4.0.5/nvhpc/20.11/lib:$LD_LIBRARY_PATH
make clean
make
```
The first part is adjusting the modules by purging the existing modules, then loading the modules needed. Loading the proper combination of the compiler and MPI implementation should define environment variables for the group of c compilers/linkers correctly, and support the GPU aware flags in the OPT flag correctly. Then the fftw module should be loaded if we use the fftw library from the module environment. The last module is the debugger/profiler module. On Casper, we use ARM products: DDT debugger and MAP profiler. Depending on the debugger/profiler requirements, the proper value should be assigned to the DBG flag in the Make_defs, the common one is “-g”.


The second part is defining the environment variables. For the compilation step, the important environment variables are $PATH and $LD_LIBRARY_PATH. If any external library (not on the module tree) needs to be called, the path should be put in the environment variables here.
The last part is the actual Make commands. It is as simple as make clean then make.


