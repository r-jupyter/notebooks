# notebooks

The notebooks of [r-jupyter's articles](https://r-jupyter.github.io/blog/), to run
in your browser, with nothing to install: R runs in
[JupyterLite](https://jupyterlite.readthedocs.io), with the
[xeus-r](https://github.com/jupyter-xeus/xeus-r) kernel.

| Notebook | Article |
| --- | --- |
| [xeus-r 1.0.0](https://r-jupyter.github.io/notebooks/1.0.0/lab/index.html?path=xeus-r.ipynb) | xeus-r 1.0.0: your cells run in R's own console |
| [Color palettes](https://r-jupyter.github.io/notebooks/1.0.0/lab/index.html?path=palettes.ipynb) | hera 1.0.0: extend Jupyter from R |

To try what is not released yet, see
[r-jupyter/preview](https://github.com/r-jupyter/preview).

## What is where

A folder for each release of xeus-r, such as `1.0.0/`, which the articles about
that release share:

- `files/`: the notebooks, without their outputs;
- `pixi.toml` and `pixi.lock`: the kernel and the packages, locked, so that the
  notebooks keep working as they did when the articles came out.

The `publish` workflow builds each folder with JupyterLite, on every pull request,
and publishes them from `main` at `https://r-jupyter.github.io/notebooks/<release>/`.

## Add a notebook

Put it in the `files/` of its release, and add it to the table above and to
`index.html`. If it needs another package, add it to `[feature.kernel.dependencies]`
in `pixi.toml`, from [emscripten-forge](https://prefix.dev/channels/emscripten-forge)
or conda-forge, and run `pixi lock` in the folder.

For a new release, copy the folder of the previous one, and change the versions.

## Build it

With [Pixi](https://pixi.sh), on Linux or an Apple silicon Mac:

```bash
pixi run --manifest-path 1.0.0/pixi.toml build "$PWD/_site/1.0.0"
python3 -m http.server --directory _site
```

Then open <http://localhost:8000/1.0.0/lab/index.html?path=palettes.ipynb>.
JupyterLite keeps the notebooks you change in your browser: to see a new version of
one, delete it from JupyterLite's file browser, and reload.
