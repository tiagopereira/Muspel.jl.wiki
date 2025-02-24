Much of the operations in `Muspel` require working with a simulation or model atmospheres. These have to be loaded into structures such as `Atmosphere1D` or `Atmosphere3D`. Note that a 3D model can be loaded into both a `Atmosphere1D` and `Atmosphere3D`, the difference is that `Atmosphere1D` has only the vertical velocity, while `Atmosphere3D` has the full vector.

## Manual loading

If you have all the variables, you can load them into an atmosphere structure in the following way:

```julia
julia> using Muspel
julia> my_atoms = Atmosphere1D(nx, ny, nz, z, temperature, vz, n_e, nH1, n_p)
```

Where `n_e` is the electron density, `nH1` the neutral hydrogen density and `n_p` the proton density. All quantities in SI. 

## Helper functions

It is unlikely you already have all of the variables for a manual load. Most often, you'll have atmosphere file(s), usually Bifrost format, RH 1.5D, or Multi3D. Currently, `Muspel` has no native support for Bifrost files (have a look at [BifrostTools](https://github.com/ita-solar/BifrostTools.jl), which provide a start). So the supported atmospheres are currently RH 1.5D and Multi3D. Here is how to load them:

- **RH 1.5D atmospheres:**

```julia
julia> my_atmos = read_atmos_rh(atmos_file)
```

- **Multi3D atmospheres:**

```julia
julia> my_atmos = read_atmos_multi3d(mesh_file, atmos_file)
```

Note that for Multi3D you need both the mesh file and the (input) atmosphere file. These functions calculate automatically the number density of neutral hydrogen and protons. However, if you already have hydrogen populations from a non-LTE run, there are other functions that use the NLTE populations instead (and also return the hydrogen populations): 

- **RH 1.5D atmospheres with hydrogen in NLTE:**

```julia
julia> my_atmos, h_pops = read_atmos_hpops_rh(atmos_file, aux_file)
```
Where `aux_file` is a file of type `output_aux.hdf5` that contains populations for a hydrogen atom.

- **Multi3D atmospheres with hydrogen in NLTE:**

```julia
julia> my_atmos, h_pops = read_atmos_hpops_multi3d(mesh_file, atmos_file, hpops_file)
```
Where `hpops_file` is a file of type `out_pop` that contains populations for a hydrogen atom.

## Slicing atmospheres

Atmosphere objects can be sliced in all three dimensions, e.g.:

```julia
julia> atm_slice = my_atmos[:, 1, 1]
```
will give a 1D atmosphere that is the first column of `my_atmos`, for all depth points. If you want to ignore the first and last depth points, you can also slice in z:
```julia
julia> atm_slice = my_atmos[10:end-10, 1, 1]
```
It is also possible to slice across several x and y columns:
```julia
julia> atm_slice = my_atmos[10:end-10, 1:5:20, 1:5:20]
```


When you slice an `Atmosphere3D` object, the result is always an `Atmosphere1D` object.

