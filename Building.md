# Building IBAMR

These instructions describe building and installing IBAMR and its required third-party libraries on a Linux system.  Minimal modifications should be required for similar operating systems.

**Assumptions:**
- All of the third-party libraries are to be installed in `$HOME/sfw/linux` except for PETSc, SAMRAI, and IBAMR.  These libraries will be installed in `$HOME/sfw/petsc`, `$HOME/sfw/samrai`, and `$HOME/sfw/ibamr`, respectively.  Minor modifications are required to install the libraries in different locations.
- You are using `bash` for your shell.  Minor changes will be required for other shells such as `csh` or `tcsh` (e.g., replacing commands of the form `export NAME=value` with `setenv NAME value`).

**NOTE:** IBAMR `configure` detects the presence of required third-party libraries provided by PETSc.  Currently, these include HDF5 and *hypre*.  IBAMR `configure` also attempts to use the BLAS and LAPACK libraries used by PETSc.  When running IBAMR `configure`, users are not required to specify configuration flags for libraries provided by PETSc.

***

## General notes

- Many of the required libraries may already be available on your system, or could be installed using a package manager. It is generally possible to use system installations of serial libraries used by IBAMR (Boost, Eigen, HDF5, Silo, and muParser) when such installations are available.
- It is also possible to use system MPI installations when available.
- A Fortran compiler (e.g., `gfortran`) is required to build IBAMR.
- Use the **same** C, C++, and Fortran compilers to build **all** of the required libraries.
- Third-party libraries that require MPI (PETSc, *hypre*, `libMesh`, and SAMRAI), as well as IBAMR, **must** use the **same** MPI implementation.
- SAMRAI **must** be patched to work properly with IBAMR.  See instructions below.
- SAMRAI **must** be configured with the flag `--enable-implicit-template-instantiation`.
- Debugging builds should be used when developing new models or code. Use optimized builds of PETSc, SAMRAI, and IBAMR only for production runs (i.e., after all model or method development work has been completed).

***

## Third-party libraries

### [Boost](http://www.boost.org)

**NOTE:** A minimal subset of Boost 1.53 is bundled with IBAMR and is built automatically by IBAMR `configure`. It is also possible to use an external installation of Boost with IBAMR.

### [Eigen](http://eigen.tuxfamily.org)

**NOTE:** Eigen 3.2.1 is bundled with IBAMR and is built automatically by IBAMR `configure`. It is also possible to use an external installation of Eigen with IBAMR.

### [HDF5](http://www.hdfgroup.org/HDF5)

We recommend using the latest available version of HDF5 (currently 1.8.12), but any version of HDF5 1.6 or 1.8 is likely to work with IBAMR.

    tar xvfz hdf5-1.8.12.tar.gz
    cd hdf5-1.8.12
    ./configure \
      CC=gcc \
      CXX=g++ \
      FC=gfortran \
      F77=gfortran \
      --enable-production \
      --disable-debug \
      --prefix=$HOME/sfw/linux/hdf5/1.8.12
    make
    make check
    make install

### [Silo](https://wci.llnl.gov/simulation/computer-codes/silo)

We recommend using the latest available version of Silo (currently 4.9.1), but earlier versions of Silo are also likely to work with IBAMR.

    tar xvfz silo-4.9.1.tar.gz
    cd silo-4.9.1
    ./configure \
      CC=gcc \
      CXX=g++ \
      FC=gfortran \
      F77=gfortran \
      --prefix=$HOME/sfw/linux/silo/4.9.1 \
      --disable-silex
    make
    make install

If you do not have the GNU readline library installed, you may need `--without-readline`.

### [muParser](http://muparser.beltoforion.de)

**NOTE:** A patched version of muParser 2.2.3 is bundled with IBAMR and installed automatically by IBAMR `configure`. It is also possible to use an external installation of muParser with IBAMR.

### [OpenMPI](http://www.open-mpi.org)

