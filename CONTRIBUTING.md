# Contributing Guide

This tutorial repository is a great opportunity to start contributing to Xarray.

- Report bugs, request features or submit feedback as a [GitHub Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues). First check existing [issues](https://github.com/xarray-contrib/xarray-tutorial/issues) !

- Make fixes, add content or improvements using [GitHub Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), the sections below go over this process in more detail.

## Consider opening an issue before a pull request

Small, clear-cut fixes can go straight to a pull request:

- typos and grammar mistakes
- broken links
- code that errors or no longer matches current Xarray behavior

For anything larger, we recommend opening an [issue](https://github.com/xarray-contrib/xarray-tutorial/issues) first to discuss it with maintainers before you start writing. For example:

- new notebooks, pages or sections
- rewriting or restructuring existing content
- stylistic changes, such as rewording, reformatting or changing how examples are written
- changes to the build, CI or environment

Agreeing on the approach first can save you time and helps keep the tutorial consistent.

Keep each pull request small and focused on one change, and reference the related issue in its description (e.g. "Closes #123").

```{seealso}
The Project Pythia Foundations material on [GitHub](https://foundations.projectpythia.org/foundations/getting-started-github/) and GitHub workflows is a great place to start if you are new to this.
```

## Content Guidelines

Please note that examples submitted to this repository should follow these guidelines:

1. Run top-to-bottom without intervention from the user
1. Not require external data sources that may disappear over time (external data sources that are highly unlikely to disappear are fine). Small datasets for tutorial purposes can be added [here](https://github.com/pydata/xarray-data/) if necessary.
1. Not be resource intensive, and should run within 2GB of memory
1. Be clear and contain enough prose to explain the topic at hand
1. Be concise and limited to one or two topics, such that a reader can get through the example within a few minutes of reading
1. Be of general relevance to Xarray users, and so not too specific on a particular problem or use case.

Some practical notes on how the website is built:

- Only pages listed in the `toc` section of [`myst.yml`](https://github.com/xarray-contrib/xarray-tutorial/blob/main/myst.yml) are built, so add new pages there.
- If you move or rename a page, add a `/old-url -> /new-url` entry under `site.options.redirects` in `myst.yml` so old links keep working.
- Notebook outputs are stripped automatically when you commit (by the `nbstripout` pre-commit hook). Outputs on the website come from executing notebooks during the build. Keep the notebook's `python3` kernelspec: notebooks without one are not executed.

## Contribution process

### Fork this repository

We recommend first forking this repository and creating a local copy:

```
git clone https://github.com/YOURACCOUNT/xarray-tutorial.git
cd xarray-tutorial
git remote add upstream https://github.com/xarray-contrib/xarray-tutorial.git
```

### Create a Python environment

You'll need `pixi` or `conda` or `mamba`, which can be installed from https://github.com/conda-forge/miniforge

We also use [pre-commit hooks](https://pre-commit.com) to run styling and other checks before committing code.

#### Using pixi (recommended)

```
pixi install
pixi run pre-commit install
pixi shell  # exit
```

#### Using conda

```
mamba env create -f .binder/environment.yml -n xarray-tutorial
conda activate xarray-tutorial  # conda deactivate
pre-commit install
```

### Add content

Develop your new content on a branch. See the [Jupyter Book docs](https://jupyterbook.org) and the [MyST guide](https://mystmd.org/guide) for guides on adding `.md`, `.ipynb` and other content.

```
git checkout -b newcontent
git add .
git commit -m "added pages x,y and improved z"
```

### Preview your changes

Running Jupyter Book will execute notebooks and render HTML pages for the website. Be sure to fix any execution errors and preview the website in your web browser (run `pixi run watch` and open http://localhost:3000) to make sure everything looks good!

```
pixi run build
# Or "jupyter-book build --html --execute --strict"
```

Executed notebooks are cached, so only notebooks you changed re-execute on later builds. Other useful commands:

```
pixi run watch        # build and serve with live reload
pixi run precommit    # run all formatting and linting checks
pixi run checklinks   # check external links
pixi run clear-cache  # remove the built site
pixi run clear-execute-cache  # re-execute every notebook on the next build
pixi task list        # list all available tasks
```

### Open a pull request

```
git push
```

Follow the link reported in a terminal to open a pull request! Once opened, GitHub Actions will build the website and post a link to a preview of your changes.

## Instructions for environment management

[`pixi`](https://pixi.sh) can be used to create and update a multi-platform lockfile, so a reproducible set of package versions is installed across different operating systems.

Dependencies (with optional pins) are specified in the `pyproject.toml` file, and specific locked versions for all platforms are kept in `pixi.lock`.

Install environment from the lockfile

```
pixi install
pixi shell # activate environment, "exit" to deactivate
```

Add a new dependency (this updates both `pyproject.toml` and `pixi.lock`):

```
pixi add <package>
```

Upgrade all packages to latest versions:

```
pixi upgrade
```

### Render conda/mamba environment files

The conda environment file used by Binder and the conda instructions above is generated from the pixi workspace. Regenerate it after changing dependencies:

```
pixi workspace export conda-environment -p linux-64 .binder/environment.yml
pixi workspace export conda-explicit-spec -p linux-64 /tmp
```

## Using AI tools

If you use AI coding assistants, the repository's [`AGENTS.md`](https://github.com/xarray-contrib/xarray-tutorial/blob/main/AGENTS.md) gives them project-specific instructions. You are responsible for reviewing, running and understanding any content you submit.
