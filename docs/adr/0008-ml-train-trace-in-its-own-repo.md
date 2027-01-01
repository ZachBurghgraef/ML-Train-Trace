# The ML Framework becomes ML Train Trace, in its own repo, and Projects pin a release tag

ADR 0005 kept the **ML Framework** inside the page-flip repo as a uv workspace member until it could stand alone. It now has its own repo (`ML-Train-Trace` on GitHub), split out with its history by `git subtree split`, which gives the same result as the `git filter-repo` command ADR 0005 named. page-flip is no longer its home: every **Project**, page-flip included, is a separate repo that depends on it.

It is renamed **ML Train Trace**: the distribution `ml-train-trace`, imported as `ml_train_trace`. The name says what it is for. Every trained model can be traced back through its run to the **Dataset Variant**, **Manifest** and **Items** it came from. "Framework" said only that it was generic. ADRs 0001–0007 keep the old name, because they record what was decided under it. The glossary entry names both.

A Project depends on it through a uv git source pinned to a release tag:

```toml
[tool.uv.sources]
ml-train-trace = { git = "https://github.com/ZachBurghgraef/ML-Train-Trace", tag = "v0.1.0" }
```

`uv.lock` records the commit each tag points to. A Project moves to a new version only when it changes the tag, so a change to ML Train Trace can't break every Project at once. To change both together, a Project's branch switches the source to an editable path to a local checkout. It pins the new tag again before it merges. Pushed tags are never moved or deleted. It is still not published to PyPI.

ML Train Trace now supplies its own PyTorch CUDA index pins, which the page-flip workspace root used to supply. Its boundary test still forbids path and workspace sources, and it allows index sources.

## Considered Options

- **Keep the name ML Framework.** It describes every generic ML library equally well, and it doesn't match the repo's name.
- **Depend on a local path in every Project.** This is simple, but every Project then runs whatever is checked out. One unfinished change breaks all of them, and a Project's results can't be reproduced from its lock alone.
- **Pin a commit hash (`rev`) instead of a tag.** The lock is just as exact either way. A tag is readable and marks a release someone chose to make.
- **Publish to PyPI now.** Not yet: a private git repo with tags gives pinned versions without a public release.
