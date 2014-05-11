# Instructions on building IBAMR on a system running Linux or OS X.

# Building IBAMR on a System Running Linux or OS X

## General notes

- You must have a Fortran compiler installed in order to build IBAMR; one option is to install and use `gfortran`.
- Whatever set of compilers you choose, it is **very important** to use consistent choices of C++ and Fortran compilers.
- It is also **very important** to use consistent MPI C/C++ compilers when building PETSc, <i>hypre</i>, SAMRAI, and IBAMR.
- The following instructions assume that all of the third-party libraries are to be installed in `$HOME/sfw/linux` except for PETSc, SAMRAI, and IBAMR, which will be installed in `$HOME/sfw/petsc`, `$HOME/sfw/samrai`, and `$HOME/sfw/ibamr`, respectively.
- The following instructions assume that you are using `bash` as your shell; minor changes will be required for other shells such as `csh` or `tcsh`.  Specifically, replace commands of the `export NAME=value` with `setenv NAME value`.

## Third-party libraries

### Boost

**NOTE:** A minimal subset of Boost 1.53 is bundled with IBAMR and is built automatically by IBAMR `configure`. It is also possible to use an external installation of Boost with IBAMR.

### Eigen

**NOTE:** Eigen 3.2.1 is bundled with IBAMR and is built automatically by IBAMR `configure`. It is also possible to use an external installation of Eigen with IBAMR.

### HDF5

We recommend using the latest available version of HDF5 (currently 1.8.12), but any version of HDF5 1.6 or 1.8 is likely to work with IBAMR.

<code language="sh">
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
make install</code>

### Silo

We recommend using the latest available version of Silo (currently 4.9.1), but earlier versions of Silo are also likely to work with IBAMR.

<code language="sh">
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
make install</code>

### muParser

**NOTE:** A patched version of muParser 2.2.3 is bundled with IBAMR and installed automatically by IBAMR `configure`. It is also possible to use an external installation of muParser with IBAMR.

### OpenMPI

IBAMR requires that MPI be available but does not require the use of a specific MPI library. We recommend using the most recent stable version of OpenMPI.

<code language="sh">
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
make install</code>

**NOTE:** It is also possible to have PETSc automatically download and install MPICH or OpenMPI.  If you do so, the MPI compiler wrappers will be installed in `$PETSC_DIR/$PETSC_ARCH/bin`.

**NOTE:** You may wish to add the lines:

<code language="sh">
# OpenMPI settings
export PATH=$HOME/sfw/linux/openmpi/1.8.1/bin:$PATH
export MANPATH=$HOME/sfw/linux/openmpi/1.8.1/share/man:$MANPATH</code>

to your `~/.profile` file.

### PETSc

IBAMR requires the use of specific versions of PETSc. At this time, IBAMR requires the use of PETSc 3.3 or 3.4 (any patch levels).

First, unpack PETSc:

<code language="sh">
cd $HOME/sfw
mkdir petsc
cd petsc
tar xvfz petsc-3.4.4.tar.gz
mv petsc-3.4.4 3.4.4
cd 3.4.4</code>

Next, configure and compile a debugging build of PETSc:

<code language="sh">
export PETSC_DIR=$PWD
export PETSC_ARCH=linux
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
make test</code>

Finally, configure and compile an optimized build of PETSc:

<code language="sh">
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
make test</code>

**NOTE:** You may wish to add the lines:

<code language="sh">
# PETSc settings
export PETSC_DIR=$HOME/sfw/petsc/3.8.1
export PETSC_ARCH=linux-opt</code>

to your `~/.profile` file.

### SAMRAI

IBAMR requires a specific version of SAMRAI. At this time, IBAMR requires the use of SAMRAI 2.4.4.

First, unpack SAMRAI:

<code language="sh">
cd $HOME/sfw
mkdir samrai
cd samrai
mkdir 2.4.4
cd 2.4.4
tar xvfz SAMRAI-v2.4.4.tar.gz</code>

