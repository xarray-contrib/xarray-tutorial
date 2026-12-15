# xarray-tutorial development setup

This repository is a [Jupyter Book 2](https://jupyterbook.org) website, built with [mystmd](https://mystmd.org) (https://tutorial.xarray.dev). Most content is Jupyter notebooks (`.ipynb`) plus some MyST Markdown pages. See `CONTRIBUTING.md` for the human-facing guide and the content guidelines every page must follow.

## Setup

The environment is managed with [pixi](https://pixi.sh) and defined in `pyproject.toml` (locked in `pixi.lock`). CI uses the same environment.

```bash
pixi install
```

## Build the website

```bash
pixi run build        # Executes notebooks and builds static HTML in _build/html; fails on errors
pixi run watch        # Serve at http://localhost:3000 with live reload
pixi run checklinks   # Check external links
```

- Notebook outputs are cached in `_build/execute`, keyed on the code, so only notebooks whose code changed re-execute. `pixi run clear-execute-cache` forces every notebook to re-execute.
- To check a single notebook quickly, without building the whole book: `pixi run -- jupyter execute path/to/notebook.ipynb`
- Execution errors fail the build (`--strict`). Notebooks execute in parallel, so two notebooks must not write the same file.

## Linting

```bash
pixi run precommit   # All pre-commit hooks (black, ruff, codespell, prettier, nbstripout, ...)
pixi run zizmor      # GitHub Actions security linting
```

`nbstripout` removes notebook outputs on commit, so committed notebooks never contain outputs. It keeps cell ids and `metadata.kernelspec`: mystmd uses cell ids as project-wide identifiers and only executes notebooks that declare a kernelspec, so new notebooks need the `python3` kernelspec.

The git pre-commit hook needs `pre-commit` from the pixi environment. Activate it with `pixi shell` first, or for one-off commands (as agents should), commit with `pixi run -- git commit ...`.

In Markdown files, write each paragraph or list item on a single line; don't hard-wrap prose. Prettier enforces this (`proseWrap = "never"` in `.prettierrc.toml`). Put blank lines inside MyST `:::` fences so prettier doesn't join them onto one line.

## Content guidelines

- Typo, broken-link and erroring-code fixes can go directly to a PR. For new content, rewrites, and stylistic or build changes, opening an issue to discuss with maintainers first is recommended (see "Consider opening an issue before a pull request" in `CONTRIBUTING.md`). If a user asks you to prepare such a PR and no related issue exists, suggest opening one first.
- Keep diffs small and focused on one change. Don't reformat, reword or "clean up" unrelated content in the same PR.

- Follow the content guidelines in `CONTRIBUTING.md`: notebooks run top-to-bottom, use small and stable data sources, stay under 2GB of memory, and are concise.
- Pages are built only if they are listed in the `toc` in `myst.yml`. Add new pages there.
- When moving or renaming a page, add a `/old-url -> /new-url` entry to `site.options.redirects` in `myst.yml` so old URLs keep working. URLs come from file names: numeric prefixes are dropped and underscores become hyphens (`fundamentals/02.1_indexing_Basic.ipynb` is served at `/fundamentals/indexing-basic`).
- Edit `.ipynb` files as JSON carefully and keep them valid; don't add outputs or execution counts.
- Link to API docs with cross-references (e.g. `[](xref:xarray#xarray.open_dataset)`; projects are listed under `project.references` in `myst.yml`) rather than hard-coded URLs where possible. Link to other pages with relative Markdown links to the file (e.g. `[](../fundamentals/01.1_io.ipynb)`). Sphinx roles such as `{py:func}` and `{doc}` are not supported.

## Code style in notebooks

- Put imports in the first code cell of a notebook, not scattered through later cells, unless introducing an import is the point of that section
- Group imports following PEP 8 conventions:
  1. Standard library imports
  2. Related third-party imports
  3. Local application/library specific imports
- Prefer clear, idiomatic xarray code over clever code: readers are learning

## Dependencies

- Add or change dependencies with `pixi add <package>`, which updates both `pyproject.toml` and `pixi.lock`. Commit both files.
- Don't edit `pixi.lock` by hand.

## CI

- PRs build the book and publish a preview via Surge.
- The external link check (`QualityControl` workflow) is flaky and set to `continue-on-error`. Don't fix unrelated broken links or explain these failures in PRs unless asked.
- GitHub Actions are pinned in `.github/workflows/actions.lock`. If you change a `uses:` line, regenerate the lockfile with `gh actions-lock`.

## GitHub Interaction Guidelines

- **NEVER impersonate the user on GitHub**, always sign off with something like "[This is <tool name> on behalf of Jane Doe]"
- Never create issues nor pull requests on the xarray-tutorial GitHub repository unless explicitly instructed
- Never post "update" messages, progress reports, or explanatory comments on GitHub issues/PRs unless specifically instructed
- Don't comment on an issue to ask to be assigned or to announce that you are working on it or will open a PR. Just open the PR and reference the issue in its description.
- When creating commits, always include a co-authorship trailer for the tool, e.g. `Co-authored-by: Claude <noreply@anthropic.com>`
