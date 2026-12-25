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

Edit the [manual in the library repository](https://github.com/xzhang2523-c/libmoon/tree/main/readthedocs). The [sync workflow](.github/workflows/sync-manual.yml) checks the library's default branch at minute 17 of every hour. To request a check immediately, run **Sync LibMOON manual** from the Actions tab on `main`.

The preview job builds the candidate in a read-only environment and checks its HTML. A separate job advances just the submodule pointer if both repositories still match the checked revisions. Read the Docs then publishes from this pinned revision. A failed preview leaves the published pointer unchanged.
