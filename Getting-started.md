If you're just interested in using UFEMISM or LADDIE, have a look here: [Getting started as a user](Getting-started-user)

Here is a nice step-by-step guide on how to set up your UPSY development environment on your local machine. This includes some development tools for coding; if you’d rather use your own, feel free to do so.

1. Download & install VS Code (https://code.visualstudio.com/)
    This will be your coding tool, allowing you to navigate through and edit the source code files.
2. Open VS Code, go to the Extensions tab, and install the Modern Fortran extension. Once it has finished, restart VS Code to make sure the extension is activated. This helps you to easily navigate through the source code (particularly the “Go to definition” option is a life-saver!).
3. Download & install Homebrew (https://brew.sh/)
    This is a library manager that will help you to quickly and easily install all the external libraries that UPSY depends on.
    For me, the last few lines of output from the homebrew installer gave some additional instructions to follow, probably you’ll need to do the same:
4. Run these two commands in your terminal to add Homebrew to your PATH:
    `(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/Beren017/.zprofile`
    `eval "$(/opt/homebrew/bin/brew shellenv)"`
5. Use Homebrew from the terminal to install the required external libraries:
    1. `brew install git`
        Git is a version control system. When you write some new code, git stores the changes on a remote server (so you basically have a back-up with a long-term “undo” function). When multiple people work on the same code simultaneously, git helps them detect and resolve conflicts. Git also helps us manage the automated tests for UPSY.
    2. `brew install fortls`
        fortls (for “Fortran language server”) is what VS Code needs to ‘read’ Fortran code so that it can do highlighting, ‘go to definition’, and all the nice coding support
    3. `brew install gcc`
        gcc stands for “GNU Compiler Collection”, the compiler that lets you compile and run your code
    4. `brew install open-mpi`
        [OpenMPI](https://theghub.org/wiki/OpenMPI) is an implementation of the Message Passing Interface (MPI), which is what UPSY uses to be able to run on multiple cores in parallel.
    5. `brew install petsc`
        The Portable, Extensible Toolkit for Scientific Computation (PETSc, pronounced “Petsy”) is a library containing routines for solving matrix equations.
    6. `brew install netcdf`
        [NetCDF](https://theghub.org/wiki/NetCDF) is the binary file format used for in- and output files by most geoscientific models, including UPSY.
    7. `brew install netcdf-fortran`
        The Fortran interface for [NetCDF](https://theghub.org/wiki/NetCDF) has to be installed separately.
    8. `brew install ncview`
        ncview is a really useful tool for visually inspecting netcdf files. Note that it cannot handle mesh files, but it works just fine for the grid output! 
    9. `brew install cmake`
        CMake is a program that helps you compile large projects like UPSY, by automatically creating a Makefile for you.
    10. `brew install ninja`
        Ninja is a small helper tool for CMake to quickly analyse the interdependencies of your source code files.
    11. `brew install pre-commit`
        pre-commit is a little helper tool that automatically performs some user-defined tasks when you commit something to a git repo. For UPSY, it has been configured (using the file '.pre-commit-config.yaml' in the UPSY-models repo) to automatically update the submodules (currently, just UPSY-group/data, which contains datasets like BedMachine and ERA5, to be used as input files for UFEMISM and LADDIE).
6) In your terminal, go to the UPSY-models directory, and run `pre-commit install` to configure pre-commit for UPSY.
7) Download & install the [GitHub](https://theghub.org/wiki/GitHub) Desktop Client (https://github.com/apps/desktop)
    This is a nice GUI for Git, allowing you to quickly see your uncommitted changes to the repository.
8) Create a fork of the UPSY-models repository on your own GitHub account. This will be the copy of the model that you can edit, and from which you can submit pull requests to the main repo.
9) Use the [GitHub](https://theghub.org/wiki/GitHub) Desktop Client to clone your fork of UPSY-models on your local machine.