IBAMR requires that MPI be available but does not require the use of a specific MPI library. We recommend using the most recent stable version of OpenMPI.

    tar xvfj openmpi-1.8.1.tar.bz2
    cd openmpi-1.8.1
    ./configure \
      CC=gcc \
      CXX=g++ \
      FC=gfortran \
      F77=gfortran \
      --prefix=$HOME/sfw/linux/openmpi/1.8.1 \
      --disable-mpi-cxx-seek \
      --disable-heterogeneous \
      --enable-orterun-prefix-by-default
    make
    make check
    make install

**NOTE:** It is also possible to have PETSc automatically download and install MPICH or OpenMPI.  If you do so, the MPI compiler wrappers will be installed in `$PETSC_DIR/$PETSC_ARCH/bin`.

**NOTE:** You may wish to add the lines:

    # OpenMPI settings
    export PATH=$HOME/sfw/linux/openmpi/1.8.1/bin:$PATH
    export MANPATH=$HOME/sfw/linux/openmpi/1.8.1/share/man:$MANPATH</code>

to your `~/.profile` file.

### [PETSc](http://www.mcs.anl.gov/petsc/petsc-as)

IBAMR requires the use of specific versions of PETSc. At this time, IBAMR requires the use of PETSc 3.3 or 3.4 (any patch levels). We recommend using the latest version of PETSc that is compatible with IBAMR (presently version 3.4.4).

First, unpack PETSc:

    cd $HOME/sfw
    mkdir petsc
    cd petsc
    tar xvfz petsc-3.4.4.tar.gz
    mv petsc-3.4.4 3.4.4
    cd 3.4.4

Next, configure and compile a debugging build of PETSc:

    export PETSC_DIR=$PWD
    export PETSC_ARCH=linux-dbg
    ./config/configure.py \
      --CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      --CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
      --FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
      --LDFLAGS="-L$HOME/sfw/linux/openmpi/1.8.1/lib -Wl,-rpath,$HOME/sfw/linux/openmpi/1.8.1/lib" \
      --with-default-arch=0 \
      --PETSC_ARCH=$PETSC_ARCH \
      --with-debugging=1 \
      --with-c++-support \
      --with-hypre=1 \
      --download-hypre=1
    make
    make test

Finally, configure and compile an optimized build of PETSc:

    export PETSC_DIR=$PWD
    export PETSC_ARCH=linux-opt
    ./config/configure.py \
      --CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      --CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
      --FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
      --COPTFLAGS="-O3" \
      --CXXOPTFLAGS="-O3" \
      --FOPTFLAGS="-O3" \
      --LDFLAGS="-L$HOME/sfw/linux/openmpi/1.8.1/lib -Wl,-rpath,$HOME/sfw/linux/openmpi/1.8.1/lib" \
      --with-default-arch=0 \
      --PETSC_ARCH=$PETSC_ARCH \
      --with-debugging=0 \
      --with-c++-support \
      --with-hypre=1 \
      --download-hypre=1 \
      --with-x=0
    make
    make test

**NOTE:** You may wish to add the lines:

    # PETSc settings
    export PETSC_DIR=$HOME/sfw/petsc/3.8.1
    export PETSC_ARCH=linux-opt

to your `~/.profile` file.

### [SAMRAI](https://computation-rnd.llnl.gov/SAMRAI)

IBAMR requires a specific version of SAMRAI. At this time, IBAMR requires the use of SAMRAI 2.4.4.

First, unpack SAMRAI:

    cd $HOME/sfw
    mkdir samrai
    cd samrai
    mkdir 2.4.4
    cd 2.4.4
    tar xvfz SAMRAI-v2.4.4.tar.gz

