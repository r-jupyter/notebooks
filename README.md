# notebooks

The notebooks of [r-jupyter's articles](https://paon.science/blog/), to run
in your browser, with nothing to install: R runs in
[JupyterLite](https://jupyterlite.readthedocs.io), with the
[xeus-r](https://github.com/jupyter-xeus/xeus-r) kernel.

| Notebook | Release | R packages it needs |
| --- | --- | --- |
| [Color palettes](#color-palettes) | 1.0.0 | hera |
| [xeus-r 1.0.0](#xeus-r-100) | 1.0.0 | dplyr, ggplot2 |
| [Tables and HTML](#tables-and-html) | 1.0.0 | jupyter.display, dplyr |
| [Notifications from R](#notifications-from-r) | 1.0.0 | jupyter.notifications |
| [R in the status bar](#r-in-the-status-bar) | 1.0.0 | jupyter.statusbar |
| [R errors as panels](#r-errors-as-panels) | 1.0.0 | jupyter.errors, dplyr, ggplot2 |
| [Progress of R code](#progress-of-r-code) | 1.0.0 | jupyter.progress, jupyter.notifications, jupyter.statusbar, purrr, htmltools |
| [Links that run code](#links-that-run-code) | 1.0.0 | jupyter.run, cli |

Run the cells in order, with Shift+Enter, or all at once from JupyterLab's
*Run* menu. For *R errors as panels* and *Links that run code*, run them one at
a time: in JupyterLite, running them all stops at the first error.

## The notebooks

### Color palettes

Teach the notebook to show a color palette as its colors, with hera's
`mime_types()` and `mime_bundle()`. From the article *hera 1.0.0: extend Jupyter from R*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=palettes.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge palettes-demo
cd palettes-demo
pixi add xeus-r=1.0.0 jupyterlab
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/palettes.ipynb
pixi run jupyter lab palettes.ipynb
```

It needs hera, which comes with xeus-r.

### xeus-r 1.0.0

A first look at R in a notebook: vectors, lists, data frames, tibbles, plots with
base graphics and ggplot2, and errors with their traceback. From the article *xeus-r 1.0.0: your cells run in R's own console*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=xeus-r.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge xeus-r-demo
cd xeus-r-demo
pixi add xeus-r=1.0.0 jupyterlab r-dplyr r-ggplot2
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/xeus-r.ipynb
pixi run jupyter lab xeus-r.ipynb
```

It needs dplyr and ggplot2: `r-dplyr` and `r-ggplot2` on conda-forge.

### Tables and HTML

Data frames, tibbles and matrices as tables, HTML made with htmltools, and a
representation of your own, with jupyter.display. From the article *jupyter.display 0.1.0: your data frames as tables*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=tables.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge tables-demo
cd tables-demo
pixi add xeus-r=1.0.0 jupyterlab r-jupyter.display r-dplyr
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/tables.ipynb
pixi run jupyter lab tables.ipynb
```

It needs jupyter.display and dplyr: `r-jupyter.display` and `r-dplyr` on conda-forge.

### Notifications from R

What R code says while a cell runs, with JupyterLab's own notifications: news, progress,
and a question with buttons. From the article *Notifications from R:
jupyter.notifications and jupyterlab-r-notifications 0.1.0*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=notifications.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge notifications-demo
cd notifications-demo
pixi add xeus-r=1.0.0 jupyterlab jupyterlab-r-notifications r-jupyter.notifications
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/notifications.ipynb
pixi run jupyter lab notifications.ipynb
```

It needs jupyter.notifications, `r-jupyter.notifications` on conda-forge, and the
JupyterLab extension `jupyterlab-r-notifications`.

### R in the status bar

What R code is doing, in JupyterLab's status bar, while a cell runs: a text, a small
progress bar, and items that go when the function that made them ends. From the article *R
in the status bar: jupyter.statusbar and jupyterlab-r-statusbar 0.1.0*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=statusbar.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge statusbar-demo
cd statusbar-demo
pixi add xeus-r=1.0.0 jupyterlab jupyterlab-r-statusbar r-jupyter.statusbar
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/statusbar.ipynb
pixi run jupyter lab statusbar.ipynb
```

It needs jupyter.statusbar, `r-jupyter.statusbar` on conda-forge, and the JupyterLab
extension `jupyterlab-r-statusbar`.

### R errors as panels

Errors as panels in JupyterLab, with what caused them and the calls that led there,
and the last one again, with `last_error()`. From the articles *R errors as panels:
jupyterlab-r-errors and jupyter.errors 0.1.0* and *Errors, in order:
jupyterlab-r-errors 0.2.0*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=errors.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge errors-demo
cd errors-demo
pixi add xeus-r=1.0.0 jupyterlab jupyterlab-r-errors=0.2.0 r-jupyter.errors r-dplyr r-ggplot2
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/errors.ipynb
pixi run jupyter lab errors.ipynb
```

It needs jupyter.errors, dplyr and ggplot2, `r-jupyter.errors`, `r-dplyr` and
`r-ggplot2` on conda-forge, and the JupyterLab extension `jupyterlab-r-errors`.

### Progress of R code

How far R code got while it runs: on the cell, in a notification, in the status bar, or
your own way, with a handler that shows HTML. From the article *How far along? jupyter.progress and
jupyterlab-r-progress 0.1.0*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=progress.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge progress-demo
cd progress-demo
pixi add xeus-r=1.0.0 jupyterlab r-jupyter.progress jupyterlab-r-progress \
  r-jupyter.notifications jupyterlab-r-notifications \
  r-jupyter.statusbar jupyterlab-r-statusbar r-purrr r-htmltools
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/progress.ipynb
pixi run jupyter lab progress.ipynb
```

It needs jupyter.progress, jupyter.notifications and jupyter.statusbar, each with its
JupyterLab extension, and purrr and htmltools, all on conda-forge.

### Links that run code

The code that messages and errors say to run, as links: a click runs it in a new cell. And
your own links, with `run_link()`. From the article *Click to run: jupyter.run 0.1.0*.

**In your browser**: [open it in JupyterLite](https://paon.science/notebooks/1.0.0/lab/index.html?path=run.ipynb). The packages are
already there.

**On your computer**, with [Pixi](https://pixi.sh):

```bash
pixi init --channel conda-forge run-demo
cd run-demo
pixi add xeus-r=1.0.0 jupyterlab r-jupyter.run jupyterlab-r-run jupyterlab-r-errors r-cli
curl -LO https://raw.githubusercontent.com/r-jupyter/notebooks/main/1.0.0/files/run.ipynb
pixi run jupyter lab run.ipynb
```

It needs jupyter.run and its JupyterLab extension, `jupyterlab-r-run`, cli, and the
extension that shows errors as panels, `jupyterlab-r-errors` 0.2.0 or later, all on
conda-forge.

### Use another tool than Pixi

The packages are on conda-forge, so mamba or conda work too. For example:

```bash
mamba create -n xeus-r-demo -c conda-forge xeus-r=1.0.0 jupyterlab r-dplyr r-ggplot2 \
  r-jupyter.display r-jupyter.notifications jupyterlab-r-notifications \
  r-jupyter.statusbar jupyterlab-r-statusbar r-jupyter.errors jupyterlab-r-errors \
  r-jupyter.progress jupyterlab-r-progress r-purrr r-htmltools
mamba activate xeus-r-demo
jupyter lab
```

That environment runs all the notebooks above. If JupyterLab asks for a kernel,
choose **R (xr)**.

To try what is not released yet, see
[r-jupyter/preview](https://github.com/r-jupyter/preview).

## What is where

A folder for each release of xeus-r, such as `1.0.0/`, which the articles about
that release share:

- `files/`: the notebooks, without their outputs;
- `pixi.toml` and `pixi.lock`: the kernel and the packages, locked, so that the
  notebooks keep working as they did when the articles came out.

`.nblink/` is the environment of the latest release's notebooks on
[notebook.link](https://notebook.link), which opens this repository without a build:
`environment.yml`, the same packages as in that release's `pixi.toml`, and its lock
file. After a change, make the lock file again:

```bash
pixi exec --spec mambajs mambajs create-lock .nblink/environment.yml .nblink/nblink-lock.json
```

The `publish` workflow builds each folder with JupyterLite, on every pull request,
and publishes them from `main` at `https://paon.science/notebooks/<release>/`.

## Add a notebook

Put it in the `files/` of its release. Add it to the table above, with a section that
says how to run it and which packages it needs, to `index.html`, and to the
[demo notebooks](https://github.com/r-jupyter/r-jupyter.github.io/blob/main/demos.qmd)
of the website. If it needs another package, add it to `[feature.kernel.dependencies]`
in `pixi.toml`, from [emscripten-forge](https://prefix.dev/channels/emscripten-forge)
or conda-forge, and run `pixi lock` in the folder.

For a new release, copy the folder of the previous one, and change the versions.
Change them in `.nblink/environment.yml` too. notebook.link has one environment for the
repository: links to it name a commit, so that those of older releases keep working.

## Build it

With [Pixi](https://pixi.sh), on Linux or an Apple silicon Mac:

```bash
pixi run --manifest-path 1.0.0/pixi.toml build "$PWD/_site/1.0.0"
python3 -m http.server --directory _site
```

Then open <http://localhost:8000/1.0.0/lab/index.html?path=palettes.ipynb>.
JupyterLite keeps the notebooks you change in your browser: to see a new version of
one, delete it from JupyterLite's file browser, and reload.
