## Communication

_Before_ you start working on something, please send a message to `#developers` channel on the [Sunny Slack server](https://join.slack.com/t/sunny-users/shared_invite/zt-1otxwwko6-LzPtp7Fazkjx2XEqfgKqtA).

## Style

We follow the BlueStyle guidelines: https://github.com/invenia/BlueStyle

## Possible starting points

Check out issues on the tracker that are marked [Good first issue](https://github.com/SunnySuite/Sunny.jl/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or [Help wanted](https://github.com/SunnySuite/Sunny.jl/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).

## Other tips

### Previewing docs on a PR

Github actions will build and host docs for each new PR. E.g., the docs for PR151 are at https://sunnysuite.github.io/Sunny.jl/previews/PR151. To find this link, navigate to "Checks passed" on a PR, go to "details", and click on the "deployed" action.

### Tagging a release

We're using TagBot, so [the steps are simple](https://github.com/JuliaRegistries/Registrator.jl#triggering-new-releases-from-the-main-branch-via-the-github-app):

* Open the latest commit on github and add a comment, `@JuliaRegistrator register`. TagBot will respond with a comment on that same commit.

New version should appear on JuliaHub in 15 minutes.

For this to work, you must be a _public_ member or owner of the SunnySuite org. See [Github instructions to change user visibility](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/publicizing-or-hiding-organization-membership#changing-the-visibility-of-your-organization-membership).

Afterwards, remember to increment the `version = "X.X.X"` line in the `Project.toml` file.

### Triggering contributed-docs rebuild

Click on the green check on the line with the last commit info. This brings up a dropdown, one line of which is "Documentation." Click the "details" link on that line. This brings you to.a page with details about the build, and there's a button to rerun the job on the upper right.

### Development Makie

Makie 0.20 will bring a lot of important bugfixes. Prior to release, one can get the beta-20 branch using:

```
] add Makie#sd/beta-20 MakieCore#sd/beta-20 GLMakie#sd/beta-20 WGLMakie#sd/beta-20
```

To checkout Makie for development, another option is:
```
activate @makie
dev Makie
```
then go to `~/.julia/dev/Makie` and switch to desired branch `git checkout sd/beta-20`, then back in Julia package manager,
```
dev MakieCore GLMakie WGLMakie
```
The shared environment `@makie` makes it easy to switch back and forth between release and development branches. [Explained by Julius Krumbiegel on Slack!]

See also: 
 - https://discourse.julialang.org/t/how-to-display-moving-objects-in-makie-jl/54282/9
 - https://discourse.julialang.org/t/makie-linking-cameras-in-multiple-3d-plots/83309/6

### Adding coauthors to commits

It is possible to add co-authors to a Github PR by adding a trailing line to the squashed commit message. Figuring out the precise line to add is tricky. [This blog post](https://hynek.me/til/easier-crediting-contributors-github/) provides a script, which you might call gcoauthored:
```
#!/bin/bash

account=$1
data=$(curl -s https://api.github.com/users/$account)
id=$(echo $data | jq .id)
name=$(echo $data | jq --raw-output '.name // .login')

printf "Co-authored-by: %s <%d+%s@users.noreply.github.com>\n" "$name" $id $account
```

Or copy-paste from here:
```
Co-authored-by: David A. Dahlbom <34151623+ddahlbom@users.noreply.github.com>
Co-authored-by: Sam Quinn <2996388+Lazersmoke@users.noreply.github.com>
Co-authored-by: Harry Lane <119619760+hlane33@users.noreply.github.com>
Co-authored-by: Hao Zhang (张浩) <18704443+Hao-Phys@users.noreply.github.com>
```

## Planned breaking changes

* `reciprocal_space_path` takes `dq` in inverse Å, rather than density in Å.
* `dynamical_correlations` takes target `dω` in meV, and rounds to integer. This replaces `nω`.

Should `broaden_energy` take an _integrated_ broadening kernel? This would allow taking the Dirac-function limit without special hacks. For example, it would support replacing `broaden_energy(sc, vals, (ω,ω₀)->lorentzian(ω-ω₀, η))` with `η` that is `ω₀` dependent and goes to zero with `ω₀`.

**Maybe**:

* Use lower-case `s` as SU(2) label, to distinguish from operators `S`.
* Explicit units with Unitful.jl 
* AtomsBase compatibility. Will require more atomic information in crystal, e.g., explicit charge states.
* Remove `latvecs` from `System` constructor. Instead, create an empty system and require a reshaping.

**In process*:

* `set_onsite_coupling!` and `set_pair_coupling!` now prefer a closure
* Removal of `spin_operators`. Use `spin_matrices` instead.
* Replace `large_S_spin_operators` and `large_S_stevens_operators` with `spin_matrices(Inf)` and stevens_matrices(Inf)`.
* Remove `biquad` argument to `set_exchange!`. Use the more general `set_pair_coupling!` interface instead.

## Docs for older versions

For Sunny versions 0.4.3 and later, JuliaHub hosts historical documentation builds:
https://docs.juliahub.com/Sunny/atBCQ/

The is a dropdown on the bottom left of the page allowing to select the desired Sunny version.

For Sunny versions _prior_ to 0.4.3, we can give users these instructions:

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