Next, patch SAMRAI using the patch file [SAMRAI-v2.4.4-patch-121212.gz](https://github.com/IBAMR/IBAMR/releases/download/v0.1-rc1/SAMRAI-v2.4.4-patch-121212.gz):

    cd SAMRAI
    ./source/scripts/includes --link
    gunzip -c /path/to/SAMRAI-v2.4.4-patch-121212.gz | patch -p2

Next, configure and compile a debugging build of SAMRAI:

    cd $HOME/sfw/samrai/2.4.4
    mkdir objs-dbg
    cd objs-dbg
    ../SAMRAI/configure \
      --prefix=$HOME/sfw/samrai/2.4.4/linux-dbg \
      --with-CC=gcc \
      --with-CXX=g++ \
      --with-F77=gfortran \
      --with-MPICC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
      --without-hypre \
      --with-silo=$HOME/sfw/linux/silo/4.9.1 \
      --without-blaslapack \
      --without-cubes \
      --without-eleven \
      --without-kinsol \
      --without-petsc \
      --without-sundials \
      --without-x \
      --with-doxygen \
      --with-dot \
      --enable-debug \
      --disable-opt \
      --enable-implicit-template-instantiation \
      --disable-deprecated
    make
    make install

Finally, configure and compile an optimized build of SAMRAI:

    ../SAMRAI/configure \
      CFLAGS="-O3" \
      CXXFLAGS="-O3" \
      FFLAGS="-O3" \
      --prefix=$HOME/sfw/samrai/2.4.4/linux-opt \
      --with-CC=gcc \
      --with-CXX=g++ \
      --with-F77=gfortran \
      --with-MPICC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
      --without-hypre \
      --with-silo=$HOME/sfw/linux/silo/4.9.1 \
      --without-blaslapack \
      --without-cubes \
      --without-eleven \
      --without-kinsol \
      --without-petsc \
      --without-sundials \
      --without-x \
      --with-doxygen \
      --with-dot \
      --disable-debug \
      --enable-opt \
      --enable-implicit-template-instantiation \
      --disable-deprecated
    make
    make install

***

## IBAMR

First, download the IBAMR code:

    cd $HOME/sfw
    mkdir ibamr
    cd ibamr
    git clone https://github.com/IBAMR/IBAMR.git

Next, configure and compile a debugging build of IBAMR:

    cd $HOME/sfw/ibamr
    mkdir ibamr-objs-dbg
    cd ibamr-objs-dbg
    export PETSC_ARCH=linux-dbg
    export PETSC_DIR=$HOME/sfw/petsc/3.4.4
    ../IBAMR/configure \
      CFLAGS="-g -O1 -Wall" \
      CXXFLAGS="-g -O1 -Wall" \
      FCFLAGS="-g -O1 -Wall" \
      CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
      FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
      CPPFLAGS="-DOMPI_SKIP_MPICXX" \
      --with-samrai=$HOME/sfw/samrai/2.4.4/linux-dbg \
      --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
      --with-silo=$HOME/sfw/linux/silo/4.9.1
    make
    make check

You may now compile and run the IBAMR examples, e.g.,

    cd $HOME/sfw/ibamr/ibamr-objs-dbg/examples/IB/explicit/ex1
    make examples
    ./main2d input2d

Next, configure and compile an optimized build of IBAMR:

    cd $HOME/sfw/ibamr
    mkdir ibamr-objs-opt
    cd ibamr-objs-opt
    export PETSC_ARCH=linux-opt
    export PETSC_DIR=$HOME/sfw/petsc/3.4.4
    ../IBAMR/configure \
      CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
      CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
      FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
      CFLAGS="-O3 -Wall" \
      CXXFLAGS="-O3 -Wall" \
      FCFLAGS="-O3 -Wall" \
      CPPFLAGS="-DOMPI_SKIP_MPICXX" \
      --with-samrai=$HOME/sfw/samrai/2.4.4/linux-opt \
      --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
      --with-silo=$HOME/sfw/linux/silo/4.9.1
    make
    make check

You may now compile and run the IBAMR examples with compiler optimizations enabled, e.g.,

    cd $HOME/sfw/ibamr/ibamr-objs-opt/examples/IB/explicit/ex1
    make examples
    ./main2d input2d

***

## Getting help

If you experience difficulties building IBAMR, please contact the [IBAMR Users](http://groups.google.com/group/ibamr-users) or [IBAMR Developers](http://groups.google.com/group/ibamr-dev) Google Groups for further assistance.  If you experience difficulties building any of the required third-party libraries, please attempt to contact the maintainers of those libraries, or request help through the IBAMR Users or IBAMR Developers Google Groups.