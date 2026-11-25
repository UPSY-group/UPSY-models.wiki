This page describes how to set up the UPSY models (UFEMISM and LADDIE) on your local machine (mac or linux).

- If you only want to compile and run the models, follow the [User](#user) section.
- If you also want to edit the code, continue with the [Developer](#developer) section.

## User

Here is a step-by-step guide to set up the UFEMISM and LADDIE models on your local machine (mac or linux) and do a test run.

**NOTE** we have no general guideline for HPC configurations. The same packages as listed below are required, though these are usually maintained by HPC support. To load or install required packages, look at the HPC manual or contact the HPC support. If no conda environment is active, the compile scripts assume that the required packages are provided by the HPC software stack.

### Install prerequisites
1. Install [Git](https://en.wikipedia.org/wiki/Git)
    Git is a version control system. When you write some new code, git stores the changes on a remote server (so you basically have a back-up with a long-term “undo” function). When multiple people work on the same code simultaneously, git helps them detect and resolve conflicts. Git also helps us manage the automated tests for UPSY.
    On mac, run `xcode-select --install` (this also installs the Apple command line tools needed for compiling). On linux, use your system's package manager (e.g. `sudo apt-get install git`).
2. Only on linux: install csh, which is needed to run the compile scripts (e.g. `sudo apt-get install csh`). On mac this is already installed.
3. Download & install [Miniforge](https://conda-forge.org/download/)
    This provides conda, a package manager that will install all the external libraries that UPSY depends on. Open a new terminal after the installation has finished, so that the `conda` command is available.

### Get the code
1. In your terminal, go to the directory where you want to install the models
2. `git clone https://github.com/UPSY-group/UPSY-models.git`
    Alternatively you can use the [Github Desktop Client](https://github.com/apps/desktop)
3. `cd UPSY-models`
    In the terminal, go to the main repository directory
4. `git submodule init`
    This is needed only once, to link to an external repository which contains useful data
5. `git submodule update --recursive --remote`
    Get the external data.

### Set up the conda environment
1. From the UPSY-models directory, run `conda env create -f environment.yml`
    This creates a conda environment called `upsy`, which contains everything you need to compile and run the models. This is needed only once. If `environment.yml` changes later on, run `conda env update -f environment.yml` to update your environment. The most important packages are:
    - gfortran: the GNU Fortran compiler, which lets you compile the code
    - OpenMPI: an implementation of the Message Passing Interface ([MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface)), which is what UPSY uses to be able to run on multiple cores in parallel.
    - PETSc: the Portable, Extensible Toolkit for Scientific Computation ([PETSc](https://en.wikipedia.org/wiki/Portable,_Extensible_Toolkit_for_Scientific_Computation), pronounced “Petsy”) is a library containing routines for solving matrix equations.
    - NetCDF and its Fortran interface: [NetCDF](https://en.wikipedia.org/wiki/NetCDF) is the binary file format used for in- and output files by most geoscientific models, including UPSY.
    - CMake: [CMake](https://en.wikipedia.org/wiki/CMake) is a program that helps you compile large projects like UPSY, by automatically creating the build files for you.
    - Ninja: [Ninja](https://en.wikipedia.org/wiki/Ninja_(build_system)) is a small helper tool for CMake to quickly analyse the interdependencies of your source code files.
    - ncview: a really useful tool for visually inspecting netcdf files. Note that it cannot handle mesh files, but it works just fine for the grid output!
2. `conda activate upsy`
    Do this in every new terminal, before compiling or running the models. If a different conda environment (e.g. `base`) is active, compiling will fail.

### Compile the models
1. From the UPSY-models directory, with the `upsy` environment active, run `csh compile_LADDIE.csh perf clean` or `csh compile_UFEMISM.csh perf clean`
   This should compile the required model. When integrating latest model changes, you can try replacing `clean` with `changed` for a faster compilation.

### Do a test run
#### LADDIE:
1. `mpirun -n 2 LADDIE_program src/LADDIE/validation/integrated_tests/Antarctica/test_coarse.cfg`
    This will perform a coarse pan-Antarctic simulation on 2 cores.
2. If succesful, it will show in the terminal where the output files are located. Take a look at them using `ncview`, or another NetCDF file viewer of your choice.

#### UFEMISM:
1. `mpirun -n 2 UFEMISM_program automated_testing/UFEMISM/integrated_test_Ant_init_small_01/config.cfg`
    This will run the first few years of a coarse pan-Antarctic spinup simulation.
2. If succesful, it will show in the terminal where the output files are located. Take a look at them using `ncview`, or another NetCDF file viewer of your choice.

### Install the Python tools (optional)
The UPSY-models repository includes some Python tools to plot model output on its native mesh.
1. From the UPSY-models directory, with the `upsy` environment active, run `python -m pip install -e . --no-deps --no-build-isolation`
    This installs the `upsy` Python package in your conda environment. The Python packages it needs for plotting are already part of the environment, so they do not need to be installed separately.
2. Try out the tools on the output of your test run (replace `rundir` by the path to your output directory):
    - `upsy-diagnose-run rundir`
    - `upsy-plot-2dfigure rundir`
    - `upsy-plot-3dfigure rundir`

    For additional help, try `upsy-plot-2dfigure -h`. You can also load the package in your own Python scripts with `import upsy`.

## Developer

This section describes the additional steps needed to set up your UPSY development environment. First install the prerequisites, get the code, and set up the conda environment as described in the [User](#user) section. The steps below include some development tools for coding; if you’d rather use your own, feel free to do so.

### Install development tools
1. Download & install [VS Code](https://code.visualstudio.com/)
    This will be your coding tool, allowing you to navigate through and edit the source code files.
2. Open VS Code, go to the Extensions tab, and install the Modern Fortran extension. Once it has finished, restart VS Code to make sure the extension is activated. This helps you to easily navigate through the source code (particularly the “Go to definition” option is a life-saver!).
3. With the `upsy` environment active (`conda activate upsy`), use conda to install some additional tools:
    1. `conda install -c conda-forge fortls`
        fortls (for “Fortran language server”) is what VS Code needs to ‘read’ Fortran code so that it can do highlighting, ‘go to definition’, and all the nice coding support. Since it is installed in the conda environment, VS Code might not find it by itself; if so, run `which fortls` in your terminal, and enter the result in the VS Code setting `fortran.fortls.path`.
    2. `conda install -c conda-forge pre-commit`
        pre-commit is a little helper tool that automatically performs some user-defined tasks when you commit something to a git repo. For UPSY, it has been configured (using the file '.pre-commit-config.yaml' in the UPSY-models repo) to automatically update the submodules (currently, just UPSY-group/data, which contains datasets like BedMachine and ERA5, to be used as input files for UFEMISM and LADDIE).
    3. `pre-commit install`
        Configure pre-commit for UPSY (be sure to call this from the `UPSY-models` directory)
4. Download & install the [GitHub Desktop Client](https://github.com/apps/desktop)
    This is a nice GUI for Git, allowing you to quickly see your uncommitted changes to the repository.
