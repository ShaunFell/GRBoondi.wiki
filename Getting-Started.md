The first steps for running GRBoondi are ensuring that you're prepared with all the correct libraries and additional software, such as your own copy of GRChombo and Chombo. See [[Prerequisites|Prerequisites]] for the list required tools and software.

The first step is to download your own copy of Chombo from [[this repo|https://github.com/GRChombo/Chombo]] and set the make flags appropriately. Then set the CHOMBO_HOME environment variable that points to the Chombo/lib directory. See [[Compiling Chombo|Compiling Chombo]] for details.

Second, you will need to fork a copy of the GRChombo repo, available [here](https://github.com/GRTLCollaboration/GRChombo). Clone the repo to a directory of your choice and set the GRCHOMBO_SOURCE environment variable to point to GRChombo/Source. 

Finally, you will also need a copy of GRDzhadzha, available [here](https://github.com/GRTLCollaboration/GRDzhadzha). Clone the repo to a directory of your choice and set the GRDZHADZHA_SOURCE environment variable to point to the GRDzhadzha/Source directory. 

If you haven't already, you can go ahead and fork+clone the GRBoondi repo to a directory of your choice.

You can verify everything works as intended by running `make test` in the GRBoondi base directory. If everything is setup properly, `make` should finish without errors and you can run the tests by executing `make run test`. You can also run each individual test by changing into the tests directory and executing the executable directly. For example, `cd`'ing into Tests/L2_test and running the executable as `./<executablename>`

You can also run the builtin simulations examples in GRBoondi. Change into any one of the examples in the `Examples` folders and executabe `make all` or `make all -j N` where N is an integer corresponding to how many cores you want `make` to use. This generates an executable for the simulation, which you can then execute using a parameter file. See [[Running Examples|Running Examples]] and [[Parameter Files|Parameter Files]] for more details.

Finally, you can visual the data using GRBoondi's builtin visualization tools, such as the prebuilt python scripts or `visit` scripts. See [[Visualization|Visualization]] for more details.