## Some ideas for people looking to get involved with Sunny development

### Known issues

Browse the [Github Issues](https://github.com/SunnySuite/Sunny.jl/issues) tab and if interested, join the conversation.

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

### Contact us

If you're interested in a research project within the Sunny codebase, send and email to kbarros@lanl.gov.

