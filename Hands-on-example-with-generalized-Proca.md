The theory we want to study in this example is a non-linear Proca theory of the form $$L_2 = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu} - \frac{\mu^2}{2} \alpha_2 \left(A^{\mu} A_{\mu} + 2 \lambda \left(A^{\mu}A_{\mu}\right)^2 \right)$$

The additional interaction term modifies the dynamics in a substantial way.

# New Proca Class

The modifications to the dynamics enters via the `ProcaField` class. The first addition is new parameters. Here, we have a mass $\mu$, a non-linear coupling $\lambda$, and a generalized Proca coefficient $\alpha$. We will also introduce constraint-violation damping fields and so will need damping coefficients. The `ProcaField` class signature is
```
class ProcaField : public BaseProcaField<KerrSchild, ProcaField>
```
and the parameter struct is then
```
struct params_t
    {
        double mass;
        double alpha2;
        double vector_damping;
        double self_interaction;
    };
```
Notice, since we are evolving the field in the Kerr background, we use GRBoondi's inbuilt `KerrSchild` class, which defines a Kerr spacetime in Kerr-Schild coordinates.

GRBoondi comes equipped with prebuilt generalized Proca $L_2$ modifications. That means GRBoondi comes ready to evolve any lagrangian of the form $L = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu} + \alpha_2 G_2(A^{\mu}A_{\mu})$, where $G_2$ is an arbitrary function of the Proca norm. Note that this is a *reduced* form of the generalized Proca $L_2$ lagrangian, since generically $G_2$ can be a function of the Proca field, the field strength, and the field strength dual.

