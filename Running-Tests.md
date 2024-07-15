## Verifying GRBoondi

The test scripts should be executed before using GRBoondi to ensure the code executes as it is designed to. While in principle, you could execute these unit tests on your laptop, more than likely you will need a high performing computer, such as those at a supercomputing facility or high performance cluster (HPC).

There are 6 unit test folders. Four of them test the correctness of the background classes, one tests GRBoondi's ability to incorporate modifications to the evolution equations, and one tests GRBoondi's method of reading data from files. The latter can easily be executed on a personal computer, but the five former ones require quite a bit of memory, typically over 11 GB's. If your personal computer has 16 GB's or more, you could probably execute these intense tests, but this has not been tested. These tests were all built and verified at an HPC facility.

The following assumes the user has the ability to execute all tests.

### Running the Tests
Running all tests is a simple matter. Simply run `make run test` to compile and execute all tests in the `Tests/` subdirectory. This can take some time since this tells `make` to execute everything in serial. If you wish to speed up this step, execute `make run test -j <N>` where <N> is an integer tell `make` how many cores it can use, parallelizing everything. 

If something goes wrong with this command, you can `cd` into the test folder and execute the test manually. For example, to run the DefaultBackground test, from the root directory, `cd` into the tests directory by executing 

```
cd Tests/DefaultBackground_test/
```

Then run 

`make all`

to compile the test. This will produce an executable whose name varies depending on the [Chombo setup](https://github.com/ShaunFell/GRBoondi/wiki/Compiling-Chombo)