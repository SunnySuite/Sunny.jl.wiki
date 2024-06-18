## Communication

_Before_ you start working on something, please send a message to `#developers` channel on the [Sunny Slack server](https://join.slack.com/t/sunny-users/shared_invite/zt-1otxwwko6-LzPtp7Fazkjx2XEqfgKqtA).

## Style

We mostly follow the BlueStyle guidelines: https://github.com/invenia/BlueStyle, but with flexibility in spaces around binary operations (e.g. `a*x + b`).

## Other tips

### Previewing docs on a PR

Github actions will build and host docs for each PR in progress. To find the link, navigate to "Checks passed" on a PR, go to "details", and click on the "deployed" action.

### Tagging a release

We're using TagBot, so [the steps are simple](https://github.com/JuliaRegistries/Registrator.jl#triggering-new-releases-from-the-main-branch-via-the-github-app):

* Review changes and mark the release date in `docs/src/versions.md`.
* Open the latest commit on github and add a comment, `@JuliaRegistrator register`. TagBot will respond with a comment on that same commit.

New version should appear on JuliaHub in 15 minutes.

For this to work, you must be a _public_ member or owner of the SunnySuite org. See [Github instructions to change user visibility](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/publicizing-or-hiding-organization-membership#changing-the-visibility-of-your-organization-membership).

Afterwards, remember to increment the `version = "X.X.X"` line in the `Project.toml` file and update `versions.md`.

### Triggering contributed-docs rebuild

Click on the green check on the line with the last commit info. This brings up a dropdown, one line of which is "Documentation." Click the "details" link on that line. This brings you to.a page with details about the build, and there's a button to rerun the job on the upper right.

### Temporary environments

It can be convenient to have an environment with different package versions, e.g.
```
activate @sunny-stable
add Sunny, GLMakie
```

To create an environment with development Makie:
```
activate @makie-dev
dev Makie
```
then go to `~/.julia/dev/Makie` and switch to desired branch `git checkout <branch>`, then back in Julia package manager,
```
dev MakieCore GLMakie WGLMakie
```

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
Co-authored-by: Xiaojian Bai <39226486+XiaojianBai@users.noreply.github.com>
Co-authored-by: AlinNiraula <156613755+AlinNiraula@users.noreply.github.com>
Co-authored-by: BhushanThipe <89914666+0ParadoX1@users.noreply.github.com>
```

## Planned breaking changes 0.6

* Rescale LL damping $\lambda \to \lambda / S$ for consistency with SU(N).
* Correct sign of magnetic moment
* Fix intensities from classical dynamics (remove $\Delta \omega$ factor)
* Swap ``q`` convention in structure factor to match documentation?

## Planned breaking changes 0.7

* `reciprocal_space_path` takes `dq` in inverse Å, rather than density in Å.
* `dynamical_correlations` takes target `dω` in meV, and rounds to integer. This replaces `nω`.
* Use lower-case `s` as SU(2) label, to distinguish from operators `S`.

**Maybe**:

* `minimize_energy!` should require a number of iterations.
* Explicit units with Unitful.jl 
* AtomsBase compatibility. Will require more atomic information in crystal, e.g., explicit charge states.
* Should SpinInfo ($S$ and $g$-tensor) go into Crystal?
* Remove `latvecs` from `System` constructor. Instead, create an empty system and require a reshaping.
* Should `broaden_energy` take an _integrated_ broadening kernel? This would allow taking the Dirac-function limit without special hacks. For example, it would support replacing `broaden_energy(sc, vals, (ω,ω₀)->lorentzian(ω-ω₀, η))` with `η` that is `ω₀` dependent and goes to zero with `ω₀`.

### Symmetry changes

* If only a spacegroup number is provided, require symmetry ops from standard spacegroup setting (ITC).

* ~~Reorder atoms so that those in the standard primitive cell (distinct under centering operations) are contiguous at the beginning?~~ [Too confusing to split atoms in a Wyckoff]

Bravais defines transformation to primitive using:
```julia
using Bravais
for c in ('F', 'I', 'R', 'C', 'A')
    println("Center $c")
    println(primitivebasismatrix(c)) 
end
```

Joe might be using different ones?

```julia
f2p = [1,1,0; 0,1,1; 1,0,1] / 2
i2p = [1,1,-1; -1,1,1; 1,-1,1] / 2
r2p = [1,-1,-1; -2,-1,-1; 1,2,-1] / 3
c2p = [1,-1,0; 1,1,0; 0,0,2] / 2
a2p = [2,0,0; 0,1,-1; 0,1,1] / 2
b2p = [1,0,-1; 0,2,0; 1,0,1] / 2
```

These are the centering operations:
```
A: x,y+1/2,z+1/2
C: x+1/2,y+1/2,z
F: x+1/2,y+1/2,z
   x+1/2,y,z+1/2
   x,y+1/2,z+1/2
I: x+1/2,y+1/2,z+1/2
R: x+2/3,y+1/3,z+1/3
   x+1/3,y+2/3,z+2/3
```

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

## Modifying git remotes

For example:
```
git remote add lzr https://github.com/Lazersmoke/Sunny.jl.git
git remote rm lzr
```