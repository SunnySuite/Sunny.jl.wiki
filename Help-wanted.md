## Some ideas for people looking to get involved with Sunny development

### Better workflow for Sunny tutorials

David and Martin are working on Sunny tutorials using Jupyter notebooks. You can see some examples here: https://github.com/ddahlbom/SunnyTutorials . Right now, Jupyter notebooks don't work very well with Git. Certainly you can do "git push", but you can't easily see diffs or resolve merge conflicts in notebooks. One possibility to is to check in a "bare" Jupyter notebook (no cells evaluated) and then have Github actions (1) automatically run all the cells in a Julia process, and then (2) automatically generate and check in a static HTML file that we can link to. Some explanation of steps is here: https://innerjoin.bit.io/automate-jupyter-notebooks-on-github-9d988ecf96a6 . Also, this is not unlike what Cole set up for the auto-building of Sunny docs in the main Sunny repo. Such notebooks should probably not contain any long running simulations (a few minutes max), but that is probably better for tutorial notebooks anyway. If you're interested in setting this up, let me (K.B.) know, and I can try to help.

**Update** Perhaps the best way to go is to use [Literate.jl](https://github.com/fredrikekre/Literate.jl) which can automatically generate Jupyter notebooks.

### More automation in doc generation

Right now the library API docs in https://raw.githubusercontent.com/SunnySuite/Sunny.jl/main/docs/src/library.md have a tendency to fall out of sync with the `export`ed functions in https://github.com/SunnySuite/Sunny.jl/blob/main/src/Sunny.jl . I wonder if there is a better way of setting this up to avoid redundancy. Perhaps we can look at the Documenter.jl `@autodocs` macro for inspiration: https://juliadocs.github.io/Documenter.jl/stable/man/syntax/#@autodocs-block .

### Measure code coverage of test suite

It would be nice to know how much of Sunny.jl our test suite is actually testing, and maybe include a badge on the Github repo. Apparently there are a lot of Julia tools for this. To generate `.cov` files, use:
```
Pkg.test("Sunny"; coverage=true)
```

Maybe a better way to explore is [LocalCoverage.jl](https://github.com/JuliaCI/LocalCoverage.jl). Some explanation here: https://tamaspapp.eu/post/julia-local-coverage/

For example,
```
using LocalCoverage
generate_coverage("Sunny"; genhtml=true, show_summary=true, genxml=false) # defaults shown
open_coverage("Sunny")
# then, eventually
clean_coverage(pkg; rm_directory=true)
```

As of Aug 26, 2022 it might not work on Julia 1.8:
https://github.com/JuliaCI/LocalCoverage.jl/issues/31