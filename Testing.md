[Boyd](https://depts.washington.edu/ph506/Boyd.pdf) defines an idiot as *anyone who publishes a calculation without checking it against an identical computation with smaller N OR without evaluating the residual of the pseudospectral approximation via finite differences...*.

When running your simulations, you should always check your computations by performing convergence checks and other tests of your data. After all, numerical simulations are not **exact**, so how do you know your approximation is actually an approximation of the solution that you *want* and not an approximation of some other exact solution? 

For these convergence checks, [Alcubierre's numerical relativity book](https://doi.org/10.1093/acprof:oso/9780199205677.001.0001) is highly recommended, specifically section 9.11. For an implementation of these checks, check out GRBoondi's test folders.

# Testing GRBoondi
GRBoondi contains a plethora of test suites to verify the correctness of its routines. We list here the various test suites, how to run them, and what to expect from a correctly functioning execution. All these tests live in GRBoondi/Tests.

| Test Suite | How to run | What to expect |
| ---------- | ---------- | ---------------------- |
| BoostedBH*  | execute `make all` in BoostedBH_test/ and execute the resulting executable | Successful execution and "Boosted BH test ........ passed" printed to terminal |
| DefaultBackground | execute `make all` in DefaultBackground_test/ and execute the resulting executable | Successful execution and "Default Background test ........ passed" printed to terminal |
| KerrdeSitter | execute `make all` in KerrdeSitter_test/ and execute the resulting executable | Successful execution and "Kerr-de Sitter test ........ passed" printed to terminal |
| KerrSchild | execute `make all` in KerrSchild_test/ and execute the resulting executable | Successful execution and "KerrSchild test ........ passed" |
| L2 | execute `make all` in L2_test/ and execute the resulting executable | Successful execution and "GRBoondi's RHS matches reference ..... PASS" printed to terminal |
| PostProcessing | execute `./runtest` in PostProcessing_test/ | "Tests passed!" printed **twice** to terminal, since this test performs two different checks. You should also verify the plots and movies generated in the output directories match the examples in [Making Plots](https://github.com/ShaunFell/GRBoondi/wiki/Making-Plots)|
| SimpleDataReader | execute `make all` in SimpleDataReader_test/ and execute the resulting executable | "Data reader test ..... PASSED" and "Interpolation test ..... PASSED" printed to terminal |
| PostProcessing | execute `./runtests` in PostProcessing_test/ | Compare the resulting images and movies to the images and video on this wiki page |

<sub> * these tests are a part of the GRDzhadzha package, so their test routines are found in GRDzhadzha/Tests </sub>