# Preqrequisites
GRBoondi, GRChombo, and Chombo require the following libraries/packages/software/etc.

 - [GNU Make](https://www.gnu.org/software/make/) `make`.  This should be installed on pretty much any Unix-like system
 - C shell `csh`. Should be available on most clusters, but may need to be installed on your personal system
 - C++ Compiler. 
    - GRBoondi has been tested with both the [GCC](https://gcc.gnu.org/) and the [Intel oneAPI Compiler](https://www.intel.com/content/www/us/en/develop/documentation/oneapi-dpcpp-cpp-compiler-dev-guide-and-reference/top.html). 
    - GRChombo uses some C++14 features, so ensure your compiler supports this version
 - Fortran compiler
    - The version of the Fortran compiler should probably correspond to the version of your C++ compiler.
    - Chombo uses a heavily macro'ed version of Fortran77
- [MPI](https://www.mpi-forum.org/)
    - Though not strictly necessary for running the simulations, if you want any possiblity of good performance, you will want an MPI implementation. 
    - Ensure the MPI implementation and version is compatible with your C++ compiler. You'll need to provide the MPI wrapper to the C++ compiler, e.g. `mpicxx` or `mpiicpc`
 - [HDF5](https://www.hdfgroup.org/solutions/hdf5/)
    - This isn't strictly necessary, but this is the format GRChombo writes its 3D data
    - If you're not using MPI, you'll need the serial version of HDF5
    - Conversely, if you're using MPI, you'll need the serial _and_ parallel version.
 - [BLAS](http://www.netlib.org/blas/), [LAPACK](http://www.netlib.org/lapack/), or [Intel MKL](https://software.intel.com/en-us/mkl)

 Please see GRChombos [Prerequisites page](https://github.com/GRTLCollaboration/GRChombo/wiki/Prerequisites) for further info and recommendations