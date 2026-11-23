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

## Test validation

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

## How to analyse failing tests

Ideally, the new code in our PR is flawless, and all the tests are green. In practice, this is rarely the case. When a test fails, it provides you with some useful pointers to help you figure out what's going wrong.

In this example test suite, the `ISMIP7_demo_small` test failed:

![A failing test suite](pictures/Fig_test_suite_fail_01.png)

Clicking on it will open the output log of that particular test:

![Output log of a single failing test](pictures/Fig_test_suite_fail_02.png)

The output of the `Check test result` step shows that, in the file `main_output_ANT_grid`, the variables `T_ocean` and `S_ocean` are different from the reference. We cannot see exactly how they differ; for that, we'd need the full output of the reference simulation, which is too large to keep stored in the repo. But for debugging purposes, it is usually enough to know that differences exist.

We can find some more detailed info in the output of the `Show checksum logfile diff` step:

![Output of the Show checksum logfile diff step](pictures/Fig_test_suite_fail_03.png)

A lot of routines in UPSY/UFEMISM contain calls to the `checksum` interface. This does a similar job to the checksum reduction in the reference files: it takes an array, reduces it to the three checksums, and writes those to the checksum logfile.

```fortran
call checksum( mesh%pai_V, ocean%T, 'ocean%T')
call checksum( mesh%pai_V, ocean%S, 'ocean%S')
```

The checksum logfile basically lists the history of all the variables in the model during a simulation, except that the actual values of those variables are reduced to checksums. By comparing the checksum logfile of the current model to that of the reference simulation, whe can see in which exact subroutine the current model started producing different results than the reference. In this case, we see that this happens in `run_ocean_model`, in its call from `initialise_model_region`. Without having opened any source code or output files, inspecting the test logs has therefore already pointed us to the exact subroutine where the problem first occurs.

## How to update the references

**-= DANGER ZONE =-**

While the compare-to-reference approach is great for detecting regressions, its lack of flexibility means that any functional change to the code, which will result in the model producing different output, will fail the tests. The only way to fix that is to then update the references. That can be done by running `automated_testing/update_references.csh`. This script runs all the automated tests on your machine, reduces the NetCDF output files to checksums, and puts them in the `reference_macos`/`reference_linux` folders. If you then commit the updated references, the CI workflow will simply compare the new model output to the new references, (presumably) find that they are once again identical, and your test suite will pass.

**Be very, *very* careful with this!**

Only update the references if you are absolutely certain that the new model output is correct. The test suite does not know about ice, or about any physics in general. It assumes the references are The Truth. Handle its simplicity with compassion.