This page describes how to set up the UPSY models (UFEMISM and LADDIE) on your local machine (mac or linux).

- If you only want to compile and run the models, follow the [User](#user) section.
- If you also want to edit the code, continue with the [Developer](#developer) section.

## User

Here is a step-by-step guide to set up the UFEMISM and LADDIE models on your local machine (mac or linux) and do a test run.

**NOTE** we have no general guideline for HPC configurations. The same packages as below are required, though these are usually maintained by HPC support. To load or install required packages, look at the HPC manual or contact the HPC support.

### Install dependencies
1. Download & install [Homebrew](https://brew.sh/)
    This is a library manager that will help you to quickly and easily install all the external libraries that UPSY depends on.
    For me, the last few lines of output from the homebrew installer gave some additional instructions to follow, probably you’ll need to do the same (**NOTE**: copy what Homebrew suggests in your terminal, not the example here!):
2. Run these two commands in your terminal to add Homebrew to your PATH:
    `(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/username_XXX/.zprofile`
    `eval "$(/opt/homebrew/bin/brew shellenv)"`
3. Use Homebrew from the terminal to install the required external libraries:
    1. `brew install git`
        [Git](https://en.wikipedia.org/wiki/Git) is a version control system. When you write some new code, git stores the changes on a remote server (so you basically have a back-up with a long-term “undo” function). When multiple people work on the same code simultaneously, git helps them detect and resolve conflicts. Git also helps us manage the automated tests for UPSY.
    2. `brew install gcc`
        gcc stands for “GNU Compiler Collection”, the compiler that lets you compile and run your code
    3. `brew install open-mpi`
        OpenMPI is an implementation of the Message Passing Interface ([MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface)), which is what UPSY uses to be able to run on multiple cores in parallel.
    4. `brew install petsc`
        The Portable, Extensible Toolkit for Scientific Computation ([PETSc](https://en.wikipedia.org/wiki/Portable,_Extensible_Toolkit_for_Scientific_Computation), pronounced “Petsy”) is a library containing routines for solving matrix equations.
    5. `brew install netcdf`
        [NetCDF](https://en.wikipedia.org/wiki/NetCDF) is the binary file format used for in- and output files by most geoscientific models, including UPSY.
    6. `brew install netcdf-fortran`
        The Fortran interface for NetCDF has to be installed separately.
    7. `brew install cmake`
        [CMake](https://en.wikipedia.org/wiki/CMake) is a program that helps you compile large projects like UPSY, by automatically creating a Makefile for you.
    8. `brew install ninja`
        [Ninja](https://en.wikipedia.org/wiki/Ninja_(build_system)) is a small helper tool for CMake to quickly analyse the interdependencies of your source code files.
    9. `brew install ncview`
        ncview is a really useful tool for visually inspecting netcdf files. Note that it cannot handle mesh files, but it works just fine for the grid output!

### Get the code and compile the models
1. In your terminal, go to the directory where you want to install the models
2. `git clone https://github.com/UPSY-group/UPSY-models.git`
    Alternatively you can use the [Github Desktop Client](https://github.com/apps/desktop)
3. `cd UPSY-models`
    In the terminal, go to the main repository directory
4. `git submodule init`
    This is needed only once, to link to an external repository which contains useful data
5. `git submodule update --recursive --remote`
    Get the external data.
6. `csh compile_LADDIE.csh perf clean` or `csh compile_UFEMISM.csh perf clean`
   This should compile the required model. When integrating latest model changes, you can try replacing `clean` with `changed` for a faster compilation.

### Do a test run
#### LADDIE:
1. `mpirun -n 2 LADDIE_program src/LADDIE/validation/integrated_tests/Antarctica/test_coarse.cfg`
    This will perform a coarse pan-Antarctic simulation on 2 cores.
2. If succesful, it will show in the terminal where the output files are located. Take a look at them using `ncview`, or another NetCDF file viewer of your choice.

#### UFEMISM:
1. `mpirun -n 2 UFEMISM_program automated_testing/integrated_tests/realistic/Antarctica/initialisation/Ant_init_20kyr_invBMB_invfric_40km/config.cfg`
    This will perform a pan-Antarctic spinup with inverted basal mass balance
2. If succesful, it will show in the terminal where the output files are located. Take a look at them using `ncview`, or another NetCDF file viewer of your choice.

## Developer

This section describes the additional steps needed to set up your UPSY development environment. First install the dependencies as described in the [User](#user) section. The steps below include some development tools for coding; if you’d rather use your own, feel free to do so.

### Install development tools
1. Download & install [VS Code](https://code.visualstudio.com/)
    This will be your coding tool, allowing you to navigate through and edit the source code files.
2. Open VS Code, go to the Extensions tab, and install the Modern Fortran extension. Once it has finished, restart VS Code to make sure the extension is activated. This helps you to easily navigate through the source code (particularly the “Go to definition” option is a life-saver!).
3. Use Homebrew from the terminal to install some additional tools:
    1. `brew install fortls`
        fortls (for “Fortran language server”) is what VS Code needs to ‘read’ Fortran code so that it can do highlighting, ‘go to definition’, and all the nice coding support
    3. `brew install pre-commit`
        pre-commit is a little helper tool that automatically performs some user-defined tasks when you commit something to a git repo. For UPSY, it has been configured (using the file '.pre-commit-config.yaml' in the UPSY-models repo) to automatically update the submodules (currently, just UPSY-group/data, which contains datasets like BedMachine and ERA5, to be used as input files for UFEMISM and LADDIE).
    5.  `pre-commit install`
        Configure pre-commit for UPSY (be sure to call this from the `UPSY-models` directory)
4. Download & install the [GitHub Desktop Client](https://github.com/apps/desktop)
    This is a nice GUI for Git, allowing you to quickly see your uncommitted changes to the repository.
