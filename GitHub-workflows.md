# GitHub Workflows

This page gives a brief overview of the four main [CI workflows](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) used in the [UPSY-models](https://github.com/UPSY-group/UPSY-models) repository.

## At a glance

| Workflow | File | Triggers | Content | Run time |
| --- | --- | --- | --- | --- |
| [UPSY test suite](https://github.com/UPSY-group/UPSY-models/actions/workflows/UPSY_test_suite.yml)  | `.github/workflows/UPSY_test_suite.yml` | PRs to `main` that touch `src/UPSY/**`; manual dispatch | compiling on different platforms, unit tests, component tests | ~20 minutes |
| [UFEMISM test suite](https://github.com/UPSY-group/UPSY-models/actions/workflows/UFE_test_suite.yml) | `.github/workflows/UFE_test_suite.yml` | PRs to `main` that touch `src/UFEMISM/**`; manual dispatch | compiling on different platforms, unit tests, small integrated tests | ~15 minutes |
| [LADDIE test suite](https://github.com/UPSY-group/UPSY-models/actions/workflows/LADDIE_test_suite.yml) | `.github/workflows/LADDIE_test_suite.yml` | PRs to `main` that touch `src/LADDIE/**`; manual dispatch | compiling, unit tests, small integrated tests | ~30 minutes |
| [UFEMISM weekly benchmarks](https://github.com/UPSY-group/UPSY-models/actions/workflows/UFE_weekly_benchmarks.yml) | `.github/workflows/UFE_weekly_benchmarks.yml` | Weekly cron schedule; manual dispatch | Full UFEMISM integrated tests, publishes analysis figures to [GitHub Pages](https://upsy-group.github.io/UPSY-models/) | ~1 hour |

## Workflow summaries

### UPSY_test_suite

The UPSY test suite verifies that the code compiles succesfully, and runs all the UPSY unit tests and  component tests (e.g. mesh creation, focussing, discretisation, and remapping). Unit tests are verified internally, while the component tests are verified against the reference files. Compiling and unit tests are run on both MacOS and Ubuntu, using both the `dev` and `perf` builds. Component tests are run using the `dev` build; the OS is chosen based on the most recently updated reference files.

### UFEMISM_test_suite

The UFEMISM test suite performs the same role for UFEMISM-specific changes. Currently, the set of UFEMISM-specific unit tests is quite small, and there are no component tests. Instead, this test suites runs a number of small integrated tests; usually the first 100 years of the full tests in the UFEMISM_weekly_benchmarks. The results are verified by comparing to the reference files.

### LADDIE_test_suite

The LADDIE test suite is currently not functional.

### UFEMISM_weekly_benchmarks

The UFEMISM weekly benchmarks run the full versions of the integrated tests from the UFEMISM test suite. These include several benchmark experiments for ice-sheet models (e.g. ISMIP-HOM, MISMIP, MISMIP+), and a complete Antarctic initialisation experiment (at a low resolution). The results are not verified automatically; instead, the results are plotted, and the resulting figures are published on the [GitHub Pages](https://upsy-group.github.io/UPSY-models/) for visual inspection.

## Info for developers

### Compare-to-reference approach

The UPSY_test_suite component tests and the UFEMISM_test_suite integrated tests are verified using a
compare-to-reference approach. These tests have been run locally first, using a manually validated
version of the source code. The resulting NetCDF files are stored as reference files; the CI workflow
simply compares the model output to the reference files, and fails if any differences exceeding the
specified tolerance are detected.

To keep the reference files small enough for the repository, they are reduced to `checksums`; positive,
non-zero scalars that are sensitive to small changes. Currently, these are sum(abs(d)), sum(d^2), and
max(abs(d)). The odds of multiple changes in d cancelling each other out in all three checksums are
negligible, so that they act as reliable regression guards (meaning any change in d will result in a change
in the checksums).

### Checksum logfiles

The Python script that compares the checksum-reduced NetCDF output files to the reference files, will
fail the workflow if any differences are detected that exceed the specified tolerance. However, this
only tells you that the output of the model has changed; not where the change occurred. To aid in the
debugging process, the reference files also contain the checksum logfiles of the tests. By inspecting
the output of the `Show checksum logfile diff` step in the failing test, you can get a much better idea
of where and when your code deviated from the reference.