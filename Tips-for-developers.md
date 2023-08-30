## Style

We follow the BlueStyle guidelines: https://github.com/invenia/BlueStyle

## Communication

_Before_ you start working on something, please send a message to `#developers` channel on the [Sunny Slack server](https://join.slack.com/t/sunny-users/shared_invite/zt-1otxwwko6-LzPtp7Fazkjx2XEqfgKqtA).

## Possible starting points

Check out issues on the tracker that are marked [Good first issue](https://github.com/SunnySuite/Sunny.jl/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

## Previewing docs on a PR

Github actions will build and host docs for each new PR. E.g., use https://sunnysuite.github.io/Sunny.jl/previews/PR151 to see the docs associated with the 151st PR: https://github.com/SunnySuite/Sunny.jl/pull/151

## Tagging a release

We're using TagBot, so [the steps are simple](https://github.com/JuliaRegistries/Registrator.jl#triggering-new-releases-from-the-main-branch-via-the-github-app):

* Open the latest commit on github and add a comment, `@JuliaRegistrator register`. TagBot will respond with a comment on that same commit.

New version should appear on JuliaHub in 15 minutes.

For this to work, you must be a _public_ member or owner of the SunnySuite org. See [Github instructions to change user visibility](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/publicizing-or-hiding-organization-membership#changing-the-visibility-of-your-organization-membership).

Afterwards, remember to increment the `version = "X.X.X"` line in the `Project.toml` file.
