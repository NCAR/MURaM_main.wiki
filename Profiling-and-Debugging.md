Here we show how to generate profiling results and hook up to the debugger on the Casper machine at NCAR as an example.

### Casper
There are two sets of profiler/debugger available:
- arm-forge MAP/DDT
- Nvidia NsightSystem/NsightCompute

### ARM Forge
To run the arm-forge profiler/debugger, the module “arm-forge” should be loaded after loading the compiler and mpi module, the arm-forge will figure out its wrapper according to the choice of compiler and mpi. And the “-g” debug flag needs to be added to the Make_defs file.

- The example command to launch the DDT debugger is:

`ddt --connect mpirun  -n 4 ./mhd3d.x`

- The example command to launch the MAP profiler is:

`map --profile --output=./profilefile.map mpirun -n 4 ./mhd3d.x`

We recommend generating the .map format profiling file first. Then launch the profiler client separately to analyze the .map profiling file.


### Nvidia Nsys/Ncu
To run the Nsight/Nsystem profiler, compile the code as normal, include desired optimization flags in Make_defs. Do not include debugging flags such as -pg, -g, or -G.

The command to invoke Nsight is ncu, such as:

`ncu --target-processes all --set full --kernel-id ::regex:"(<kernel name>|<kernel name>|<kernel name>)":5 -o <output filename> mpirun -n 2 ./mhd3d.x`

The command to invoke Nsystem is nsys, such as:

`nsys profile -o <output filename> --trace openacc,cuda,mpi mpirun -n 2 ./mhd3d.x`

We recommend that the user exports the profiling file and analyze the result locally. Note that an export file for a MURaM profile will be large. An alternative is to use the Nsight Systems CLI to generate small, concise reports from a qdrep profile. Such as:

`nsys stats --report apigpusum --format csv <profile filename> > <report filename>`


