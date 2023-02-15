# Tagging a release

We're using TagBot, so [the steps are simple](https://github.com/JuliaRegistries/Registrator.jl#triggering-new-releases-from-the-main-branch-via-the-github-app):

* Increment the `version = "X.X.X"` line in the Project.toml file of your package, and merge that commit to the main branch.
* Open that commit on github and add in a comment with `@JuliaRegistrator register`. TagBot will respond with a comment on that same commit.

New version should appear on JuliaHub in 15 minutes.

For this to work, you must be a _public_ member or owner of the SunnySuite org. See [Github instructions to change user visibility](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/publicizing-or-hiding-organization-membership#changing-the-visibility-of-your-organization-membership).

