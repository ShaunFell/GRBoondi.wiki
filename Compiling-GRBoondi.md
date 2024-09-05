# Compiling GRBoondi

Once you've compiled Chombo, youre ready to start tackling GRBoondi.

Go ahead and fork the repo and git clone that repo locally.

Export an environment variable named `CHOMBO_HOME` pointing to the Chombo/lib folder, `export CHOMBO_HOME=/path/to/Chombo/lib`. You can add this to your shell's source folder to automate it.

You will also need a fork of GRChombo. Clone the GRChombo repo and export an environment variable named "GRCHOMBO_SOURCE" that points to the GRChombo/source directory.

Additionally, you will need a fork of GRDzhadzha, available [here](https://github.com/GRTLCollaboration/GRDzhadzha). Clone the repo, just as you did for GRChombo, as export an environment variable named "GRDZHADZHA_SOURCE" that points to the GRDzhadzha/Source directory.

Go to `GRBoondi/Examples/ProcaKerrBH` and execute `make all`. This should compile without any errors. If you are getting errors, check out the [Compilation FAQs](https://github.com/GRTLCollaboration/GRChombo/wiki/Compilation-FAQ) in the GRChombo wiki that should help you. If these don't help, then feel free to contact me directly.

If you subsequently change compiler options, then run `make realclean` then rerun `make all`. You can also parallelize the make operation with the `-j` flag.

That's it! You now have a simulation executable ready to be run!


## Primary Dependencies

Here is a table of the primary dependencies of GRBoondi, where to get them, and what related environment variable to set:

| Dependency | URL Link | Required Environment Variable |
| ----- | ------ | ------ |
| Chombo | Available [here](https://github.com/GRTLCollaboration/Chombo) | export CHOMBO_HOME=/path/to/Chombo/lib | 
| GRChombo | Available [here](https://github.com/GRTLCollaboration/GRChombo) | export GRCHOMBO_SOURCE=/path/to/GRChombo/Source |
| GRDzhadzha | Available [here](https://github.com/GRTLCollaboration/GRDzhadzha) | export GRDZHADZHA_SOURCE=/path/to/GRDzhadzha/Source |