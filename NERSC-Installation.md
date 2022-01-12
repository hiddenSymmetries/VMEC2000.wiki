# Cori
## Overview

Cori provides three programming environments based on Cray, intel, and gnu compilers. These programming environments are available through the `PrgEnv-cray`, `PrgEnv-intel`, `PrgEnv-gnu` modules respectively. Before using them, one has to load the modules. You can further select a specific version by using version selector when loading these modules. The programming environment provides compiler wrappers that include MPI and also has other libraries built into the wrappers. The C, C++, and Fortran compiler wrappers are cc, CC, and ftn respectively no matter what programming environment is loaded. The underlying compiler modules are loaded automatically. We need couple more modules to compile VMEC. The module `cray-libsci` provides math libraries. The other module required is `cray-netcdf-hdf5parallel`. The following modules are loaded by default on cori.
```> module list
Currently Loaded Modulefiles:
  1) modules/3.2.11.4                                 12) gni-headers/5.0.12.0-7.0.1.1_6.46__g3b1768f.ari
  2) altd/2.0                                         13) xpmem/2.2.20-7.0.1.1_4.28__g0475745.ari
  3) darshan/3.2.1                                    14) job/2.2.4-7.0.1.1_3.55__g36b56f4.ari
  4) craype-network-aries                             15) dvs/2.12_2.2.167-7.0.1.1_17.11__ge473d3a2
  5) intel/19.0.3.199                                 16) alps/6.6.58-7.0.1.1_6.30__g437d88db.ari
  6) craype/2.6.2                                     17) rca/2.2.20-7.0.1.1_4.74__g8e3fb5b.ari
  7) cray-libsci/19.06.1                              18) atp/2.1.3
  8) udreg/2.3.2-7.0.1.1_3.61__g8175d3d.ari           19) PrgEnv-intel/6.0.5
  9) ugni/6.0.14.0-7.0.1.1_7.63__ge78e5b0.ari         20) craype-haswell
 10) pmi/5.0.14                                       21) cray-mpich/7.7.10
 11) dmapp/7.1.1-7.0.1.1_4.72__g38cf134.ari           22) craype-hugepages2M
```
---
**NOTE**

Module `craype-hugepages2M` raises weird errors for python code execution on cori. So unload it before building any python extension by running
```
module unload craype-hugepages2M
```
---
## Preliminaries
### Modules
1. Load the choice of the programming environment. Intel programming environment is the default, so nothing needs to be loaded. Loading of cray and gnu programming environments can be accomplished by swapping intel programming environment module.  The following command swaps intel pe with gnu pe.
   ```
   module swap PrgEnv-intel PrgEnv-gnu
   ```
   We would like to export some environment variables, so the build tools can pick the right compilers. Execute:
   ```bash
   export CC=cc CXX=CC F77=ftn FC=ftn LD=cc
   ```
2. cray-libsci module is loaded by default. To know the location of the math libraries, run the following command
   ```
   env | grep CRAY_LIBSCI_PREFIX_DIR
   ```
3. `cray-netcdf-hdf5parallel` module can be loaded with the command 
   ```
   module load cray-netcdf-hdf5parallel
   ```
   After loading the module, the location of the netcdf libraries can be found by running
   ```
   env  | grep CRAY_NETCDF_HDF5PARALLEL_PREFIX
   ```
4. Load the anaconda virtual environment by running
   ```
   module load python3
   ```

### Conda virtual environment
1. Create a new conda virtual environment. Here, we are going to use the name `intel_py38` denoting that we are using intel programming environment with python v3.8.
   ```
   conda create -n intel_py38 python=3.8
   ```
2. After the conda virtual environment is created, activate the virtual environment, by running
   ```
   source activate intel_py38
   ```
   ---
   **NOTE**

   Please note that this command differs from the standard `conda activate intel_py38` used to activate conda virtual environments.

   ---
3. Install the prerequisite python packages. One of the packages, `mpi4py`, needs special handling, which will be explained in the next step.
   ```
   pip install numpy scipy cmake ninja f90wrap scikit-build
   ```
4. Instead of using `pip install` command, we compile and install `mpi4py` in two steps. First download `mpi4py` source code and switch to the `mpi4py` root directory.
   ```
   git clone https://github.com/mpi4py/mpi4py.git
   cd mpi4py
   ```
   Then build and install with the commands
   ```
   python setup.py build --mpicc=cc --mpicxx=CC --mpifort=ftn --mpif90=ftn --mpif77=ftn --mpild=cc
   python setup.py install
   ```

## Compiling
1. Edit the `cmake_config_file.json` in the VMEC root directory and set it as 
   ```
   {
       "cmake_args": [
           "-DNETCDF_INC_PATH=/opt/cray/pe/netcdf-hdf5parallel/4.6.3.2/INTEL/19.0/include",
           "-DNETCDF_LIB_PATH=/opt/cray/pe/netcdf-hdf5parallel/4.6.3.2/INTEL/19.0/lib",
           "-DSCALAPACK_LIB_DIR=/opt/cray/pe/libsci/19.06.1/INTEL/16.0/x86_64/lib",
           "-DSCALAPACK_LIB_NAME=sci_intel_mpi",
           "-DCMAKE_C_COMPILER=/opt/cray/pe/craype/2.6.2/bin/cc",
           "-DCMAKE_CXX_COMPILER=/opt/cray/pe/craype/2.6.2/bin/CC",
           "-DCMAKE_Fortran_COMPILER=/opt/cray/pe/craype/2.6.2/bin/ftn",
           "-DBLAS_LIBRARIES=/opt/cray/pe/libsci/19.06.1/INTEL/16.0/x86_64/lib/libsci_intel.so",
           "-DLAPACK_LIBRARIES=/opt/cray/pe/libsci/19.06.1/INTEL/16.0/x86_64/lib/libsci_intel.so"
       ]
   }
   ```
   You can notice that environment variable `CRAY_NETCDF_HDF5PARALLEL_PREFIX` is equal to `/opt/cray/pe/netcdf-hdf5parallel/4.6.3.2/INTEL/19.0` and cmake variables `NETCDF_INC_PATH` and `NETCDF_LIB_PATH` are set to `$CRAY_NETCDF_HDF5PARALLEL_PREFIX/include` and `$CRAY_NETCDF_HDF5PARALLEL_PREFIX/lib` respectively. Similarly, `CRAY_LIBSCI_PREFIX_DIR` is used to define the cmake variables `SCALAPACK_LIB_DIR`, `BLAS_LIBRARIES`, and `LAPACK_LIBRARIES`.
2. Build VMEC wheel
   ```
   python setup.py bdist_wheel
   ```
3. Install VMEC wheel
   ```
   cd dist
   pip install vmec*.whl
   cd ..
   ```

### Testing
1. Change to `python/tests` directory from the root VMEC directory.
   ```
   cd python/tests
   ```
2. Use the below slurm script to run `test_simple.py`.
   ```
   #!/bin/bash
   #SBATCH --qos=debug
   #SBATCH --time=5
   #SBATCH --nodes=1
   #SBATCH --ntasks-per-node=1
   #SBATCH --constraint=haswell

   module load PrgEnv-intel/6.0.5 cray-netcdf-hdf5parallel
   module unload craype-hugepages2M
   module load python
   
   echo `module list`
   source activate intel_py38
   srun python test_simple.py
   ```
   Store it to a file, lets call `vmec_test.slrm`. Then submit the job using the command
   ```
   sbatch vmec_test.slrm
   ```
3. After the job is completed, which takes less than a minute to run, a new file `slurm-xxxxxx.out`, where `xxxxxx` is some number, is created. Its output should show successfully completed test runs.


