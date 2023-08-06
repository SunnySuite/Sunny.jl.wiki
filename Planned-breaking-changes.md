## Sunny 0.5

**Done**:

* New syntax for setting interactions from spin operators? This sets the stage for generalized pair couplings: https://github.com/SunnySuite/Sunny.jl/issues/63#issuecomment-1500905363
* Creating a `SampledCorrelations` (instant or static) will not automatically collect an initial sample.
* `polarize_spin!` -> `set_dipole!`.
* `set_coherent_state!` -> `set_coherent!`.
* Make `g` a required named parameter in `SpinInfo`.
* Rename `reshape_geometry` -> `reshape_supercell` and `resize_periodically` -> `resize_supercell`.

**Planned**:

* $\mathbf{q}$-space path in absolute units.
* Rename `all_sites` -> `eachsite`.
* Remove `delta_function_kernel`. Allow `intensity_formula` to omit `kernel` argument to get the same behavior.
* Remove `:large_S` mode, and replace functionality with `rescale_couplings_for_large_S_limit!(sys)`.

**Maybe**?

* Require Julia 1.9. This will allow the use of package extensions (https://docs.julialang.org/en/v1/manual/code-loading/#man-extensions) instead of Requires.jl.
* Remove `latvecs` from `System` constructor. Instead, create an empty system and require a reshaping.