Next, patch SAMRAI using the patch file [SAMRAI-v2.4.4-patch-121212.gz](http://ibamr.googlecode.com/files/SAMRAI-v2.4.4-patch-121212.gz):

<code language="sh">
cd SAMRAI
./source/scripts/includes --link
gunzip -c /path/to/SAMRAI-v2.4.4-patch-121212.gz | patch -p2</code>

Next, configure and compile a debugging build of SAMRAI:

<code language="sh">
cd $HOME/sfw/samrai/2.4.4
mkdir objs-debug
cd objs-debug
export PETSC_ARCH=linux
../SAMRAI/configure \
  --prefix=$HOME/sfw/samrai/2.4.4/linux-g++-debug \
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
make install</code>

Finally, configure and compile an optimized build of SAMRAI:

<code language="sh">
export PETSC_ARCH=linux-opt
../SAMRAI/configure \
  CFLAGS="-O3" \
  CXXFLAGS="-O3" \
  FFLAGS="-O3" \
  --prefix=$HOME/sfw/samrai/2.4.4/linux-g++-opt \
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
make install</code>

## IBAMR

First, download the IBAMR code:

<code language="sh">
cd $HOME/sfw
mkdir ibamr
cd ibamr
svn co https://ibamr.googlecode.com/svn/trunk IBAMR</code>

(Notice that, in addition to the trunk, there are also various branches of the IBAMR code; [this issue is discussed briefly below](#IBAMR_Branches).)

<code language="sh">
cd $HOME/sfw
mkdir ibamr
cd ibamr
svn co https://ibamr.googlecode.com/svn/branches/boyceg IBAMR</code>

Next, configure and compile a debugging build of IBAMR:

<code language="sh">
cd $HOME/sfw/ibamr
mkdir ibamr-objs-debug
cd ibamr-objs-debug
export PETSC_ARCH=linux
export PETSC_DIR=$HOME/sfw/petsc/3.4.4
../IBAMR/configure --config-cache \
  CFLAGS="-g -O1 -Wall" \
  CXXFLAGS="-g -O1 -Wall" \
  FFLAGS="-g -O1 -Wall" \
  FCFLAGS="-g -O1 -Wall" \
  CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
  CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
  FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
  CPPFLAGS="-DOMPI_SKIP_MPICXX" \
  --with-hypre=$PETSC_DIR/$PETSC_ARCH \
  --with-samrai=$HOME/sfw/samrai/2.4.4/linux-g++-debug \
  --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
  --with-silo=$HOME/sfw/linux/silo/4.9.1
make
make check</code>

You may now compile and run the IBAMR examples, e.g.,

<code language="sh">
cd $HOME/sfw/ibamr/ibamr-objs-debug/examples/IB/staggered_grid/explicit/ex0
make examples
./main2d input2d</code>

Next, configure and compile an optimized build of IBAMR:

<code language="sh">
cd $HOME/sfw/ibamr
mkdir ibamr-objs-opt
cd ibamr-objs-opt
export PETSC_ARCH=linux-opt
export PETSC_DIR=$HOME/sfw/petsc/3.4.4
../IBAMR/configure --config-cache \
  CC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicc \
  CXX=$HOME/sfw/linux/openmpi/1.8.1/bin/mpicxx \
  FC=$HOME/sfw/linux/openmpi/1.8.1/bin/mpif90 \
  CFLAGS="-O3 -Wall" \
  CXXFLAGS="-O3 -Wall" \
  FCFLAGS="-O3 -Wall" \
  CPPFLAGS="-DOMPI_SKIP_MPICXX" \
  --with-hypre=$PETSC_DIR/$PETSC_ARCH \
  --with-samrai=$HOME/sfw/samrai/2.4.4/linux-g++-opt \
  --with-hdf5=$HOME/sfw/linux/hdf5/1.8.12 \
  --with-silo=$HOME/sfw/linux/silo/4.9.1
make
make check</code>

You may now compile and run the IBAMR examples with compiler optimizations enabled, e.g.,

<code language="sh">
cd $HOME/sfw/ibamr/ibamr-objs-opt/examples/IB/staggered_grid/explicit/ex0
make examples
./main2d input2d</code>

## IBAMR Branches

The IBAMR svn repository stores the IBAMR "trunk" as well as several "branches" of the IBAMR code.  Most code development takes place within the branches.  Therefore, new features are most likely to be available first in a branch rather than in the trunk.  Because they are used for development work, however, the branches are also generally less stable than the trunk.  Ultimately, improvements that are implemented within the branches are merged into the trunk.

To download a branch of the IBAMR code (e.g., the `ibamr-dev` branch), do:

<code language="sh">
svn co https://ibamr.googlecode.com/svn/branches/ibamr-dev IBAMR</code>

It is also possible to "switch" checked-out code between the trunk and a branch, or between branches.  For instance, to switch to the `ibamr-dev` branch:

<code language="sh">
cd /path/to/IBAMR
svn switch https://ibamr.googlecode.com/svn/branches/ibamr-dev</code>

Or to switch from a branch back to the trunk:

<code language="sh">
cd /path/to/IBAMR
svn switch https://ibamr.googlecode.com/svn/trunk</code>

After running `svn switch`, it is a good idea to re-run `configure` and `make` within the `ibamr-objs` directory or directories.