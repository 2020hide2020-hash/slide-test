# Agent instructions

## Project overview

`slide-test` is a minimal GitHub repository used to validate cloud agent VM setup. The default branch (`main`) currently contains only `README.md` with the project title. There is no application source, package manifest, Docker configuration, or test suite in the tree yet.

## Cursor Cloud specific instructions

### Services

| Service | Required? | Notes |
|---------|-----------|--------|
| Application / API server | No | Nothing to start until application code is added |
| Database | No | Not used |
| Docker | No | Not configured in this repository |

### Standard commands

There are no `package.json`, `Makefile`, `pyproject.toml`, or similar entry points. Do not expect `npm run dev`, `pytest`, or `make test` to exist until the repository is expanded.

### Development workflow

- Clone and work on `main` (or feature branches as needed).
- Use the VM’s preinstalled **Node.js v22** and **Python 3.12** when adding new code; no repo-local toolchain version file exists yet.
- After adding dependencies, update this file with the real install, lint, test, and run commands.

### Git

Repository remote: `https://github.com/2020hide2020-hash/slide-test`. A normal `git fetch` / `git pull origin main` keeps the workspace current.

### Gotchas

- **Empty product surface**: Lint, test, build, and “run app” steps are N/A until source is committed. Environment health checks should focus on git sync and whichever stack you introduce.
- **No update-script dependencies**: The VM startup update script is a no-op (`true`) because this repo has no lockfiles or install steps.
