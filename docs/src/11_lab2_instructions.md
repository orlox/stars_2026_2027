# Assignment 2

For this assignment, we will be running 1D stellar evolution simulations making use of the [`Jems`](https://jems-jl.github.io/Jems.jl/dev/) package. `Jems` stands for Julian Evolutionary Modules for Stars, and is a package written in julia to solve the equations of stellar structure and evolution

This assignment is due on the 28th of January 2027 at 23:59 Central European Time. It should be formatted as a short report of no more than five pages (including figures) provided in pdf format to `pablo.marchant@ugent.be`. The exact formatting of the report (single/double column and font size) is left to the student to decide, but consider that it is not a requirement to fill all allocated space and conciseness is valued. Be sure that all your figures and text have a readable size.

There are two parts to this assignment, each corresponding to two points for a total of 4 points.

## Setup of the package and test simulation

To get started we will install a specific version of JEMS from its github repository. In case of any technical issues setting things up do not hesitate to send an email detailing your problem. Start by creating an empty folder for a fresh julia project and run julia inside of it. The example below is for a linux terminal:
```bash
mkdir lab2
cd lab2
julia --project=.
```
Within the julia REPL, press `]` to access the package manager and install `Jems`:
```julia-repl
(lab1) pkg> add https://github.com/Jems-jl/Jems.jl#edd05e7
```
We can also install packages for plotting. `Jems` provides live plotting while running a simulation using the [`Makie`](https://makie.org/website/), so we can add some `Makie` packages to make them available on our environment:
```julia-repl
(lab1) pkg> add CairoMakie GLMakie LaTeXStrings MathTeXEngine
```
Beware that compilation of `CairoMakie` and `GLMakie` can take a few minutes. After setting up your environment you can switch to your preferred method to edit and run julia code (in doubt see the instructions to set up julia of the previous lab).

Note that `Jems` makes use of multithreading to utilize multiple of your CPU cores at the same time. Depending on your settings you might be using a single thread. You can check this by running `Threads.nthreads()` in your julia session. In particular if you are using vscode, you can adjust this by going to `File->Preferences->Settings` and looking for the `Julia: num threads` option.

With the environment setup, we can prepare a test simulation of a $1M_\odot$ star. We begin by importing the relevant subpackages of `Jems`,
```julia
using Jems.Chem
using Jems.Constants
using Jems.EOS
using Jems.Opacity
using Jems.NuclearNetworks
using Jems.Turbulence
using Jems.StellarModels
using Jems.Evolution
using Jems.Plotting
```
Various of these packages implement functionality that we have seen in our class, for instance `Jems.EOS` provides some equations of state and the `Jems.Turbulence` package provides convection models using mixing length theory. With this we can define a stellar model as follows
```julia
net = NuclearNetwork([:H1, :He4, :C12, :N14, :O16], [(:kipp_rates, :kipp_pp), (:kipp_rates, :kipp_cno)])
nz = 1000
nextra = 100
eos = EOS.IdealEOS(true)
opacity = Opacity.SimpleAnalyticalOpacity()
turbulence = Turbulence.BasicMLT(1.0)
sm = StellarModel(StellarModels.DefaultStellarEquationSet(), nz, nextra, net, eos, opacity, turbulence);
```
This will create a model with 1000 cells, an ideal gas EOS which includes radiation pressure (`EOS.IdealEOS(false)` provides only gas pressure), an opacity which uses analytical approximations for different processes that contribute to it (this includes free-free, bound-free, $H^-$ and electron scattering opacities), and a mixing length model with a mixing length parameter of unity. The model also uses a very simple nuclear network consisting of 5 isotopes and an approximation to PP and CNO burning. This will not provide the most accurate simulations, but they can be run efficiently on a laptop. The parameter `nextra` is something you do not need to worry about (it is related to code optimization and has no impact on the results of a simulation). In the model we have not defined an initial condition yet, the above code only allocates the memory for it. To setup an initial condtion, we can do the following:
```julia
n = 3
mass = 1 * MSUN
radius = 100 * RSUN
X = 0.7154
Z = 0.0142
StellarModels.n_polytrope_initial_condition!(n, sm, nz, X, Z, 0.0, Chem.abundance_lists[:ASG_09], 
                                            mass, radius; initial_dt=10 * SECYEAR)
```
This will create an initial model with $1M_\odot$ and a radius of $100R_\odot$, based on an $n=3$ polytrope, which gives us a starting point for the simulation that is in hydrostatic equilibrium. We also specify the composition by providing the hydrogen mass fraction $X$, the metallicity $Z$. The metallicity by itself does not give all the information needed about individual abundances (e.g., how much mass goes into carbon, oxygen or nitrogen) so we also provide a list of relative metal fractions, in this case `ASG_09` which comes from studies of the solar composition by [Asplund, Grevesse & Sauval (2009)](https://scixplorer.org/abs/2009ARA%26A..47..481A/abstract).

We can then setup some other options for the run. There are a significant number of numerical options that can control things like time and spatial resolution, as well as the terminating condition. For the purpose of this lab, you can use the following:
```julia
open("example_options.toml", "w") do file
    write(file,
          """
          [remesh]
          do_remesh = true

          [solver]
          newton_max_iter_first_step = 1000
          initial_model_scale_max_correction = 0.2
          newton_max_iter = 10
          scale_max_correction = 0.1
          maximum_residual_tolerance = 1e-3

          [timestep]
          dt_max_increase = 1.5
          delta_R_limit = 0.02
          delta_Tc_limit = 0.02
          delta_Xc_limit = 0.005

          [termination]
          max_model_number = 2000
          max_center_T = 1e8

          [io]
          hdf5_history_filename = "history_01.00_MSUN.hdf5"
          """)
end
StellarModels.set_options!(sm.opt, "./example_options.toml")
```
In particular, this will make the model terminate once it hits a central temperature of $10^8$ Kelvin, well after core hydrogen is depleted and around the point where helium would start burning (beware that although we included helium in the network, we did not include helium burning reactions, so the core can contract to arbitrarily high temperatures if we would not include this termination condition). Important to modify between runs is the name of the output file, given by the option `hdf5_history_filename`. In this first test we are running a $1M_\odot$ star so use that value in the name. Once the options for the run have been set we can proceed to compute the simulation. The following sets up a window for a live plot and executes the evolution loop:
```julia
using GLMakie
GLMakie.activate!()
set_theme!(Plotting.basic_theme())
f = Figure(size=(1400,750))
plots = [Plotting.HRPlot(f[1,1]),
         Plotting.TRhoProfile(f[1,2]),
         Plotting.KippenLine(f[2,1], xaxis=:time, time_units=:Gyr),
         Plotting.AbundancePlot(f[2,2],net,log_yscale=true, ymin=1e-3),
         Plotting.HistoryPlot(f[1,3], sm, x_name="age", y_name="X_center", othery_name="Y_center", link_yaxes=true),
         Plotting.ProfilePlot(f[2,3], sm, x_name="mass", y_name="log10_rho", othery_name="log10_T")]
plotter = Plotting.Plotter(fig=f,plots=plots);
Evolution.do_evolution_loop!(sm, plotter=plotter);
```
The run will provide a summary of various properties of the model in the terminal every few steps. It should also produce a live plot similar to this:
![live-plot](assets/11_lab2/final_point.png)

The `history_01.00_MSUN.hdf5` contains the data from the simulation, summarizing various properties of the run for each step. We can produce a dataframe from it with
```julia
history = StellarModels.get_history_dataframe_from_hdf5("history_01.00_MSUN.hdf5")
```
From which, as an example, we can produce an HR diagram which highlights the main sequence. For this we filter the section of the track where the central hydrogen mass fraction $X_c$ has dropped slightly from its initial value (indicative of the zero-age main sequence, ZAMS), and where $X_c$ exceeds a low threshold (indicative of the terminal-age main-sequence, TAMS),
```julia
using CairoMakie, LaTeXStrings
CairoMakie.activate!()
f = Figure()
ax = Axis(f[1, 1]; xlabel=L"\log_{10}(T_\text{eff}/[K])", ylabel=L"\log_{10}(L/L_\odot)", xreversed=true)
history = StellarModels.get_history_dataframe_from_hdf5("history_00.80_MSUN.hdf5")
lines!(ax, log10.(history[!, "T_surf"]), log10.(history[!, "L_surf"]))
Xc_initial = history[1, "X_center"]
filter = history[!, "X_center"] .< Xc_initial - 0.01 .&& history[!, "X_center"] .> 1e-6
lines!(ax, log10.(history[filter, "T_surf"]), log10.(history[filter, "L_surf"]))
save("HR.pdf", f)
f
```
Beware that this solar model is not very precise owing to the simplified microphysics used to make running these simulations efficient.

## The main sequence (2 points)
The first exercise consists in visualising the main sequence across a broad range of masses. Using the instructions provided above, compute a set of models with masses of $0.8M_\odot$, $1.0M_\odot$, $1.5M_\odot$, $3_\odot$, $4M_\odot$, $6M_\odot$, $8M_\odot$ and $10M_\odot$. **Be sure to rename your output file each time to avoid rewriting results**. Combine all your simulations into a single HR diagram and draw the lines that correspond to the ZAMS and the TAMS (meaning, a line connecting the locations of the ZAMS/TAMS in the HR diagram for different masses). Discuss the variation in photospheric temperatures within the main-sequence, in comparison to the range of luminosities covered across these masses. How does this connect to the color magnitude diagrams of the first assignment?

## The impact of opacity (2 points)
During class we discussed the mass luminosity relationship that arises from a constant opacity. We can verify this explicitly by running a set of models which are computed using a constant opacity. In this case we will setup our stellar model as follows:
```julia
net = NuclearNetwork([:H1, :He4, :C12, :N14, :O16], [(:kipp_rates, :kipp_pp), (:kipp_rates, :kipp_cno)])
nz = 1000
nextra = 100
eos = EOS.IdealEOS(true)
opacity = Opacity.SimpleElectronScatteringOpacity()
turbulence = Turbulence.BasicMLT(1.0)
sm = StellarModel(StellarModels.DefaultStellarEquationSet(), nz, nextra, net, eos, opacity, turbulence);
```
Here we only use electron scattering opacity, $\kappa_{es}=0.2(1+X)$, which will provide a lower opacity than the models used in the previous part. The additional sources of opacity discussed previously have a significant impact in the lower mass models, where they rise the surface opacity significantly. **Be careful not to overwrite the outputs from your previous simulations**.

Run a series of simulations with electron scattering opacity for the same set of masses as the previous exercise. Extract the luminosities at the ZAMS for both sets of models and plot them as a function of mass. Do the simulations using electron scattering opacity satisfy the homology relationship derived in class? Is the mass luminosity function steeper or shallower when using the more detailed opacity model? How do the resulting luminosities compare at a fixed mass? It is recommended here to plot the logarithm of the mass versus the logarithm of the luminosity.

