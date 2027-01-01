# ml-framework

The **ML Framework** (`ml_framework`): Project-independent machinery for storing data, versioning Dataset Variants and running Experiments. Projects depend on it; it never depends on a Project. See `GLOSSARY.md` and `docs/adr/`.

It began inside the page-flip repo (ADR 0005) and now stands alone; its history came with it.

## Using it from a Project

Pin a released tag, never a branch, so each Project moves to a new ML Framework version only when it chooses to:

```toml
dependencies = ["ml-framework"]

[tool.uv.sources]
ml-framework = { git = "https://github.com/ZachBurghgraef/ml-framework", tag = "v0.1.0" }
```

`uv.lock` records the exact commit the tag points to, so builds stay the same even if a tag is moved.
To upgrade, change the tag and run `uv lock --upgrade-package ml-framework`.

To change the ML Framework and a Project together, check both out side by side and switch the Project's source to the working copy for that branch:

```toml
# the path from the Project to your ML Framework checkout
ml-framework = { path = "../../ml-framework", editable = true }
```

Before the Project's branch merges, release the ML Framework (below) and pin the new tag again.

## Releasing

1. Bump `version` in `pyproject.toml` (semver: a breaking change to the public API bumps the minor version while below 1.0).
2. Commit, then `git tag vX.Y.Z` with the same version, and `git push origin main vX.Y.Z`.
3. Never move or delete a pushed tag: Projects are pinned to it.
