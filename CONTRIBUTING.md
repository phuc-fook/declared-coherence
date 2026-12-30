# Contributing

Contributions should preserve the library's narrow scope: deterministic validation of explicitly supplied artifact-relation declarations. Feature proposals for crawling, configuration formats, policy, mutation, plugins, or repository services should begin as separate design discussions rather than implementation patches.

Use Python 3.11 or newer and keep the product runtime standard-library only. Run before submitting a change:

POSIX shell:

```sh
PYTHONPATH=src python -m unittest discover -s tests -v
python -m pip wheel . --no-deps --no-build-isolation --wheel-dir dist
```

PowerShell:

```powershell
$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
python -m pip wheel . --no-deps --no-build-isolation --wheel-dir dist
```

Tests should use neutral synthetic data. Avoid machine-specific timing assertions and preserve deterministic structured outputs.

## Advisory README link check

From a clean Git checkout with a separate virtual environment, run:

```sh
python -m pip install https://github.com/phuc-fook/conformrepo/archive/3572cab37e56be83b81139ec13fdbc0abf171b5a.zip
conformrepo check --config .github/readme-links.yaml
```

Only the root README supplies inline links. Targets must be discovered UTF-8
files with a Markdown or Python suffix or no suffix (including LICENSE).
The empty suffix also selects some dotfiles. Check exclusions and suffixes
before treating a missing target as a broken link. Anchors are not checked.

CI logs the report and summarizes the exit code. Exit 0 means clean, 1 means
findings, 2 indicates a configuration error and 3 indicates a tool failure.
This check is advisory and adds no dependency to the library.
