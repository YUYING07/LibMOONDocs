# LibMOON+ documentation

[Read the manual](https://libmoondocs.readthedocs.io/en/latest/) · [Edit the source](https://github.com/xzhang2523-c/libmoon/tree/main/readthedocs) · [Published source revision](libmoon)

This repository publishes the manual at the existing Read the Docs address. The `libmoon` Git submodule pins the documentation, examples, figures and result archives to one revision. The original `source/` and generated `build/` directories remain available for historical reference.

## Preview the published revision

From this checkout in a Python 3.11 environment, run

```bash
git submodule update --init libmoon
python -m pip install -r docs/requirements.txt
python -m sphinx -W --keep-going -b html libmoon/readthedocs _build/html
```

Open `_build/html/index.html`. Building the site does not require PyTorch.

## Publish an update

Edit the [manual in the library repository](https://github.com/xzhang2523-c/libmoon/tree/main/readthedocs) first. In this repository, fetch the library and check out the reviewed revision inside the submodule. Build the preview, then commit the updated `libmoon` pointer. Read the Docs builds the revision pinned on `main`.
