# OVLAB OpenVLA support

Python library `ovlab-openvla-support==0.2.0`, shared by the independent OpenVLA,
OpenVLA-OFT and OpenVLA-QuIC plugins. It implements common observation/action
helpers, checkpoint handling and training primitives. It registers no providers
and does not select experiments. Model-specific runtime imports remain lazy.

## Dependency contract

The library depends on OVLAB core, policy SDK and remote-policy packages (>=0.2.0),
NumPy and PyYAML; see `pyproject.toml`. OVLAB supplies its SDKs in the generic
build context. Each model manifest explicitly declares this repository as an
`openvla-support` Git source at a full commit and includes it in `control_sources`
and image recipes. Python package version and source commit are separate
identities. No unpublished sibling directory or ambient Python installation is
required. Model runtime libraries are installed by each model's locked recipe.

## Development and consumption

```bash
python -m pip wheel --no-deps --no-build-isolation . -w dist
```

For integration, edit a local model project's source declaration to
`{"kind":"local","path":"/absolute/path/to/ovlab-openvla-support"}` and register
that model as a local project. Commit support changes first, then update model
source pins and finally the consuming OVLAB registry pins. Remote projects must
use Git dependencies or local paths contained inside their own repository.
Do not edit managed caches: register a local checkout instead.

Frozen controls include this declared source. Images install the library before
the selected model package. Runtime workers neither fetch Git nor install pip
packages. Generic framework ownership and developer guidance are in
[OVLAB](https://github.com/kon0327/ovlab).

## Continuous integration

The CPU contract workflow builds and installs this project's wheel in isolation,
checks its packaged assets and declared SDK controls against OVLAB commit
`7b12fa1cafd57a8ab35c2af87d3200260e4928c6`, and runs project tests when present.
It uses pinned CPU dependencies and never loads model weights or native/GPU
runtimes. Native image and GPU qualification are separate release gates.
Update the framework pin deliberately when qualifying a new SDK release; the
[developer workflow](https://github.com/kon0327/ovlab/blob/7b12fa1cafd57a8ab35c2af87d3200260e4928c6/docs/EXTENSION_DEVELOPMENT.md)
explains the boundaries. A CI-only commit does not automatically update OVLAB's
production source registry.
