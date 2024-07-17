Adding additional functionality to GRBoondi is a fairly straightforward operation. Simply create your code and save the code in your examples root directory. For example, lets say you create a new simulation in `Examples/MyNewSim` and design a new diagnostic variable called `MyNewDiag.hpp`. This file should be stored as `Examples/MyNewSim/MyNewDiag.hpp`. It is always best practice to never modify anything in the `Source` directory unless you are developing for GRBoondi itself! While the spirit of open source software is that you can see and do whatever you want to the source code, you should always try to separate your development from the development of GRBoondi itself.

## New Diagnostics

Creating new diagnostics is a simple procedure. As an example, we will describe adding a new diagnostic using the [ProcaSquared.hpp](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Diagnostics/ProcaSquared.hpp) file.

Normally, members of a class won't be public, so we usually keep them in the `protected` access sector. The first member is the spatial resolution
```
const double m_dx;
```
We need this in order to compute physical coordinates of grid cells, which we will use to compute the background variables. We also need to define the center of the grid, which could either be user-defined or automatically computed.
```
const std::array<double, CH_SPACEDIM> m_center;
```
Finally, since we need the metric variables, we need an instance of the background class.
```
const background_t m_background;
```
We also need instances of the metric and matter variables themselves, where their values will be stored. The metric variables are computed using the background class and the matter variables will be pulled from the grid itself.
```
    template <class data_t> using MetricVars = ADMFixedBGVars::Vars<data_t>;
    template <class data_t> using MatterVars = ADMProcaVars::MatterVars<data_t>;
```

Next is the public access sector. Of course, our class constructor is here. The function signature can be whatever you want. In this example, it's
```
ProcaSquared(double a_dx, const std::array<double, CH_SPACEDIM> a_center,
                 const background_t a_background)
        : m_dx(a_dx), m_center{a_center}, m_background{a_background} {};
```
We pass the spatial resolution, which is a member of the AMR class. Then the center of the grid, which is a member of the ProcaSimulationParameter. Finally, an instance of the background class.

Finally, the last member of the `ProcaSquared` class is the `compute` method. This method must *always* be present in every diagnostic class. This is the method that will be called to compute the quantities at each grid point. The method's signature must be
```
template <class data_t> void compute(Cell<data_t> current_cell) const
```
The argument is an instance of the `Cell` class, which represents each cell of the grid.

You can compute whatever you want in this method. Here, we compute the norm of the Proca field. Since we need the metric variables, we compute the grid cells coordinates and pass them to the background instance
```
Coordinates<data_t> coords(current_cell, m_dx, m_center);

// compute background variables
MetricVars<data_t> metric_vars;
m_background.compute_metric_background(metric_vars, coords);
```

Since the matter variables are computed on the grid, we pull the data from the current cell as
```
const auto matter_vars = current_cell.template load_vars<MatterVars>();
```

Finally, we use some of the utilities of the `TensorAlgebra` namespace to compute the inverse of the spatial metric.
```
const auto gamma_UU{TensorAlgebra::compute_inverse_sym(metric_vars.gamma)};
```

