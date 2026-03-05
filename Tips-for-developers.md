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
* Open the latest commit on github and add a comment as below. TagBot will respond and a new version should appear on JuliaHub in 15 minutes.
```
@JuliaRegistrator register

Release notes:

[Full release notes](https://sunnysuite.github.io/Sunny.jl/stable/versions.html). No breaking changes.
```

For this to work, you must be a _public_ member or owner of the SunnySuite org. See [Github instructions to change user visibility](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/publicizing-or-hiding-organization-membership#changing-the-visibility-of-your-organization-membership).

Afterwards, remember to increment the `version = "X.X.X"` line in the `Project.toml` file and update `versions.md`.

### Triggering contributed-docs rebuild

Click on the green check on the line with the last commit info. This brings up a dropdown, one line of which is "Documentation." Click the "details" link on that line, which brings up details about the build. There's a button to rerun the job on the upper right.

### Temporary environments

For testing, it can be convenient to have an environment with different package versions, e.g. release versions,
```
activate @release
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

## Possible breaking changes

These ideas were considered, but have pros and cons.

* Move `kT` specification to the calculator object construction. Discussed in [#362](https://github.com/SunnySuite/Sunny.jl/issues/362).
* Rescale LL damping $\lambda \to \lambda / S$ for consistency with SU(N). This becomes a non-trivial change when considering site-dependent spin magnitude.
* Rename `SpinWaveTheoryKPM` -> `SpinWaveTheoryKrylov`. Perhaps it should wait for a Lanczos follow-up to [arXiv:2312.08349](https://arxiv.org/abs/2312.08349).

## Docs for older versions

Github hosts docs for Sunny v0.5 and later. Earlier docs can be built manually,

```
] add Sunny@0.4.0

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

Add a remote, e.g.,
```
git remote add lzr https://github.com/Lazersmoke/Sunny.jl.git
git remote add haophys https://github.com/Hao-Phys/Sunny.jl.git
git remote add qntstv https://github.com/quantumsteve/Sunny.jl.git
```

Remove a remote, e.g.,
```
git remote rm lzr
```