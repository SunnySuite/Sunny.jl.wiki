For Sunny versions 0.4.3 and later, JuliaHub hosts historical documentation builds:
https://docs.juliahub.com/Sunny/atBCQ/

The is a dropdown on the bottom left of the page allowing to select the desired Sunny version.

For Sunny versions _prior_ to 0.4.3, you can build the documentation yourself locally:

```
] add Sunny@0.3.0

# From Julia
using Sunny
pkgdir(Sunny)        # find location SUNNYPATH

# From terminal
cd SUNNYPATH/docs
julia --project=@.   # load Julia with 'docs' activated
] instantiate        # find packages for old Sunny version
include("make.jl")   # build the docs

# open SUNNYPATH/docs/build/index.html in browser
```