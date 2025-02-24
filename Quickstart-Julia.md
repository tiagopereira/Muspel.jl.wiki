Want to start using `Muspel` but are new to Julia? Here is a quick guide on getting Julia installed and adding packages in the `Muspel` ecosystem.

## 1. Getting started

* Download and install the most recent stable release from the [Julia website](https://julialang.org/downloads/)
* Make sure that Julia is added to your `$PATH`, so you can start it from the terminal. You need to know the location of the Julia binary folder. For example, in macOS it will be somewhere like `/Applications/Julia-1.11.app/Contents/Resources/julia/bin`, so you can add to the path in your `.bash_profile` or `.zshrc` (slightly different for tcsh):

```bash
export PATH=/Applications/Julia-1.11.app/Contents/Resources/julia/bin/:$PATH
```

* You can then start Julia by entering `julia` in a new terminal. You should then enter the Julia terminal (or REPL), which shows a prompt like `julia>`
* Then its time to start installing packages. Julia installs packages into a folder in your user directory (in macOS and Linux, it will be under `~/.julia`). To install packages in Julia, the easiest is to enter its package manager in the Julia REPL. Press the `]` key, and the prompt will change from `julia>` to something like `(@v1.11) pkg>`. In the package manager, packages are installed with "add package_name".
* For scientific programming in Julia, I recommend installing the following packages all in one command:
```julia
(@v1.11) pkg> add add BenchmarkTools Coverage Distributions Polynomials ProgressMeter IJulia Unitful PhysicalConstants FortranFiles HDF5 OhMyREPL PyCall PyPlot LaTeXStrings Interpolations Revise SpecialFunctions StaticArrays UnitfulRecipes YAML
```
* Note that the above does **not** install `Muspel` (this is covered below). It includes `IJulia`, which are jupyter kernels for Julia and `PyPlot`, which is a Julia interface to `matplotlib`. Both of these need python, and by default Julia will create its own conda installation to get all the python stuff. 
* One of the packages installed above is `OhMyREPL`, which makes the REPL look nicer. I recommend loading it by default, together also with the `Revise` package. To do this, create a file under `~/.julia/config/startup.jl` (or edit it if already exists), with the contents:

```julia
# Packages to use only on REPL
using Pkg: Pkg
atreplinit() do repl
    try
        @eval using Revise
        @async Revise.wait_steal_repl_backend()
    catch
    end

    try
        @eval using OhMyREPL
    catch e
        @warn "error while importing OhMyREPL" e
    end
end
```

## 2. Install Muspel and associated libraries

* `Muspel` is a registered Julia package and can be installed normally. However, if you are going to be developing `Muspel`, or need access to the most recent features, it is recommended to do a developer install. The difference is that in a developer install, `Muspel` follows the latest version in your folders, while the default install just downloads the latest release from the `Muspel` repository. If in doubt, do a default install.
* Default install:

```julia
(@v1.11) pkg> add Muspel Transparency AtomicData
```
* Developer install:
   * Start by cloning the repositories of [Muspel](https://github.com/tiagopereira/muspel.jl), [Transparency](https://github.com/tiagopereira/Transparency.jl) and [AtomicData](https://github.com/tiagopereira/AtomicData.jl) into folders in your machine.
   * Once you have the repositories above, you'll need to install each package individually. The order is important. Start with `AtomicData`, then `Transparency`, and finally `Muspel`. In the terminal go to the directory **below** the package to install. For example, if you have `AtomicData` under `~/progs/AtomicData.jl`, go to `~/progs` and then start julia and enter the package manager. Then, do:

```julia
(@v1.11) pkg> dev ./AtomicData.jl
```
   * Repeat for `Transparency`, and `Muspel`, and you're done!


## 3. Starting Julia

If all goes well, you've installed Julia, `Muspel` and associated packages. When you start `julia` from the terminal, you should be able to load `Muspel` without any errors, e.g.:

```julia
$ julia
(...)
julia> using Muspel

julia>
```
If there were changes to the source code, it may precompile `Muspel`. By default, Julia starts with only one thread. To start Julia with multiple threads, you need to use the `-t` flag. For example, starting with 8 threads:
```julia
$ julia -t 8
```
Note that threads are only used if the Julia code explicitly uses them, otherwise everything will run in single thread.

Other ways of starting Julia is via jupyter. When you installed `IJulia` above, this should have already created jupyter kernels that are visible when you start jupyter in your machine. However, by default these kernels are for single thread only. To start julia in jupyter with multiple threads, the recommended way is to set the environment variable `JULIA_NUM_THREADS` **before** you start jupyter, e.g.:

```bash
$ export JULIA_NUM_THREADS=8
$ jupyter lab
```

## 4. Updating Julia and packages

* A minor version update (e.g. from 1.11.2 to 1.11.3) is harmless and requires little change (just ensure that `$PATH` points to the correct place). When you start the new version, you may want to go to the package manager and precompile everything, to ensure faster loading times:
```julia
(@v1.11) pkg> precompile
```

* A major version update (e.g. from 1.10.8 to 1.11.1) requires not just updating `$PATH`, but installing all the packages again (see above), since Julia splits the packages by version name.
* To update Muspel, Transparency, and AtomicData, it depends on how you installed them. Default install: 
```julia
(@v1.11) pkg> update Muspel
```

* Developer install: just go to the repository directory and do `git pull`.
