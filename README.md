# renovate-repro-pep440-replacement

Minimal reproduction for a `pep440` replacement bug in Renovate.

`requirements.txt` pins `docopt==0.6.2`, and `renovate.json` replaces it with `docopt-ng` at `0.6.3`.

## Current behavior

The `pep440` versioning returns the bare `newVersion` for replacements, so the new requirement becomes `docopt-ng0.6.3`. The replacement update fails with `update-failure`.

## Expected behavior

The requirement becomes `docopt-ng==0.6.3`.
