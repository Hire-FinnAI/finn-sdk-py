# Releasing allgasnobrakes

PyPI distribution: `allgasnobrakes` (was `hirefinn` up to 0.5.3). Import names: `agnb` (new) and `finn` (kept). Publishing runs only from `.github/workflows/release.yml`
through PyPI Trusted Publishing (OIDC); there are no API tokens in this repo or its secrets.

## One-time setup (a person with the PyPI account does this)

1. Sign in to https://pypi.org (turn on 2FA) with the account that will own the project.
2. Account -> Publishing -> "Add a new pending publisher" -> GitHub:
   - PyPI project name: `allgasnobrakes`
   - Owner: `Hire-FinnAI`
   - Repository name: `finn-sdk-py`
   - Workflow name: `release.yml`
   - Environment name: `pypi`
   Not done yet for `allgasnobrakes` (`hirefinn` was set up 2026-11-06). A pending publisher does NOT reserve the name: anyone can still register `allgasnobrakes`
   until the first publish creates the project, so publish soon (or upload once by hand) to hold it.
3. GitHub -> repo Settings -> Environments -> `pypi`, deployments limited to tags `v*` (done 2026-11-06).
   Required reviewers are not available for a private repo on the current GitHub plan; until then, anyone
   who can publish a GitHub release can publish to PyPI. Add reviewers if the repo goes public or the plan allows.
4. Optional, for dry runs: the same on https://test.pypi.org (separate account) with environment `testpypi`,
   and create a `testpypi` environment on GitHub.

## Each release

1. On a branch, bump `finn/_version.py` and `version` in `pyproject.toml` (same value), merge to `main`.
2. Optional dry run: Actions -> release -> Run workflow, tick `testpypi`. Check
   `pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ allgasnobrakes`.
3. GitHub -> Releases -> Draft a new release, new tag `vX.Y.Z` on `main` (must equal the package version),
   publish it. The workflow tests, builds, runs `twine check`, then publishes through the `pypi` environment.
4. Check https://pypi.org/p/allgasnobrakes and `pip install allgasnobrakes`.

A version cannot be re-uploaded to PyPI; to fix a bad release, bump the version and release again
(you can yank the bad one on PyPI).

## Local check (no upload)

```sh
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]' build twine
.venv/bin/pytest
.venv/bin/python -m build && .venv/bin/twine check --strict dist/*
```

## Manual publish (while GitHub Actions is unavailable)

Run from a clean checkout of the release commit on `main`, with a PyPI API token you made for this project
(or an account-wide one for the first upload, which creates the project):

```bash
uv run --extra dev pytest -q
rm -rf dist && uv build
uvx twine check dist/*
uv publish --token "$PYPI_TOKEN"
```

Then tag the commit `vX.Y.Z` and push the tag.
