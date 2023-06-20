To run the MURaM code on a cluster, we need 3 items: 
1. an input data set 
2. an executable 
3. a job script

Here are the steps to run the MURaM code:
- Place an input data set folder, for example: Test_3D_288x288x288, under /MURaM_main/TEST
  - Use one of the Test dataset present in the Test
- Copy or link the executable, mhd3d.x, into the input data set folder /MURaM_main/TESTTest_3D_288x288x288
- Create a job script. An example is shown below
- Edit the parameter file: parameters.dat for the desired configuration
- Submit the job script to the scheduler
- Check and validate the result using the process described in [Validation](https://gitlab.gwdg.de/MURaM/MURaM_main/-/wikis/Validation)

### Obtaining the input dataset
There are multiple ways to obtain the input data set. 
- You may contact the members in the developer team to get some sample input data sets. Reach out to [Matthias Rempel](rempel@ucar.edu) or [Damien Przybylski](przybylski@mps.mpg.de) 
- There is a central location on the GLADE file system at NCAR holding a collection of input data sets. **Add Path Here**  
- There is a Python script that can generate the needed input data sets. The input data set is named after the dimension and the problem size, such as Test_3D_288x288x288, which means a 3D problem with size of 288 grid points in x direction, 288 grid points in y direction, and 288 grid points in z direction.

### Compilation
After a successful compilation, the executable mhd3d.x is in the src directory. The mhd3d.x should be copied or linked into the input data set folder. It is recommended to copy the executable, since there might be multiple test cases running at the same time with different compilation options.

### Job Script
Here is an example of a job script on Casper machine. Since the GPUs and network devices require quite a lot of customized settings to perform correctly. These settings should be handled in the job script.
```
#!/bin/bash -l
#PBS -N M211
#PBS -l select=2:ncpus=2:mpiprocs=2:ngpus=2:mem=32GB
#PBS -l walltime=00:15:00
#PBS -A SCSG0001
#PBS -q casper
#PBS -l gpu_type=v100 
#PBS -j oe
#PBS -k eod

### Set TMPDIR as recommended
export TMPDIR=/glade/scratch/$USER/temp
mkdir -p $TMPDIR
cd /glade/work/shiquan/testMURaM/coronaFix_transpose-20210322/MURaM_main/TEST/Test_3D_288x288x288
module purge
module load nvhpc/20.11 openmpi/4.1.0 fftw-mpi/3.3.8 cuda arm-forge
module list

export PATH=/glade/u/apps/dav/opt/fftw-mpi/3.3.8/openmpi/4.0.5/nvhpc/20.11/bin/:$PATH
export LD_LIBRARY_PATH=/glade/u/apps/dav/opt/fftw-mpi/3.3.8/openmpi/4.0.5/nvhpc/20.11/lib:$LD_LIBRARY_PATH

### Set up the run environment
./clean
cp ../../src/mhd3d.x .
ulimit -s unlimited
nvidia-smi

export CUDA_LAUNCH_BLOCKING=0
export UCX_TLS=rc,sm,cuda_copy,cuda_ipc
export OMPI_MCA_pml=ucx
export OMPI_MCA_btl=self,vader,tcp,smcuda #openib
export UCX_MEMTYPE_CACHE=n

mpirun -n 4 ./mhd3d.x
#ddt --connect mpirun  -n 4 ./mhd3d.x
#map --profile --output=/glade/work/shiquan/testMURaM/coronaFix_transpose-20210322/MURaM_main/TEST/Test_3D_288x288x288/profilefile.map mpirun -n 4 ./mhd3d.x

```

### Parameters.dat
- we need to edit the parameter file: /MURaM_main/TEST/Test_3D/parameters.dat
Most of the parameters should be kept the same unless you know what you are doing.
The first important line to change is:

`procs   = 2 1 1 | Core layout`

This line defines the mpi rank layout of the run, it is in the order of z x y direction. The first number defines the number of mpirank placed along the z direction. The second and third numbers define the numbers of mpirank placed along the x and y direction. And the x and y direction are symmetrical.

- The second important line to change is:

`maxiter   = 21          | Max number of iterations`

This line defines the maximum number of iterations of the run. For testing and benchmarking, usually it is 21, 51, or 101. For production runs, it can go up to 10,000 iterations.

- The third important line to change is:

```
bnd_pot     = 2         | (0) vertical field, (1) potential field
                                   | (2) recompute pot. field only for full time step
```

This line defines how to calculate the boundary condition. In the case of debugging the code without FFTW library support, the bnd_pot  should be set to 0 to bypass the FFTW calls. There is a document under the documentation folder to explain the meaning of all the parameters in the file.

### Use GPU mps
Use mps (multi-process-service) with wrapper script.

The MPS(multi-process-service) allows the user to have more control on how to place the MPI ranks on GPU(s), and how many MPI ranks on each GPU. The wrapper script example can be found:

```
MURaM_main/TEST/Test_3D/wrapper.sh
```





