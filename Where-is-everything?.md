
## Source Code

The source code for GRBoondi is located in the [Source directory](https://github.com/ShaunFell/GRBoondi/tree/main/Source). The source code is split into 6 individual parts. 
 * [Background](https://github.com/ShaunFell/GRBoondi/tree/main/Source/Background): The background classes are located in this directory. These are the 4 spacetimes shipped with GRBoondi. The metric variables and their derivatives also live here, in the [ADMFixedBGVars](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Background/ADMFixedBGVars.hpp) file.
 * [Core](https://github.com/ShaunFell/GRBoondi/tree/main/Source/Core): These are the core files of GRBoondi and include functions such as `runGRBoondi` which executes the simulation, basic [simulation parameters](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Core/ProcaSimulationParameters.hpp), and the [level factory](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Core/ProcaLevelFactory.hpp) among others.
 * [Diagnostics](https://github.com/ShaunFell/GRBoondi/tree/main/Source/Diagnostics): This directory includes the various diagnostic variables that can be computed in the simulations. See [Capabilities](https://github.com/ShaunFell/GRBoondi/wiki/Capabilities) for a list of such diagnostic variables or inspect the [DiagnosticVariables](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Diagnostics/DiagnosticVariables.hpp) file.
 * [Lagrangians](https://github.com/ShaunFell/GRBoondi/tree/main/Source/Lagrangians): This contains pre-built modifications to the evolution equations. Currently, only the $L_2$ Lagrangian is included. 
 * [Matter](https://github.com/ShaunFell/GRBoondi/tree/main/Source/Matter): This directory contains the [basic evolution equations](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Matter/BaseProcaField.hpp), the [basic level](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Matter/BaseProcaFieldLevel.hpp), and [flux extraction](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Matter/FluxExtraction.hpp) classes. There is also the explicit [evolution class](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Matter/MatterEvolution.hpp) itself, which computes the right hand side of the evolution equations.
 * [Utils](https://github.com/ShaunFell/GRBoondi/tree/main/Source/utils): This contains all GRBoondi's utility functions. See [[Existing Tools|Existing Tools]] for a description of each.

## Post-Processing

Post-processing utilities, like plotting programs, are located in the [PostProcessing](https://github.com/ShaunFell/GRBoondi/tree/main/PostProcessing) directory. These include the python programs to generate [2D](https://github.com/ShaunFell/GRBoondi/blob/main/PostProcessing/2DPlot.py), [3D](https://github.com/ShaunFell/GRBoondi/blob/main/PostProcessing/3DPlot.py), and [line](https://github.com/ShaunFell/GRBoondi/blob/main/PostProcessing/IntegralsPlot.py) plots.

## Examples

These include all [pre-built examples](https://github.com/ShaunFell/GRBoondi/tree/main/Examples) shipped with GRBoondi. These demonstrate all the capabilities of GRBoondi and help users build their own simulations.