To use the prebuilt $L_2$ modified evolution equations, we simply type-alias the `L2` class. Notice the `L2` class is templated over a generic definition of the $G_2$ function. 
```
using L2_t = L2<NonlinearG2>;
```
where we have defined `NonlinearG2` [explicitly](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearG2.hpp). An $G_2$ function thats slotted into the `L2` templated argument must contain a function called `compute_function` which computes the value of $G_2(A^{\mu}A_{\mu})$, $\frac{ \partial G_2(X)}{\partial X}$, and $\frac{ \partial^2 G_2(X)}{\partial X^2}$. See the `compute_function` [definition](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearG2.hpp#L32) for the implementation of $G_2$ in this example. 

In the public access sector of the class, we define our members of the class, namely the background class instance, an instance of the parameters, and instances of the `L2` and `NonlinearG2` classes.
```
KerrSchild m_background;
params_t m_params;
L2_t m_L2;
NonlinearG2 m_G2;
```

Given appropriate values of the parameters, the `ProcaField` constructor initializes these members appropriately
```
ProcaField(KerrSchild a_background, params_t a_params)
        : BaseProcaField<KerrSchild, ProcaField>(a_background),
          m_background(a_background), m_params(a_params)
    {
        // set up the L2 lagrangian

        NonlinearG2::params_t G2_params{m_params.mass, m_params.self_interaction}; // Initialize G2 function parameters
        L2_t::params_t L2_params{m_params.alpha2}; // Initialize L2 Lagrangian parameters

        NonlinearG2 a_G2(G2_params);
        this->m_L2 = L2_t(a_G2, L2_params);
        this->m_G2 = a_G2;
    };
```

Modifications to the stress energy tensor is very straightforward with these prebuilt modifications. In the `compute_emtensor_modifications` [method](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/ProcaField.hpp#L63), we simply have to call the corresponding method from the `L2` class
```
m_L2.compute_emtensor_modification(base_emtensor, vars, metric_vars, d1, d2, advec);
```

For the evolution equations, we also just call the corresponding method
```
m_L2.matter_rhs_modification(total_rhs, matter_vars, metric_vars, d1, d2, advec);
```
However, this time we want to add damping of the constraints in a fashion similar to the CCZ4 constraint damping. For the exact equations, see this [paper](http://arxiv.org/abs/2204.10868) or (in the standard Proca case) this [paper](http://arxiv.org/abs/1705.01544). At the level of the code, in the `matter_rhs_modification` method, we simply [add extra terms](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/ProcaField.hpp#L108) to the `Z` field evolution equations and the evolution equations for the [temporal part of the Proca field](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/ProcaField.hpp#L127) of the form
```
total_rhs.Z += ...
total_rhs.phi += ...
```

That completes the `ProcaField` class! It's a very straightforward procedure to evolve this generalized Proca theory by simply using the prebuilt methods of GRBoondi.



# New Level Class

The Proca field level class is responsible for executing all steps of the simulation on its own respective AMR level. The most basic functionality is defining the initial data for the simulation. The non-linear Proca simulation override several other methods inherited from `BaseProcaFieldLevel`. The class declaration is
```
class ProcaFieldLevel : public BaseProcaFieldLevel<KerrSchild, ProcaField>
```
In this example, we override not just the `initialData` method, but also the `additionalPostTimeStep`, `additionalprePlotLevel`, `preTagCells`, and `computeTaggingCriterion` methods.

## [Initial Data](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearProcaFieldLevel.hpp#L26)
For the initial data, we use [analytic approximations](http://arxiv.org/abs/1705.01544) to provide an estimate for what the Proca cloud should look like. We initialize the class and loop over the `m_state_new` grid cells to set the initial data to the new state of the simulation data
```
        KerrSchild kerr_schild(m_p.background_params, m_dx);

        // Initialize the initial conditions class
        Initial_Proca_Conditions initial_conditions(
            m_dx, m_p.initial_conditions_params, m_p.matter_params,
            m_p.background_params, kerr_schild);

        // Loop over box cells and assign initial Proca field
        BoxLoops::loop(initial_conditions, m_state_new, m_state_new,
                       INCLUDE_GHOST_CELLS);
```
We want to loop over the ghost cells as well since we need good data for the derivative stencils. Since we're in the fixed background approximation, we want to remove most of the data within the black hole horizon, to avoid the large errors near the singularity escaping the horizon and contaminating the rest of the simulation. We use GRBoondi's built-in excision code to do this.
```
        ExcisionEvolution<ProcaField, KerrSchild> excisor(
            m_dx, m_p.center, m_p.evolution_excision_width, kerr_schild);

        // Loop over box cells and excise cells within horizon
        BoxLoops::loop(excisor, m_state_new, m_state_new, SKIP_GHOST_CELLS,
                       disable_simd()); // disable SIMD for this loop since
                                        // excision doesnt use SIMD
```
where `evolution_excision_width` is user-defined in the parameter files and is the fraction of the horizon radius within which we should excise. We also need to disable `SIMD` since the excision code uses conditional statements to determine which cells to excise. 

## [Additional Post-Timestep](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearProcaFieldLevel.hpp#L53)

This method adds additional functionality beyond the base post-timestep routines. Here, we showcase the time data containers and how to use them to impose a linear evolution of the black hole, even in this fixed background approximation.

We first choose to execute this code only after the coarsest level has taken a timestep. This is to ensure synchronicity of the levels, since we use sub-cycling, i.e. different levels take a different number of timesteps within a given timeframe. This is accomplished by using the built-in functions to determine if the coarsest level just took a timestep or not.
```
        int min_level =
            m_p.extraction_params
                .min_extraction_level(); // get the minimum level for
                                         // extraction, as specified in
                                         // parameter file
        bool at_course_timestep_on_any_level =
            at_level_timestep_multiple(min_level);
```
`min_level` is a user-defined parameter to specify which level the code should run at, in this case the coarsest level.

We run the code using a simple conditional
```
if (m_time >= m_p.relaxation_time && m_p.evolve_bh &&
            m_p.activate_extraction && m_level == min_level &&
            at_course_timestep_on_any_level)
        {
```

We extract the flux data from the container simply as
```
        double Edot_horizon = m_flux_container[m_time][0][Edot_inx];
        double Jdot_horizon = m_flux_container[m_time][0][Jdot_inx];
```
where we will define the flux container later. We then evolve the black hole using [simple balance laws](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearProcaFieldLevel.hpp#L100)

We also choose to save the data from the black hole evolution to file using GRChombo utilities. First, we define our file object.
```
SmallDataIO BHParamFile(m_p.data_path + "BHEvolution", m_dt, m_time,
                                    m_restart_time, SmallDataIO::APPEND,
                                    first_step);
```
We remove any duplicate time data that might be present.
```
BHParamFile.remove_duplicate_time_data();
```
If the simulation is at the very first time step, we should write a header line to the file.
```
        if (first_step)
        {
            std::vector<std::string> header = {"time", "mass", "spin"};
            BHParamFile.write_header_line(header);
        }
```
Then we actually write the data using the builtin methods
```
BHParamFile.write_time_data_line({m_time,
                                  m_p.background_params.mass,
                                  m_p.background_params.spin});
```

## [Additional pre-Plot level](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearProcaFieldLevel.hpp#L152)

In this method, right before we generate the plot files, we want to compute an additional diagnostic. For this Proca theory, we have a second-class constraint 
$$
\frac{ \partial G_2(X)}{\partial X} - 2 \phi^2 \frac{\partial^2 G_2(X)}{\partial X^2}
$$
