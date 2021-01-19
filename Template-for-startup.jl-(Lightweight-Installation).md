# Create your own startup file
1. Copy the template below
2. Store the template file under `<path-to-julia-home>\.julia\config\startup.jl`
3. Adapt the `<path-to-julia-home>` variables to your needs (line 37, 60) and save it
4. Whenever Julia is started, this `startup.jl` file is executed.

```
# This file should contain site-specific commands to be executed on Julia startup;
# Users may store their own personal commands in `~/.julia/config/startup.jl`.

# Define string macro:  R"string"  which does not interpret special characters like \ in string
macro R_str(s)
  s
end


println("... execution of ", @__FILE__)
# Change prompt colors, since default ones are hard to see on white background
function customize_colors(repl)
   # Customize colors:
   #   https://docs.julialang.org/en/latest/stdlib/REPL/
   #
   # Available colors:
   #   ?Base.text_colors
   #      :normal, :default, :bold, :black, :blink, :blue, :cyan, :green, :hidden, 
   #      :light_black, :light_blue, :light_cyan, :light_green, :light_magenta,
   #      :light_red, :light_yellow, :magenta, :nothing, :red, :reverse, :underline,
   #      :white, or :yellow as well as the integers 0 to 255 inclusive.
   #
   repl.prompt_color = Base.text_colors[:blue]
   repl.help_color   = Base.text_colors[:magenta]
   repl.shell_color  = Base.text_colors[:magenta]
   repl.input_color  = Base.text_colors[:magenta]
   repl.answer_color = Base.text_colors[:magenta] 
end
Base.atreplinit(customize_colors)
ENV["JULIA_WARN_COLOR"] = :light_red
ENV["JULIA_INFO_COLOR"] = :magenta


# Package directory is defined with environment variable:
# JULIA_DEPOT_PATH
# Change Directory of Julia package directory (default: in %USERPROFILE%\.julia)
ENV["JULIA_DEPOT_PATH"] = R"<path-to-julia-home>\.julia"
println("... Julia package directories: ", DEPOT_PATH)


# Support revise()
# https://timholy.github.io/Revise.jl/stable/
atreplinit() do repl
    @async try
        sleep(0.1)
        @eval using Revise
        @async Revise.wait_steal_repl_backend()
    catch
        @warn("Could not load Revise. Did you Pkg.add("Revise")?")
    end
end


# Package Makie is used for plotting (it's installed at the first time using ModiaMath)
ENV["MODIA_PLOT_PACKAGE"] = "Makie"
println("...    ENV[\"MODIA_PLOT_PACKAGE\"] = \"", ENV["MODIA_PLOT_PACKAGE"], "\"")


# all added packages are stored under .\julia\packages
cd(R"<path-to-julia-home>\.julia\dev")
println("... Starting Julia in " * pwd())
```