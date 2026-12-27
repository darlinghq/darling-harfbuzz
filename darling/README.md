# HarfBuzz in Darling

The `darling` branch is an upstream HarfBuzz release plus this directory. The upstream sources are not changed.
Darling builds it as a static library that CoreText links; its symbols are hidden.

## Moving to a new upstream release

Fonts can come from untrusted places, so take upstream's releases, security fixes first of all, promptly:

    git remote add upstream https://github.com/harfbuzz/harfbuzz.git
    git fetch upstream tag <version>
    git checkout darling
    git merge <version>

The merge does not conflict as long as only `darling/` differs. Then move the submodule pin in darling, build all
slices (x86_64, i386, arm64 and ppc) and run the CoreText tests.
