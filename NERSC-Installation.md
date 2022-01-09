# Cori
## Overview

Cori provides three programming environments based on Cray, intel, and gnu compilers. These programming environments are available through the `PrgEnv-cray`, `PrgEnv-intel`, `PrgEnv-gnu` modules respectively. Before using them, one has to load the modules. You can further select a specific version by using version selector when loading these modules. The programming environment provides compiler wrappers that include MPI and also has other libraries built into the wrappers. The C, C++, and Fortran compiler wrappers are cc, CC, and ftn respectively no matter what programming environment is loaded. The underlying compiler modules are loaded automatically. We need couple more modules to compile VMEC. The module `cray/libsci` provides math libraries. The other module required is `cray-netcdf-hdf5parallel`. The following modules are loaded by default on cori.

---
**NOTE**

Place holder

---
## Preliminaries
### Modules
1. Load the choice of the programming environment. Intel programming environment is the default, so nothing needs to be loaded. Loading of cray and gnu programming environments can be accomplished by swapping intel programming environment module.  The following command swaps intel pe with gnu pe.
```
module swap PrgEnv-intel PrgEnv-gnu
```
2. libsci module is loaded by default. To know the location of the math libraries, run the following command
```
env 2>&1 | grep CRAY_LIBSCI_PREFIX
```
3. `cray-netcdf-hdf5parallel` module can be loaded with the command 
```
module load cray-netcdf-hdf5parallel
```
After loading the module, the location of the netcdf libraries can be found by running
```
env 2>&1 | grep CRAY_NETCDF_HDF5PARALLEL
```
4. Load the anaconda virtual environment by running
```
module load python3
```

### Conda virtual environment
1. Create a new conda virtual environment. Here, we are going to use the name `intel_pe` denoting that we are using intel programming environment with python v3.8.
```
conda create -n intel_pe python=3.8
```
2. After the conda virtual environment is created, activate the virtual environment, by running
```
source activate intel_pe
```
---
**NOTE**

Please note that this command differs from the standard `conda activate intel_pe` used to activate conda virtual environments.

---
3. Install the prerequisite python packages. One of the packages, `mpi4py`, needs special handling, which will be explained in the next step.
```
pip install numpy, scipy, cmake, ninja, f90wrap
```
4. 
4. In building VMEC python extension, we make use of cmake 

## Compiling