With all the pieces, we can now compute the norm of the Proca field.
```
data_t Asquared;
Asquared = -matter_vars.phi * matter_vars.phi;
FOR2(i, j)
{
   Asquared += gamma_UU[i][j] * matter_vars.Avec[i] * matter_vars.Avec[j];
};
```
We first define a scalar whose datatype is the templated datatype (which could be a double or a SIMD object). We then compute each term of the Proca norm. The `FOR2` is a preprocessor definition which stands for `for (int i{0}; i<3; i++){ for (int j{0}; j<3; j++){` and automatically takes the spatial dimension in to account. There are also [preprocessor definitions](https://github.com/GRTLCollaboration/GRChombo/blob/main/Source/utils/DimensionDefinitions.hpp) for `FOR1`, `FOR3`, `FOR4`, and `FOR5`.

The very last step is to save the computation back to the grid
```
current_cell.store_vars(Asquared, c_Asquared);
```
where `c_Asquared` is defined in the [DiagnosticVariables](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Diagnostics/DiagnosticVariables.hpp) file. 

### Computing the Diagnostic

The diagnostic variable is then computed in the level class. In this case, we want to compute the Proca norm right before we generate the plot files, so we [compute the variable](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaFieldLevel.impl.hpp#L42) in the `prePlotLevel` method. 
```
ProcaSquared<background_t> Asquared(m_dx, m_p.center, background_init);
```
Here, the `ProcaSquared` class is templated over the background class. 

The actual computation is handled by the `BoxLoops` class, which contains a method called `loop` which loops its first argument over all cells in the AMR level (so each level instance performs its own loop). For the Proca norm diagnostic, among others, we compute the computation as
```
BoxLoops::loop(
        make_compute_pack(Asquared, EM, z_field_diagnostic, background_init),
        m_state_new, m_state_diagnostics, EXCLUDE_GHOST_CELLS);
```
The `make_compute_pack` bundles up several classes together which will be computed simultaneously. This loop method calls the `compute` method of each class in the `make_compute_pack`. The second and third argument are the different states of the grid cell. Since we need fresh matter data from the grid cells (right after the RK4 computations), we pass `state_new`. The third argument is where the `store_vars` method saves the computations to, in this case the diagnostic state. You can think of these states as different 'bins' that live on each cell. We want to take the new data that was just computed, perform a computation, and store the computation in the 'diagnostic' bin.

This is the general procedure for defining new diagnostic variables and their computations. There is a large variety in what you can do but the key pieces that always must be present are
 * Each class must contain a `compute` method with precisely the above signature.
 * The computations should be stored correctly on the grid.
 * The correct states must be passed to the `BoxLoops:loop` method.


# The Proca Field Class

The `ProcaField` class handles all the modifications to the evolution equations. The most basic form of the Proca class can be seen in the [EMMinkowski](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/EMMinkowski/ProcaField.hpp) example. Here, no additional modifications to the evolution equations are made, as a result of the base theory being $L = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu}$. 

This example also spells out the necessary ingredients that are apart of the `ProcaField` class. The signature of the Proca class is very important. In the `EMMinkowski` example, its
```
class ProcaField : public BaseProcaField<DefaultBackground, ProcaField>
```
It inherits from the templated `BaseProcaField` class. The first template argument is the background class, in this case Minkowski space. The second argument is the `ProcaField` class itself. This might seem circular but it is an establish idiom called [**Curiously Recursive Template Pattern**](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern). The reason we do this is because C++ [does not allow](https://stackoverflow.com/questions/2354210/can-a-class-member-function-template-be-virtual) virtualized templated methods. The [MatterRHS](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaField.hpp#L65) method of the `BaseProcaField` class is templated over several types, primary the `data_t` type which allows either `double`'s or `SIMD` to be used. In order for users to add in modifications, we need the `ProcaField` class to overwrite parts of the evolution equations, which means overriding some templated methods of the `BaseProcaField` class. This means a templated method needs to also be virtual, which is not allowed. Fortunately, the CRTP idiom allows such modifications. At the level of the user interface, the class inheritance simply needs to be as above, a simple addition for a powerful feature.

Moving on, normally you will need matter, metric, and derivative variables, so in the protected access sector of the `ProcaField` class, we attached type-aliased names for the different variable types
```
protected:
    template <class data_t>
    using MatterVars = typename ADMProcaVars::MatterVars<data_t>;

    template <class data_t>
    using MatterVarsD2 = typename ADMProcaVars::Diff2MatterVars<data_t>;

    template <class data_t>
    using MetricVars = typename ADMFixedBGVars::template Vars<data_t>;
```
where `ADMProcaVars` are the Proca variables and `ADMFixedBGVars` are the spacetime variables. 

In the public access sector, the `ProcaField` class needs parameters housed in a `struct`
```
public:
    struct params_t
    {
    };
```
This is the basic form. Normally, you would want things like the Proca mass or damping coefficients. See [Hands on example with generalized Proca](https://github.com/ShaunFell/GRBoondi/wiki/Hands-on-example-with-generalized-Proca) for an example of this.

The constructor needs to initialize the inherited class, so it takes the form
```
ProcaField(DefaultBackground a_background, params_t a_params)
        : BaseProcaField<DefaultBackground, ProcaField>(a_background){};
```
The argument structure for the class is exact and must always be this form, since it's called in the `BaseProcaFieldLevel` class.

Finally, the two methods that take care of the actual modifications to the stress energy tensor and the evolution equations are
```
template <class data_t>
    void compute_emtensor_modification(
        emtensor_t<data_t>
            &base_emtensor, // pass by reference to allow modifications
        const MatterVars<data_t> &vars, const MetricVars<data_t> &metric_vars,
        const MatterVars<Tensor<1, data_t>> &d1,
        const MatterVarsD2<Tensor<2, data_t>> &d2, // 2nd derivs
        const MatterVars<data_t> &advec // value of the beta^i d_i(var) terms
    ) const {};

    template <class data_t, template <typename> class rhs_vars_t>
    void matter_rhs_modification(
        rhs_vars_t<data_t> &total_rhs,         // RHS terms for all vars
        const MatterVars<data_t> &matter_vars, // the value fo the variables
        const MetricVars<data_t> &metric_vars,
        const MatterVars<Tensor<1, data_t>> &d1,   // value of 1st derivs
        const MatterVarsD2<Tensor<2, data_t>> &d2, // 2nd derivs
        const MatterVars<data_t> &advec // value of the beta^i d_i(var) terms
    ) const {};
```
These argument structures are also exact and need to always be of this form, since [they are called](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaField.impl.hpp#L191) in `BaseProcaField`. See [Hands on example with generalized Proca](https://github.com/ShaunFell/GRBoondi/wiki/Hands-on-example-with-generalized-Proca) for examples of adding code in these methods.

# The Proca Field Level Class

The `ProcaFieldLevel` class takes care primarily of setting the initial conditions. The name of `ProcaFieldLevel` does not need to be fixed, it can be anything, such as [EMFieldLevel](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/EMMinkowski/EMFieldLevel.hpp). 

The class should inherit from `BaseProcaFieldLevel`
```
class EMFieldLevel : public BaseProcaFieldLevel<DefaultBackground, ProcaField>
```
since the parent class takes care of many of the basic level methods, such as basic [pre-Plotting](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaFieldLevel.impl.hpp#L32) routines and the [RHS evaluation](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaFieldLevel.impl.hpp#L72). 

The constructor you can just inherit from the parent class
```
using BaseProcaFieldLevel::BaseProcaFieldLevel;
```
unless you would like to do something more fancy.

Notice that `BaseProcaFieldLevel` is an abstract class, since the [initial data](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Matter/BaseProcaFieldLevel.hpp#L75) method is purely virtual. This means your level class, in this instance `EMFieldLevel`, must define the method
```
virtual void initialData() override
{
    ...
}
```

This is the basic form of the level class. See [Hands on example with generalized Proca](https://github.com/ShaunFell/GRBoondi/wiki/Hands-on-example-with-generalized-Proca) for an example of a more complicated definition.

# Simulation Parameters
You will also need to define your own `SimulationParameters` class.

The class signature is simple, since it just inherits from the `ProcaSimulationParameters` class.
```
class SimulationParameters : public ProcaSimulationParameters
```
where the `ProcaSimulationParameters` class takes care of loading the vast majority of the parameter file. 

The public access sector should contain your constructor, which automatically calls the parameter reading methods and (optionally) parameter checking.
```
SimulationParameters(GRParmParse &pp) : ProcaSimulationParameters(pp)
    {
        read_params(pp);
        check_params();
    }
```
The vast majority of the parameter file gets loaded from `ProcaSimulationParameters(pp)`. If you have additional parameters, such as a user-defined definition of the center of the simulation or other parameters, you can define your own `read_params` method
```
void read_params(GRParmParse &pp)
    {
        pp.load("center", background_params.center, center);

        // Initial EM field params
        pp.load("initial_em_field", initial_conditions_params.init_amplitude);
    }
```
where `background_params` and `initial_conditions_params` are the structs defined in the [background](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Background/DefaultBackground.hpp#L19) and [initial condition](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/EMMinkowski/InitialConditions.hpp#L20) classes. We have attached them to the `SimulationParameters` class as members in the public access sector
```
    // parameters of kerr bh
    DefaultBackground::params_t background_params;

    // initial conditions parameters
    Initial_EM_Conditions::params_t initial_conditions_params;
```
Beyond that, you are free to include whatever parameters you want in the simulation as long as
 * You appropriately define them in your parameter file.
 * You have a place for them to be stored, such as in a struct attached to a class.
 * you load them using the `SimulationParameters` class as above.
See [Hands on example with generalized Proca](https://github.com/ShaunFell/GRBoondi/wiki/Hands-on-example-with-generalized-Proca) for a much more complicated implementation of this class.


# The Main File

The main file is probably the most simple function you will write. Normally, there is a lot of boiler plate code that goes in to the main function. However, since the vast majority of the code is constant between all generalized Proca simulation, GRBoondi relegates all this code to a single function, called [runGRBoondi](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Source/Core/runGRBoondi.hpp#L32). Your main function is simply then, in the case of the `EMMinkowski` example, 
```
int main(int argc, char *argv[])
{
    mainSetup(argc, argv); // setup MPI processes

    int status = runGRBoondi<EMFieldLevel>(
        argc, argv); // run simulation with modified level class

    if (status == 0)
    {
        pout() << "GRBoondi finished." << std::endl;
    }
    else
    {
        pout() << "GRBoondi failed with return code " << status << std::endl;
    }

    mainFinalize(); // cleanup MPI processes
    return 0.;
}
```
`mainSetup` sets up the various MPI processes. Next, you execute the simulation with your own level class as `runGRBoondi<yourlevelclass>(argc, argv)`. This function is templated over the level class, so you simply have to pass your own class to it, which should usually inherit from the `BaseProcaFieldLevel` class so that it has all the correct method definitions. You can optionally print out messages to screen. Finally, you clean up the MPI processes using `mainFinalize` to clear all the memory again. Then a return integer. Thats it! You can always write your own main function instead of using the default GRBoondi one as well.


# A Hands on Example

In the [[next page|Hands on example with generalized Proca]], we will go over all these steps in a much more complicated implementation: That of a non-linear Proca theory on a Kerr background. All these classes and functions will be used in a real-world example. See 

