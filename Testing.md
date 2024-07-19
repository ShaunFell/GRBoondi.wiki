[Boyd](https://depts.washington.edu/ph506/Boyd.pdf) defines an idiot as *anyone who publishes a calculation without checking it against an identical computation with smaller N OR without evaluating the residual of the pseudospectral approximation via finite differences...*.

When running your simulations, you should always check your computations by performing convergence checks and other tests of your data. After all, numerical simulations are not **exact**, so how do you know your approximation is actually an approximation of the solution that you *want* and not an approximation of some other exact solution? 

For these convergence checks, Alcubierre's numerical relativity book is highly recommended. For an implementation of these checks, check out GRBoondi's test folders.