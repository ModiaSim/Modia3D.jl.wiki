# Getting started with Julia, Modia and ModiaMath.
The following installation guidelines are for Julia v1.5.2 under Windows 10. If it is possible use a portable version. For Linux or Mac users the installation steps should be quite similar. 

These installation guidelines are a lightweight version. Therefore, we use package [Makie](http://makie.juliaplots.org/stable/) for plotting, and there is no [3D simulation](https://github.com/ModiaSim/Modia3D.jl). Thus, we can skip installing Python (Anaconda Python) for PyPlot and the [DLR Visualization Library](https://visualization.ltx.de/) for 3D simulation. If you're interested see the [extensive installation guide](https://github.com/ModiaSim/Modia3D.jl/wiki/Full-Installation-Guide-for-Julia,-Modia3D,-ModiaMath,-Modia). 

Julia might fill up your user profile so be aware by installing Julia under Windows. We'd recommend you creating a new environment variable `JULIA_DEPOT_PATH = <path-to-julia-home>/.julia` **before** installing Julia. How to set an environment variable under Windows 10 is explained [here](https://www.techjunkie.com/environment-variables-windows-10/). A path should not contain a whitespace.
Please read the following guidelines carefully. 

There is a known [issue ](https://github.com/JuliaLang/julia/issues/38411), you'd might encounter problems during installation of Julia v1.5.3 under Windows 10. It might help setting `JULIA_DEPOT_PATH = C:/Users/NeumAn/.julia`. Here 'NeumAn' is my user name, or skip setting the environment variable.
If you still have problems, take this [Julia 1.5.2 version for Windows 10 win64](https://dlrmax.dlr.de/get/65bd5b95-b1cb-5da1-a0b9-27d10fcbe32d/).

For further information about ModiaSim project go to https://github.com/ModiaSim .

# Installation and Configuration of Julia, Modia and ModiaMath

## Setting an Environment Variable
You need to define where all Julia packages like ModiaMath and Modia are stored.
* Create an environment variable called `JULIA_DEPOT_PATH`
    * Set `JULIA_DEPOT_PATH = <path-to-julia-home>/.julia` (e.g. `<path-to-julia-home>/.julia = D:/home/.julia`)

## Installing Julia
1. Download the latest stable version of Julia, based on the platform you are using, if available use a portable version from the [Julia](https://julialang.org/downloads/) homepage [https://julialang.org/downloads/](https://julialang.org/downloads/)
2. Unzip Julia (portable) in your Julia installation directory `<path-to-julia-installation>`
    * E.g. `<path-to-julia-installation> = D:/software/julia-1.5.2-win64`
3. Add the Julia installation directory to the `PATH` environment variable 
`PATH = <path-to-julia-installation>\bin`
4. Test Julia
    * Open a command window (cmd), write down `julia`
        * This will open the Julia command window. The Julia command line is called `REPL`
    * If Julia starts: **Congratulations!!** 🥇 👍 
    * Otherwise open `<path-to-julia-installation>/bin/julia.exe`, if this works go back to step 3
5. Close Julia window, or type `exit()`


## Installing Packages and Configuring Julia Modia / ModiaMath Packages
Downloading, installing and testing packages take some time, so be patient and drink a cup of coffee.
1. Open a Julia `REPL`
    * Open a command window (cmd), write down `julia`. This opens a Julia `REPL`
2. Adding some packages, typing the following into the `REPL`
    * `using Pkg`
    * `Pkg.add("Revise")`
    * `Pkg.add(path="https://github.com/ModiaSim/ModiaPlot.jl#main")`
    * `Pkg.add(path="https://github.com/ModiaSim/ModiaBase.jl#main")`
    * `Pkg.add(path="https://github.com/ModiaSim/TinyModia.jl#main")`
    *  `Pkg.add(path="https://github.com/ModiaSim/TinyModia.jl#main")`
`Pkg.add(path="https://github.com/ModiaSim/TinyModia.jl#main")`
`Pkg.add(path="https://github.com/ModiaSim/TinyModia.jl#main")`
`Pkg.add(path="https://github.com/ModiaSim/TinyModia.jl#main")`
    * `exit()`
3. Configure Julia with a `startup.jl` file
    * Create folder `config` under `<path-to-julia-home>/.julia`
    * Open [startup.jl template](https://github.com/ModiaSim/Modia3D.jl/wiki/Template-for-startup.jl), adapt it to your needs and save it under `<path-to-julia-home>/.julia/config/startup.jl`
4. Test ModiaMath and Modia package
    * Open a Julia `REPL`
    * `using ModiaMath`
    * `include("$(ModiaMath.path)/examples/Simulate_Pendulum.jl")`
    * Further tests are available under
        * `include("$(ModiaMath.path)/demos/rundemos.jl")`
    * `using Modia`
    * `include("$(Modia.ModiaDir)/examples/CurrentController.jl")`
    * `exit()`


***
# Installation and Configuration of VS Codium
In this course we recommend using a portable VS Codium version as editor for Julia. VS Codium is a clone of VS Code. It’s identical to VS Code with the single biggest difference that unlike VS Code, VS Codium doesn’t track your usage data.

## Installing VS Codium or VS Code
For further information see https://vscodium.com/
* Download VS Codium (Portable) https://portapps.io/app/vscodium-portable/ 
* Install VS Codium


## Installing the Julia extension for VS Codium
For further information see https://www.julia-vscode.org/docs/dev/gettingstarted/#Installation-and-Configuration-1
* Start or open VS Codium `<path-to-VSCodium>\vscodium-portable.exe`
* Select **View** and then click **Extensions** to open Extension View. 
* Enter the term `julia` in the marketplace search box. Click the green **Install** button to download the extension. 

**NOTE**: It is recommended that you restart VS Codium after installation.

If you managed to start Julia from command window, which means you installed Julia into a standard location on Mac or Windows, or if the Julia binary is on your `PATH` environment, the Julia VS Codium extension automatically finds your Julia installation. You do not need to configure the extension. Otherwise you have to configure your extension: see https://www.julia-vscode.org/docs/dev/gettingstarted/#Installation-and-Configuration-1

## Running Julia Code with VS Codium or VS Code
* Select **File** and then click **Open Folder...** and browse to folder `<path-to-julia-home>/.julia/packages/ModiaMath`
* Open `~/examples/Simulate_Pendulum.jl`
  * Select **View** and then click **Command Palette...** and choose **Julia: Execute File**
  * If more tabs are opened in your editor the actual file will be executed
  * You could create a shortcut for that
* See also https://www.julia-vscode.org/docs/dev/userguide/runningcode/

## Other editors and IDEs for Julia

Juno, VS Code, Jupyter, Pluto.jl, Vim, Emacs, SublimeText, NotePad++ (see listed editors: [Julia Editors](https://julialang.org/))

For further remarks or if you encounter problems, please feel free to contact Andrea Neumayr (andrea.neumayr[at]dlr.de).