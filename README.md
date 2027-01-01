# ml-train-trace

**ML Train Trace** (`ml_train_trace`): Project-independent machinery for storing data, versioning Dataset Variants and running Experiments. Projects depend on it; it never depends on a Project. See `GLOSSARY.md` and `docs/adr/`.

It began inside the page-flip repo as the ML Framework (ADR 0005) and now stands alone under this name, with its history (ADR 0008).

## Using it from a Project

Pin a released tag, never a branch, so each Project moves to a new ML Train Trace version only when it chooses to:

```toml
dependencies = ["ml-train-trace"]

[tool.uv.sources]
ml-train-trace = { git = "https://github.com/ZachBurghgraef/ML-Train-Trace", tag = "v0.1.0" }
```

`uv.lock` records the exact commit the tag points to, so builds stay the same even if a tag is moved.
To upgrade, change the tag and run `uv lock --upgrade-package ml-train-trace`.

To change ML Train Trace and a Project together, check both out side by side and switch the Project's source to the working copy for that branch:

```toml
# the path from the Project to your ML Train Trace checkout
ml-train-trace = { path = "../../ml-train-trace", editable = true }
```

Before the Project's branch merges, release ML Train Trace (below) and pin the new tag again.

## Releasing

1. Bump `version` in `pyproject.toml` (semver: a breaking change to the public API bumps the minor version while below 1.0).
2. Commit, then `git tag vX.Y.Z` with the same version, and `git push origin main vX.Y.Z`.
3. Never move or delete a pushed tag: Projects are pinned to it.
