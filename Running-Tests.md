## Verifying GRBoondi

The test scripts should be executed before using GRBoondi to ensure the code executes as it is designed to. While in principle, you could execute these unit tests on your laptop, more than likely you will need a high performing computer, such as those at a supercomputing facility or high performance cluster (HPC).

There are five unit test folders. Two of them test the correctness of the background classes, one tests GRBoondi's ability to incorporate modifications to the evolution equations, one tests GRBoondi's method of reading data from files, and the last one tests the post processing routines. The two background class tests require quite a bit of memory, typically over 11 GB's. If your personal computer has 16 GB's or more, you could probably execute these intense tests, but this has not been tested. These tests were all built and verified at an HPC facility.

The following assumes the user has the ability to execute all tests.

### Running the Tests
Running all tests is a simple matter. Simply run `make run test` to compile and execute all tests in the `Tests/` subdirectory. This can take some time since this tells `make` to execute everything in serial. If you wish to speed up this step, execute `make run test -j <N>` where <N> is an integer tell `make` how many cores it can use, parallelizing everything. 

If something goes wrong with this command, you can `cd` into the test folder and execute the test manually. For example, to run the DefaultBackground test, from the root directory, `cd` into the tests directory by executing 

```
cd Tests/DefaultBackground_test/
```

Then run 

```
make all
```

to compile the test. This will produce an executable whose name varies depending on the [Chombo setup](https://github.com/ShaunFell/GRBoondi/wiki/Compiling-Chombo). With the Intel libraries and compiling using the Intel compiler `icpc`, you will get a file called something similar to `Main_Tests3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex`. Simply execute this file to run the test

```
./Main_Tests3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex
```

If you wish to allocate more threads to the test, export the environment variable `OMP_NUM_THREADS`, such as `export OMP_NUM_THREADS=40`. Check your CPU's architecture to determine how many cores/threads you are able to use. Once you export this variable, simply re-run the test as above.

### Background Class Tests

The two background tests will produce a number that determines the convergence of the class. This verifies the analytic expressions for the metric variable derivatives converge to the numerically computed ones. For a theoretical understanding of convergence testing, see section 9.11 of Alcubierre's numerical relativity [book](https://doi.org/10.1093/acprof:oso/9780199205677.001.0001). For fourth-order accurate stencils, the number should be close to around 16. 

Here are benchmark values from these four tests:
| Test | Convergence |
| ---- | ----------- |
| DefaultBackground | 16 |
| KerrdeSitter | 14.3488 |

### Function Tests

The remaining three tests verify GRBoondi works as it is intended to. 

`L2_test` verifies that GRBoondi incorporates the evolution equation modifications correctly. It does this by comparing the numerical values of the evolution equations computed using GRBoondi itself against evolution equations computed entirely within a single class. Executing this class should simply produce a `PASS` or `FAILED` flag.

The `SimpleDataReader_test` verifies GRBoondi's ability to read in data and interpolate values over that data, using a simple linear interpolator. Executing this test should produce two `PASSED` flags. 

Finally, the 'PostProcessing_test' verifies that the post-processing routines can produce plots and videos, and these outputs match the expected results. You can verify the outputs of this test by comparing the figures and movies produced with the ones in the [[Making plots|Making plots]] page.
