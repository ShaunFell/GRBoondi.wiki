# Compiling Chombo

## Compilation flags
You should probably use [this](https://github.com/GRChombo/Chombo) Chombo version recommended by the GRChombo repo.

You can build the Chombo package by running `make all` in the Chombo/lib folder. You will first need to create the `Make.defs.local` file in Chombo/lib/mk. This file will contain various compiler flags, including `include` and `library` paths. 

The main variables you will need to set in `Make.defs.local` are:

- `DIM=3`
    - GRBoondi only works in 3 spatial dimensions
- `DEBUG = TRUE/FALSE`
    - This sets various debugging flags and some more stringent checks
    - This will invariably slow your code down, so production runs should set this to false
- `OPT = FALSE/TRUE/HIGH`
    - `TRUE/HIGH` enables some optimization flags that will increase performance
    - `HIGH` disables further chombo asserts and initializes variables to 0 instead of NaN
    - `HIGH` should be used for production runs
- `PRECISION = DOUBLE`
    - Really no need for floats
- `CXX = <C++ compiler>`
    - The c++ compiler, e.g. `CXX=gcc` or `CXX=icpc`
- `FC = <Fortran compiler>`
    - The Fortran compiler, e.g. `FC=ifort`
- `OPENMPCC = TRUE/FALSE`
    - The sets OpenMP parallelization, which is the shared memory parallelization that GRChombo uses
- `MPI=TRUE/FALSE`
    - Flag for whether you want to use MPI or not (you probably do)
- ` MPICXX = <MPI C++ Compiler>`
    - The MPI C++ compiler, e.g. `MPICXX=mpiicpc`
- `USE_64 = TRUE/FALSE`
    - Flag to use 64bit pointers on systems where 32 is default
    - You probably don't need to set this explicitly unless you're for some reason on a 32 bit system
- `USE_HDF = TRUE/FALSE`
    - Flag to set whether you want to use HDF5 or not (probably should be true, unless you dont have hdf5)
- `HDFINCFLAGS = `
    - include flags for HDF5. If `USE_HDF=TRUE`, then set this to ` HDFINCFLAGS = -I<path to hdf5>/include`
- `HDFLIBFLAGS = `
    - library flags for HDF5, If `USE_HDF=TRUE`, then set this to ` HDFLIBFLAGS = -L<path to hdf5>/lib -lhdf5 -lz` 
- `HDFMPIINCFLAGS = `
    - same as above but for the parallel version
    - include flags for HDF5. If `USE_HDF=TRUE` and you want to use the parallel HDF5 library, then set this to ` HDFMPIINCFLAGS = -I<path to parallel hdf5>/include`
- `HDFMPILIBFLAGS = `
    - same as above but for the parallel version
    - include flags for HDF5. If `USE_HDF=TRUE` and you want to use the parallel HDF5 library, then set this to ` HDFMPILIBFLAGS = -L<path to parallel hdf5>/lib -lhdf5 -lz`
- `cxxoptflags = `
    - optional flags to pass to the CXX compiler. 
- `ldoptflags = `
    - optional linker flags
- `fdbgflags = `
    - fortran debugger flags
- `foptflags = `
    - optional fortran debugger flags
- `syslibflags = `
    - system lib flags
    - should probably add the blas and lapack link flags, e.g. `syslibflags = -lblas -llapack`
- `XTRACPPFLAGS = `
    - extra cpp compiler flags

If you're using the intel compiler, I recommend the following compiler/linker/sys flags:

    cxxoptflags    = -ipo -qoverride-limits -no-prec-div -fp-model fast=2 -xCORE-AVX512 -qopt-zmm-usage=high -parallel -O3
    ldoptflags     = -diag-disable=11003 -qoverride-limits
     foptflags      = -no-prec-div -fp-model fast=2 -xCORE-AVX512 -qopt-zmm-usage=high -parallel -O3 -qoverride-limits

    syslibflags = -lblas -llapack

`-ipo` enables interprocedural optimization between files. The compiler performs inline function expansion for calls to functions defined in separate files

`-qoverride-limits` turns off the compilers supression of optimization due to memory and/or compile-time limits

`-no-prev-div` enables optimizations for floating-point division that increases performance at the expense of some _potential_ numerical accuracy. I find this flag is generally safe to use

`-fp-model fast=2` tells the compiler to use more aggressive optimizations when implementing floating-point calculations

`-xCORE-AVX512` tells the compiler to utilize the AVX512 instruction set. This flag will really depend on the processor you're compiling for, however, you should definitely determine the largest instruction set applicable for your processor and set this `-x` flag in order to utilize the full SIMD width. This will **massively** increase performance, sometimes by 2 orders of magnitude. 
    For GNU GCC, you can set `march=native` to enable all instruction subsets supported by the compiling machine.

`-qopt-zmm-usage=high` tells the compiler to use the highest level ZMM register. 

`-parallel` tells the compiler to safely automatically parallelize loops

`-O3` is the compiler optimization flag. O3 turns on a whole host of code optimizations

`-diag-disable` turns off a specific diagnostic flag

If you're using GNU GCC, there are analogous flags for that compiler, so you will need to search through your compilers documentation to find the corresponding flags.

## Compiling

Now you're ready to compile! Just execute in the terminal, in the Chombo/lib directory, `make all -jN` where `N` is the number of cores you wish to use. This is a vital make flag since compiling Chombo in serial will take a long time. For example, the typical value used is `make all -j30`, which compiles Chombo in 10-15 seconds. 

To clean the build directory and use a different make setup, run `make realclean` to purge the build. Then just execute `make all` again