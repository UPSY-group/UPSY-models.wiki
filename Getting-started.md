Here is a nice step-by-step guide on how to set up your UFEMISM development environment on your local machine. This includes some development tools for coding; if you’d rather use your own, feel free to do so.

1. Download & install VS Code (https://code.visualstudio.com/)
    This will be your coding tool, allowing you to navigate through and edit the source code files.
2. Open VS Code, go to the Extensions tab, and install the Modern Fortran extension. Once it has finished, restart VS Code to make sure the extension is activated. This helps you to easily navigate through the source code (particularly the “Go to definition” option is a life-saver!).
3. Download & install Homebrew (https://brew.sh/)
    This is a library manager that will help you to quickly and easily install all the external libraries that UFEMISM depends on.
    For me, the last few lines of output from the homebrew installer gave some additional instructions to follow, probably you’ll need to do the same:
4. Run these two commands in your terminal to add Homebrew to your PATH:
    `(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/Beren017/.zprofile`
    `eval "$(/opt/homebrew/bin/brew shellenv)"`
5. Use Homebrew from the terminal to install the required external libraries:
        a) `brew install git`
        Git is a version control system. When you write some new code, git stores the changes on a remote server (so you basically have a back-up with a long-term “undo” function). When multiple people work on the same code simultaneously, git helps them detect and resolve conflicts. Git also helps us manage the automated tests for UFEMISM.
        b) `brew install fortls`
        fortls (for “Fortran language server”) is what VS Code needs to ‘read’ Fortran code so that it can do highlighting, ‘go to definition’, and all the nice coding support
        c) `brew install gcc`
        gcc stands for “GNU Compiler Collection”, the compiler that lets you compile and run your code
        d) `brew install open-mpi`
        [OpenMPI](https://theghub.org/wiki/OpenMPI) is an implementation of the Message Passing Interface (MPI), which is what UFEMISM uses to be able to run on multiple cores in parallel.
        e) `brew install petsc`
        The Portable, Extensible Toolkit for Scientific Computation (PETSc, pronounced “Petsy”) is a library containing routines for solving matrix equations. Especially when running at high resolutions, up to 90% of UFEMISM’s computation time is eaten up by this module, in order to solve the momentum balance.
        f) `brew install netcdf`
        [NetCDF](https://theghub.org/wiki/NetCDF) is the binary file format used for in- and output files by most geoscientific models, including UFEMISM.
        g) `brew install netcdf-fortran`
        The Fortran interface for [NetCDF](https://theghub.org/wiki/NetCDF) has to be installed separately.
        h) `brew install ncview`
        ncview is a really useful tool for visually inspecting netcdf files. Note that it cannot handle mesh files, but it works just fine for the grid output! 
        i) `brew install cmake`
        CMake is a program that helps you compile large projects like UFEMISM, by automatically creating a Makefile for you.
        j) `brew install ninja`
        Ninja is a small helper tool for CMake to quickly analyse the interdependencies of your source code files.
6) Download & install the [GitHub](https://theghub.org/wiki/GitHub) Desktop Client (https://github.com/apps/desktop)
    This is a nice GUI for Git, allowing you to quickly see your uncommitted changes to the repository.
    Use the [GitHub](https://theghub.org/wiki/GitHub) Desktop Client to clone the UFEMISM git repository