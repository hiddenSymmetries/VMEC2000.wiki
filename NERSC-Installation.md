# Cori
## Preliminaries

Cori provides three programming environments based on Cray, intel, and gnu compilers. These programming environments are available through the `PrgEnv-cray`, `PrgEnv-intel`, `PrgEnv-gnu` modules respectively. Before using them, one has to load the modules. You can further select a specific version by using version selector when loading these modules. The programming environment provides compiler wrappers that include MPI and also has other libraries built into the wrappers. The C, C++, and Fortran compiler wrappers are cc, CC, and ftn respectively no matter what programming environment is loaded. The underlying compiler modules are loaded automatically. We need couple more modules to compile VMEC. The module `cray/libsci` provides math libraries. The other module required is `cray-netcdf-hdf5parallel`. Cori by default

---
**NOTE**



---