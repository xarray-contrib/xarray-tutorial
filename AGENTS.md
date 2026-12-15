# xarray-tutorial development setup

This repository is a [Jupyter Book](https://jupyterbook.org) website (https://tutorial.xarray.dev). Most content is Jupyter notebooks (`.ipynb`) plus some MyST Markdown pages. See `CONTRIBUTING.md` for the human-facing guide and the content guidelines every page must follow.

## Setup

The environment is managed with [pixi](https://pixi.sh) and defined in `pyproject.toml` (locked in `pixi.lock`). CI uses the same environment.

```bash
pixi install
```

## Build the website

```bash
pixi run build        # Executes notebooks and builds HTML; fails on warnings
pixi run watch        # Build and serve with live reload
pixi run checklinks   # Check external links
```

- Notebook execution is cached in `_build/.jupyter_cache`, so only changed notebooks re-execute. `pixi run list-cache` shows cached notebooks.
- To check a single notebook quickly, without building the whole book: `pixi run -- jupyter execute path/to/notebook.ipynb`
- Execution errors and warnings fail the build. Execution logs are written to `_build/html/reports/`.

## Linting

```bash
pixi run precommit   # All pre-commit hooks (black, ruff, codespell, prettier, nbstripout, ...)
pixi run zizmor      # GitHub Actions security linting
```

`nbstripout` removes notebook outputs on commit, so committed notebooks never contain outputs.

The git pre-commit hook needs `pre-commit` from the pixi environment. Activate it with `pixi shell` first, or for one-off commands (as agents should), commit with `pixi run -- git commit ...`.

In Markdown files, write each paragraph or list item on a single line; don't hard-wrap prose. Prettier enforces this (`proseWrap = "never"` in `.prettierrc.toml`). Put blank lines inside MyST `:::` fences so prettier doesn't join them onto one line.

## Content guidelines

- Typo, broken-link and erroring-code fixes can go directly to a PR. For new content, rewrites, and stylistic or build changes, opening an issue to discuss with maintainers first is recommended (see "Consider opening an issue before a pull request" in `CONTRIBUTING.md`). If a user asks you to prepare such a PR and no related issue exists, suggest opening one first.
- Keep diffs small and focused on one change. Don't reformat, reword or "clean up" unrelated content in the same PR.

- Follow the content guidelines in `CONTRIBUTING.md`: notebooks run top-to-bottom, use small and stable data sources, stay under 2GB of memory, and are concise.
- Pages are built only if they are listed in `_toc.yml`. Add new pages there.
- When moving or renaming a page, add an entry to `rediraffe_redirects` in `_config.yml` so old URLs keep working.
- Edit `.ipynb` files as JSON carefully and keep them valid; don't add outputs or execution counts.
- Link to API docs with intersphinx (e.g. `` {py:func}`xarray.open_dataset` ``) rather than hard-coded URLs where possible.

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
