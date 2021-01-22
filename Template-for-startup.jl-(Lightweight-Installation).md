# Create your own startup file
1. Copy the template below
2. Store the template file under `<path-to-julia-home>\.julia\config\startup.jl`
3. Create your folder, where you'd like to work. Adapt the `juliaWorkingDir` variable to your needs (line 5) and save it, (be aware of using /)
4. Whenever Julia is started, this `startup.jl` file is executed.

```
# Julia startup file
# This file should contain site-specific commands to be executed on Julia startup;
# Users may store their own personal commands in `~/.julia/config/startup.jl`.

# set variable: juliaWorkingDir, be aware of using /
juliaWorkingDir = "D:/work/julia"

println("... executing startup file ", @__FILE__)
println("... Julia package directories: ", DEPOT_PATH)

# Change Directory of Julia package directory (default: in %USERPROFILE%\.julia)
cd(juliaWorkingDir)
println("... Starting Julia in " * pwd())

# Support revise() in order that code changes are automatically compiled
# (https://timholy.github.io/Revise.jl/stable/config.html)
try
    @eval using Revise
    # Turn on Revise's automatic-evaluation behavior
    Revise.async_steal_repl_backend()
    println("... Revise started")
catch err
    @warn "... Could not load Revise."
end

# Package Makie is used for plotting (it's installed at the first time using ModiaMath), other options are PyPlot/Makie/Nothing
ENV["MODIA_PLOT_PACKAGE"] = "Makie"
println("... ENV[\"MODIA_PLOT_PACKAGE\"] = \"", ENV["MODIA_PLOT_PACKAGE"], "\"")
```