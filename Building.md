# Building IBAMR

Contents:
* [Building IBAMR on a Linux system](#linux)
* [Building IBAMR on Mac OS X systems](#mac)

## Linux 
These instructions describe building and installing IBAMR and its required third-party libraries on a Linux system. Minimal modifications should be required for similar operating systems.

**Assumptions:**
- All of the third-party libraries are to be installed in `$HOME/sfw/linux` except for PETSc, SAMRAI, and IBAMR.  These libraries will be installed in `$HOME/sfw/petsc`, `$HOME/sfw/samrai`, and `$HOME/sfw/ibamr`, respectively.  Minor modifications are required to install the libraries in different locations.
- You are using `bash` for your shell.  Minor changes will be required for other shells such as `csh` or `tcsh` (e.g., replacing commands of the form `export NAME=value` with `setenv NAME value`).

**NOTE:** IBAMR `configure` detects the presence of required third-party libraries provided by PETSc.  Currently, these include HDF5 and *hypre*.  IBAMR `configure` also attempts to use the BLAS and LAPACK libraries used by PETSc.  When running IBAMR `configure`, users are not required to specify configuration flags for libraries provided by PETSc.

***

## <a name="notes"></a>General notes

- Many of the required libraries may already be available on your system, or could be installed using a package manager. It is generally possible to use system installations of serial libraries used by IBAMR (Boost, Eigen, HDF5, Silo, and muParser) when such installations are available.
- A Fortran compiler (e.g., `gfortran`) is required to build IBAMR.
- IBAMR requires that MPI be available but does not require the use of a specific MPI library. **We recommend to use a system-provided MPI installation if available.**
- Third-party libraries that require MPI (PETSc, *hypre*, `libMesh`, and SAMRAI), as well as IBAMR, **must** use the **same** MPI implementation.
- Use the **same** C, C++, and Fortran compilers to build **all** of the required libraries.
- [GNU M4](http://www.gnu.org/software/m4/m4.html) is required. (Often available via package managers)
- [GNU Readline Library](https://cnswww.cns.cwru.edu/php/chet/readline/rltop.html) is required. (Often available via package managers)
- SAMRAI **must** be patched to work properly with IBAMR.  See instructions below.
- SAMRAI **must** be configured with the flag `--enable-implicit-template-instantiation`.
- Debugging builds should be used when developing new models or code. Use optimized builds of PETSc, SAMRAI, and IBAMR only for production runs (i.e., after all model or method development work has been completed).

***

## Third-party libraries

_Jump to library of interest:_
* [Boost](#boost)

* [Eigen](#eigen)

* [hdf5](#hdf5)

* [Silo](#silo)

* [muParser](#muparser)

* [Hypre](#hypre)

* [PETSc](#petsc)

* [SAMRAI](#samrai)

* [libMesh](#libmesh)

* [IBAMR](#ibamr)

### Setup
```
cd $HOME
mkdir sfw
cd sfw
mkdir linux
```

### [Boost](http://www.boost.org)
Currently, IBAMR requires Boost version greater than or equal to 1.57

**NOTE:** A subset of Boost 1.60 is bundled with IBAMR and is built automatically by IBAMR `configure`. It is also possible to use an external installation of Boost with IBAMR.

**NOTE:** If you will be using the optional package libMesh, it is necessary to use an external boost.

```
cd $HOME/sfw/linux
mkdir boost
cd boost
tar xvzf path/to/boost_1_60_0.tar.gz
mv boost_1_60_0 1.6.0
export BOOST_ROOT=$HOME/sfw/linux/boost/1.6.0
mkdir $BOOST_ROOT/include
ln -s $BOOST_ROOT/boost $BOOST_ROOT/include
```
> Notice it is not necessary to build Boost

### [Eigen](http://eigen.tuxfamily.org)
Currently, IBAMR requires Eigen version greater than or equal to 3.2.1

**NOTE:** Eigen 3.2.1 is bundled with IBAMR and is built automatically by IBAMR `configure`. 
It is also possible to use an external installation of Eigen with IBAMR.
If you will be using libMesh, you must use an external Eigen.

### [HDF5](http://www.hdfgroup.org/HDF5)

We recommend using the latest available version of HDF5 (currently 1.8.16), but any version of HDF5 >= 1.8.7 is likely to work with IBAMR.

```
cd $HOME/sfw/linux

mkdir hdf5
cd hdf5
tar xvjf path/to/hdf5-1.8.16.gz.bz2
mv hdf5-1.8.16 1.8.16
cd 1.8.16
./configure \
  CC=gcc \
  CXX=g++ \
  FC=gfortran \
  F77=gfortran \
  --enable-production \
  --disable-debug \
  --prefix=$HOME/sfw/linux/hdf5/1.8.16
make
make check
make install
```


### [Silo](https://wci.llnl.gov/simulation/computer-codes/silo) 
(optional)
We recommend using the latest available version of Silo (currently 4.10), but earlier versions of Silo are also likely to work with IBAMR.

**NOTE:** Silo 4.10 requires zlib. It is available on Ubuntu systems through apt under the name ` zlib1g-dev `. If you build it from source from http://zlib.net/, specify its location with:  

`--with-zlib="path/to/zlib/1.2.8/include,path/to/zlib/1.2.8/lib"` .

Notice that you have to specify its include and lib directories.

```
cd $HOME/sfw/linux
tar xvfz path/to/silo-4.10.tar.gz
cd silo-4.10
./configure \
  CC=gcc \
  CXX=g++ \
  FC=gfortran \
  F77=gfortran \
  --prefix=$HOME/sfw/linux/silo/4.10 \
  --disable-silex
make
make install
```

If you do not have the GNU readline library installed, you may need `--without-readline`.

### [muParser](http://muparser.beltoforion.de)

**NOTE:** A patched version of muParser 2.2.3 is bundled with IBAMR and installed automatically by IBAMR `configure`. It is also possible to use an external installation of muParser with IBAMR.

### [OpenMPI](http://www.open-mpi.org)

IBAMR requires that MPI be available but does not require the use of a specific MPI library. 
**We recommend to use a system-provided MPI installation if available.**
** It is also possible to have PETSc download and install an MPI implementation instead of building it yourself **
If you will be using your system MPI, skip this step and wherever you see the path to the OpenMPI compilers specified, replace it with the path to your system's MPI compilers.

If you do not have a system MPI installation available, we recommend using the most recent version of OpenMPI.
After downloading the tarball from the OpenMPI website, you may do the following to build it.

    cd $HOME/sfw/linux
    tar xvfj path/to/openmpi-1.10.2.tar.bz2

    cd openmpi-1.10.2
    ./configure \
      CC=gcc \
      CXX=g++ \
      FC=gfortran \
      F77=gfortran \
      --prefix=$HOME/sfw/linux/openmpi/1.10.2 \
      --disable-mpi-cxx-seek \
      --disable-heterogeneous \
      --enable-orterun-prefix-by-default
    make
    make check
    make install


**NOTE:** It is also possible to have PETSc automatically download and install MPICH or OpenMPI.  If you do so, the MPI C/C++/Fortran compilers will be installed in `$PETSC_DIR/$PETSC_ARCH/bin`.

**NOTE:** You may wish to add the lines:


    export PATH=$HOME/sfw/linux/openmpi/1.10.2/bin:$PATH
    export MANPATH=$HOME/sfw/linux/openmpi/1.10.2/share/man:$MANPATH</code>


to your `~/.bashrc` file.

### [Hypre](http://acts.nersc.gov/hypre/)

IBAMR requires Hypre version 2.10b or later. We recommend you let PETSc install hypre.

### [PETSc](http://www.mcs.anl.gov/petsc)

IBAMR requires the use of specific versions of PETSc. These instructions are for PETSc 3.7.2.
These configure options direct PETSc to download and install [hypre](http://acts.nersc.gov/hypre/).

First, unpack PETSc:


    cd $HOME/sfw
    mkdir petsc
    cd petsc
    wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-3.7.2.tar.gz
    tar xvfz petsc-3.7.2.tar.gz
    mv petsc-3.7.2 3.7.2
    cd 3.7.2

Next, configure and compile a debugging build of PETSc:

*(Note that the `LDFLAGS` option is only necessary with OpenMPI, not MPICH or other MPI flavors.)*

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    export PETSC_DIR=$PWD
    export PETSC_ARCH=linux-debug
    ./config/configure.py \
      --CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
      --CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
      --FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      --LDFLAGS="-L$HOME/sfw/linux/openmpi/1.10.2/lib -Wl,-rpath,$HOME/sfw/linux/openmpi/1.10.2/lib" \
      --with-debugging=1 \
      --with-c++-support \
      --download-hypre=1
    make
    make test


Finally, configure and compile an optimized build of PETSc:
*(Note that the `LDFLAGS` option is only necessary with OpenMPI, not MPICH or other MPI flavors.)*

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    export PETSC_DIR=$PWD
    export PETSC_ARCH=linux-opt
    ./config/configure.py \
      --CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
      --CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
      --FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      --COPTFLAGS="-O3" \
      --CXXOPTFLAGS="-O3" \
      --FOPTFLAGS="-O3" \
      --LDFLAGS="-L$HOME/sfw/linux/openmpi/1.10.2/lib -Wl,-rpath,$HOME/sfw/linux/openmpi/1.10.2/lib" \
      --with-default-arch=0 \
      --PETSC_ARCH=$PETSC_ARCH \
      --with-debugging=0 \
      --with-c++-support \
      --with-hypre=1 \
      --download-hypre=1 \
      --with-x=0
    make
    make test


*NOTE:* You may wish to add the lines:


    export PETSC_DIR=$HOME/sfw/petsc/3.7.2
    export PETSC_ARCH=linux-opt


to your `~/.bashrc` file.

### [SAMRAI](https://computation-rnd.llnl.gov/SAMRAI)

IBAMR requires a specific version of SAMRAI. At this time, IBAMR requires the use of SAMRAI 2.4.4.


First, unpack SAMRAI:


    cd $HOME/sfw
    mkdir samrai
    cd samrai
    mkdir 2.4.4
    cd 2.4.4
    tar xvfz SAMRAI-v2.4.4.tar.gz
    mv SAMRAI SAMRAI-2.4.4


Next, patch SAMRAI using the patch file [SAMRAI-v2.4.4-patch-121212.gz](https://github.com/IBAMR/IBAMR/releases/download/v0.1-rc1/SAMRAI-v2.4.4-patch-121212.gz):

```
cd SAMRAI-2.4.4
./source/scripts/includes --link
gunzip -c path/to/SAMRAI-v2.4.4-patch-121212.gz | patch -p2
```

Next, configure and compile a debugging build of SAMRAI:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*
```
cd $HOME/sfw/samrai/2.4.4
mkdir objs-debug
cd objs-debug

../SAMRAI-2.4.4/configure \
  --prefix=$HOME/sfw/samrai/2.4.4/linux-g++-debug \
  --with-CC=gcc \
  --with-CXX=g++ \
  --with-F77=gfortran \
  --with-MPICC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
  --with-hdf5=$HOME/sfw/linux/hdf5/1.8.16 \
  --without-hypre \
  --with-silo=$HOME/sfw/linux/silo/4.10 \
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
```

Finally, configure and compile an optimized build of SAMRAI:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*
```
cd $HOME/sfw/samrai/2.4.4
mkdir objs-opt
cd objs-opt

../SAMRAI-2.4.4/configure \
  CFLAGS="-O3" \
  CXXFLAGS="-O3" \
  FFLAGS="-O3" \
  --prefix=$HOME/sfw/samrai/2.4.4/linux-g++-opt \
  --with-CC=gcc \
  --with-CXX=g++ \
  --with-F77=gfortran \
  --with-MPICC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
  --with-hdf5=$HOME/sfw/linux/hdf5/1.8.16 \
  --without-hypre \
  --with-silo=$HOME/sfw/linux/silo/4.10 \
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
```

### [libMesh](http://libmesh.github.io/)
(optional)

IBAMR currently uses libMesh version 1.0.0
If you will be using libMesh, you **MUST** use an [external build of boost](https://github.com/IBAMR/IBAMR/wiki/Building#boost) for both IBAMR and libMesh. 


    cd $HOME/sfw/linux
    mkdir libmesh
    cd libmesh
    mkdir 1.0.0
    cd 1.0.0 
    wget https://github.com/libMesh/libmesh/releases/download/v1.0.0/libmesh-1.0.0.tar.gz
    tar xvfz libmesh-1.0.0.tar.gz
    mv libmesh-1.0.0 LIBMESH


*First, a debug build:*

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/linux/libmesh/1.0.0
    mkdir objs-debug
    cd objs-debug
    export BOOST_ROOT=$HOME/sfw/linux/boost/1.6.0
    ../LIBMESH/configure \
      --prefix=$HOME/sfw/linux/libmesh/1.0.0/1.0.0-debug \
      --with-methods=dbg \
      PETSC_DIR=$HOME/sfw/petsc/3.7.2 \
      PETSC_ARCH=linux-debug \
      CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
      CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
      FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      F77=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      --enable-triangle \
      --disable-cxx11 \
      --disable-openmp \
      --disable-perflog \
      --disable-strict-lgpl \
      --disable-pthreads \
      --disable-cppthreads \
      --disable-unique-ptr
    make
    make install


**NOTE** In the include folder, if there is a boost directory, change the name so IBAMR doesn't get confused

*Then, an optimized build.*

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/linux/libmesh/1.0.0
    mkdir objs-opt
    cd objs-opt
    export BOOST_ROOT=$HOME/sfw/linux/boost/1.6.0
    ../LIBMESH/configure \
      --prefix=$HOME/sfw/linux/libmesh/1.0.0/1.0.0-opt \
      --with-methods=opt \
      PETSC_DIR=$HOME/sfw/petsc/3.7.2 \
      PETSC_ARCH=linux-opt \
      CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
      CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
      FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      F77=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      --enable-triangle \
      --disable-cxx11 \
      --disable-openmp \
      --disable-perflog \
      --disable-strict-lgpl \
      --disable-pthreads \
      --disable-cppthreads \
      --disable-unique-ptr 
    make
    make install



**NOTE** In the include folder, if there is a boost directory, change the name so IBAMR doesn't get confused

## IBAMR
---
First, download the IBAMR code:


    cd $HOME/sfw
    mkdir ibamr
    cd ibamr
    git clone https://github.com/IBAMR/IBAMR.git


Next, configure and compile a debugging build of IBAMR:
(may need to add -std=gnu++11 to CXXFLAGS)

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/ibamr
    mkdir ibamr-objs-dbg
    cd ibamr-objs-dbg
    export BOOST_ROOT=$HOME/sfw/linux/boost/1.6.0
    export PETSC_ARCH=linux-debug
    export PETSC_DIR=$HOME/sfw/petsc/3.7.2
    ../IBAMR/configure \
      CFLAGS="-g -O1 -Wall" \
      CXXFLAGS="-g -O1 -Wall" \
      FCFLAGS="-g -O1 -Wall" \
      CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
      CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
      FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
      CPPFLAGS="-DOMPI_SKIP_MPICXX" \
      --with-hypre=$PETSC_DIR/$PETSC_ARCH \
      --with-samrai=$HOME/sfw/samrai/2.4.4/linux-g++-debug \
      --with-hdf5=$HOME/sfw/linux/hdf5/1.8.16 \
      --with-silo=$HOME/sfw/linux/silo/4.10 \
      --with-boost=$HOME/sfw/linux/boost/1.6.0 \
      --enable-libmesh \
      --with-libmesh=$HOME/sfw/linux/libmesh/1.0.0/1.0.0-debug \
      --with-libmesh-method=dbg
    make lib
    make examples


You may now compile and run the IBAMR examples, e.g.,

```
cd $HOME/sfw/ibamr/ibamr-objs-debug/examples/IB/explicit/ex0
make examples
./main2d input2d
```

Next, configure and compile an optimized build of IBAMR:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*
```
cd $HOME/sfw/ibamr
mkdir ibamr-objs-opt
cd ibamr-objs-opt
export PETSC_ARCH=linux-opt
export PETSC_DIR=$HOME/sfw/petsc/3.7.2
../IBAMR/configure \
  CC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
  CXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
  F77=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
  FC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpif90 \
  MPICC=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicc \
  MPICXX=$HOME/sfw/linux/openmpi/1.10.2/bin/mpicxx \
  CFLAGS="-O3 -Wall" \
  CXXFLAGS="-O3 -Wall -std=gnu++11" \
  FFLAGS="-O3 -Wall" \
  FCFLAGS="-O3 -Wall" \
  CPPFLAGS="-DOMPI_SKIP_MPICXX" \
  --with-hypre=$PETSC_DIR/$PETSC_ARCH \
  --with-samrai=$HOME/sfw/samrai/2.4.4/linux-g++-opt \
  --with-hdf5=$HOME/sfw/linux/hdf5/1.8.16 \
  --with-silo=$HOME/sfw/linux/silo/4.10 \
  --with-boost=$HOME/sfw/linux/boost/1.6.0 \
  --enable-libmesh \
  --with-libmesh=$HOME/sfw/linux/libmesh/1.0.0/1.0.0-opt \
  --with-libmesh-method=opt
make
make check
```

You may now compile and run the IBAMR examples with compiler optimizations enabled, e.g.,

```
cd $HOME/sfw/ibamr/ibamr-objs-opt/examples/IB/staggered_grid/explicit/ex0
make examples
./main2d input2d
```

***
## <a name="mac"></a>Mac OS X 

These instructions describe building and installing IBAMR and its required third-party libraries on a Mac OS Sierra system.

**Assumptions:**

 - You are using `bash` for your shell. Minor changes will be required for other shells such as `csh` or `tcsh` (e.g., replacing commands of the form `export NAME=value` with `setenv NAME value`).

**NOTE:** IBAMR configure detects the presence of required third-party libraries provided by PETSc. Currently, these include HDF5 and hypre. IBAMR configure also attempts to use the BLAS and LAPACK libraries used by PETSc. When running IBAMR configure, users are not required to specify configuration flags for libraries provided by PETSc.

Before beginning, read these [general notes](#notes).

The package manager [HomeBrew](https://brew.sh/) is used here to install several packages IBAMR depends on. After installing HomeBrew, to install necessary packages:

    $ brew tap homebrew/science
    $ brew install autoconf automake boost clang-format gawk gcc hdf5 libtool mpich silo

You may also install these optional packages:

    $ brew install ccache cmake doxygen gnu-units

**Note:** You do not need to build your own versions of Boost, HDF5, Silo,  or MPICH. All of these packages are now installed, by default, in /usr/local. 

It will be useful to install the `wget` command through HomeBrew:

    $ brew install wget

## Third-party libraries

_Jump to library of interest:_
* [Boost](#boost1)

* [Eigen](#eigen1)

* [hdf5](#hdf51)

* [Silo](#silo1)

* [muParser](#muparser1)

* [MPICH](#mpich1)

* [Hypre](#hypre1)

* [PETSc](#petsc1)

* [SAMRAI](#samrai1)

* [libMesh](#libmesh1)

* [IBAMR](#ibamr1)

**Setup**

    cd $HOME
    mkdir sfw
    cd sfw
    mkdir sierra

### <a name="boost1"></a>[Boost](http://www.boost.org/)

Currently, IBAMR requires Boost version greater than or equal to 1.57.

This is available in `/usr/local/Cellar` through HomeBrew.

### <a name="eigen1"></a>[Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page)

Currently, IBAMR requires Eigen version greater than or equal to 3.2.1

NOTE: Eigen 3.2.1 is bundled with IBAMR and is built automatically by IBAMR configure. It is also possible to use an external installation of Eigen with IBAMR. If you will be using libMesh, you must use an external Eigen.

### <a name="hdf51"></a>[HDF5](https://support.hdfgroup.org/HDF5/)

We recommend using the latest available version of HDF5 (currently 1.10.1), but any version of HDF5 >= 1.8.7 is likely to work with IBAMR.

This is available in `/usr/local/Cellar` through HomeBrew.

### <a name="silo1"></a>[Silo](https://wci.llnl.gov/simulation/computer-codes/silo)

(optional) We recommend using the latest available version of Silo (currently 4.10.2), but earlier versions of Silo are also likely to work with IBAMR.

This is available in `/usr/local/Cellar` through HomeBrew.

### <a name="muparser1"></a>[muParser](http://beltoforion.de/article.php?a=muparser)

NOTE: A patched version of muParser 2.2.3 is bundled with IBAMR and installed automatically by IBAMR `configure`. It is also possible to use an external installation of muParser with IBAMR.

### <a name="mpich1"></a>[MPICH](https://www.mpich.org/)

IBAMR requires that MPI be available but does not require the use of a specific MPI library. **We recommend using a system-provided MPI installation if available.** If you will be using your system MPI, wherever you see the path to the MPICH compilers specified, replace it with the path to your system's MPI compilers. 
If you do not have a system MPI installation available, we recommend using MPICH. MPICH is available through HomeBrew in `/usr/local`. 

### <a name="hypre1"></a>[Hypre](http://acts.nersc.gov/hypre/)

IBAMR requires Hypre verion 2.10b or later. We recommend you let PETSc install hypre.

### <a name="petsc1"></a>[PETSc](http://www.mcs.anl.gov/petsc/)

IBAMR requires the use of specific versions of PETSc. These instructions are for PETSc 3.7.6. These configure options direct PETSc to download and install hypre.

First, unpack PETSc:

    cd $HOME/sfw
    mkdir petsc
    cd petsc
    tar xvfz petsc-3.7.6.tar.gz
    mv petsc-3.7.6 3.7.6
    cd 3.7.6


Next, configure and compile a debugging build of PETSc:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/petsc/3.7.6
    export PETSC_DIR=$PWD
    export PETSC_ARCH=sierra-debug
    ./config/configure.py \
	    --CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
	    --CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
	    --FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	    --with-debugging=1 \
	    --with-c++-support \
	    --download-hypre=1 
	make
	make test

Finally, configure and compile an optimized build of PETSc:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    export PETSC_DIR=$PWD
    export PETSC_ARCH=sierra-opt
    ./config/configure.py \
	 --CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
	 --CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
	 --FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	 --COPTFLAGS="-O3" \
	 --CXXOPTFLAGS="-O3" \
	 --FOPTFLAGS="-O3" \
	 --with-default-arch=0 \
	 --PETSC_ARCH=$PETSC_ARCH \
	 --with-debugging=0 \
	 --with-c++-support \
	 --with-hypre=1 \
	 --download-hypre=1 \
	 --with-x=0
    make
    make test

NOTE: You may wish to add the lines:

    export PETSC_DIR=$HOME/sfw/petsc/3.7.6
    export PETSC_ARCH=sierra-opt

to your `~/.bashrc` file.

### <a name="samrai1"></a>[SAMRAI](https://computation.llnl.gov/projects/samrai)
IBAMR requires a specific version of SAMRAI. At this time, IBAMR requires the use of SAMRAI 2.4.4.

First, unpack SAMRAI:

    cd $HOME/sfw
    mkdir samrai
    cd samrai
    mkdir 2.4.4
    cd 2.4.4
    tar xvfz path/to/SAMRAI-v2.4.4.tar.gz
    mv SAMRAI SAMRAI-2.4.4

Next, patch SAMRAI using the patch file [SAMRAI-v2.4.4-patch-121212.gz](https://github.com/IBAMR/IBAMR/releases/download/v0.1-rc1/SAMRAI-v2.4.4-patch-121212.gz):

    cd SAMRAI-2.4.4
    ./source/scripts/includes --link
    gunzip -c path/to/SAMRAI-v2.4.4-patch-121212.gz | patch -p2


This patch is currently not sufficient for Mac OS X systems. To fix this, comment out the `stl-FundamentalTypes.C` file located at `$HOME/sfw/samrai/2.4.4/SAMRAI-2.4.4/source/toolbox/templates/special/stl-FundamentalTypes.C` like so:
```c
// filename: stl-FundamentalTypes.C
   
 #if 0
    //// SOME CODE /////
    template class std::vector<double>;
    template void std::vector<double>::insert<double*>(std::vector<double>::iterator, double *, double *);
    template void std::vector<double>::insert<const double *>(std::vector<double>::iterator, const double *, const double 
    *);
#endif

```

Next, configure and compile a debugging build of SAMRAI:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/samrai/2.4.4
    mkdir objs-debug
    cd objs-debug
    
    ../SAMRAI-2.4.4/configure \
    --prefix=$HOME/sfw/samrai/2.4.4/sierra-g++-debug \
    --with-CC=gcc \
    --with-CXX=g++ \
    --with-F77=gfortran \
    --with-MPICC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
    --with-hdf5=/usr/local/Cellar/hdf5/1.10.1 \
    --without-hypre \
    --without-silo \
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

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/samrai/2.4.4
    mkdir objs-opt
    cd objs-opt
    
    ../SAMRAI-2.4.4/configure \
	CFLAGS="-O3" \
	CXXFLAGS="-O3" \
	FFLAGS="-O3" \
	--prefix=$HOME/sfw/samrai/2.4.4/sierra-g++-opt \
	--with-CC=gcc \
	--with-CXX=g++ \
	--with-F77=gfortran \
	--with-MPICC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
	--with-hdf5=/usr/local/Cellar/hdf5/1.10.1 \
	--without-hypre \
	--without-silo \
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



### <a name="libmesh1"></a>[libMesh](http://libmesh.github.io/)

(optional)

IBAMR currently uses libMesh version 1.0.0. If you will be using libMesh, you MUST use an external build of boost for both IBAMR and libMesh.

    cd $HOME/sfw/sierra
    mkdir libmesh
    cd libmesh
    mkdir 1.0.0
    cd 1.0.0 
    wget https://github.com/libMesh/libmesh/releases/download/v1.0.0/libmesh-1.0.0.tar.gz
    tar xvfz libmesh-1.0.0.tar.gz
    mv libmesh-1.0.0 LIBMESH

First, a debug build:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/sierra/libmesh/1.0.0 
    mkdir objs-debug
    cd objs-debug
    export BOOST_ROOT=/usr/local/Cellar/boost/1.64.0
    ../LIBMESH/configure \
	--prefix=$HOME/sfw/sierra/libmesh/1.0.0/1.0.0-debug \
	--with-methods=dbg \
	PETSC_DIR=$HOME/sfw/petsc/3.7.6 \
	PETSC_ARCH=sierra-debug \
	CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
	CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
	FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	F77=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	--enable-triangle \
	--disable-cxx11 \
	--disable-openmp \
	--disable-perflog \
	--disable-strict-lgpl \
	--disable-pthreads \
	--disable-cppthreads \
	--disable-unique-ptr
        make 
        make install

Then, an optimized build:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/sierra/libmesh/1.0.0
    mkdir objs-opt
    cd objs-opt
    export BOOST_ROOT=/usr/local/Cellar/boost/1.64.0
    ../LIBMESH/configure \
	    --prefix=$HOME/sfw/sierra/libmesh/1.0.0/1.0.0-opt \
	    --with-methods=opt \
	    PETSC_DIR=$HOME/sfw/petsc/3.7.6 \
	    PETSC_ARCH=sierra-opt \
	    CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
	    CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
	    FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	    F77=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
	    --enable-triangle \
	    --disable-cxx11 \
	    --disable-openmp \
	    --disable-perflog \
	    --disable-strict-lgpl \
	    --disable-pthreads \
	    --disable-cppthreads \
	    --disable-unique-ptr
	    make
	    make install 

## <a name="ibamr1"></a>IBAMR
---

First, download the IBAMR code:

    cd $HOME/sfw
    mkdir ibamr
    cd ibamr
    git clone https://github.com/IBAMR/IBAMR.git


Next, configure and compile a debugging build of IBAMR:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*


    cd $HOME/sfw/ibamr
    mkdir ibamr-objs-dbg
    cd ibamr-objs-dbg
    export BOOST_ROOT=/usr/local/Cellar/boost/1.64.0
    export PETSC_ARCH=sierra-debug
    export PETSC_DIR=$HOME/sfw/petsc/3.7.6
    ../IBAMR/configure \
    CFLAGS="-g -O1 -Wall" \
    CXXFLAGS="-g -O1 -Wall" \
    FCFLAGS="-g -O1 -Wall" \
    CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
    CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
    FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
    CPPFLAGS="-DOMPI_SKIP_MPICXX" \
    --with-hypre=$PETSC_DIR/$PETSC_ARCH \
    --with-samrai=$HOME/sfw/samrai/2.4.4/sierra-g++-debug \
    --with-hdf5=/usr/local/Cellar/hdf5/1.10.1 \
    --with-silo=/usr/local/Cellar/silo/4.10.2 \
    --with-boost=/usr/local/Cellar/boost/1.64.0 \
    --enable-libmesh \
    --with-libmesh=$HOME/sfw/sierra/libmesh/1.0.0/1.0.0-debug \
    --with-libmesh-method=dbg
    make lib
    make examples

You may now compile and run the IBAMR examples, e.g.,


    cd $HOME/sfw/ibamr/ibamr-objs-debug/examples/IB/explicit/ex0
    make examples
    ./main2d input2d


Next, configure and compile an optimized build of IBAMR:

*(Note that if you are using your system MPI, you must modify the following to reflect the correct path to your MPI compilers)*

    cd $HOME/sfw/ibamr
    mkdir ibamr-objs-opt
    cd ibamr-objs-opt
    export PETSC_ARCH=sierra-opt
    export PETSC_DIR=$HOME/sfw/petsc/3.7.6
    ../IBAMR/configure \
      CC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
      CXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
      F77=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
      FC=/usr/local/Cellar/mpich/3.2_3/bin/mpif90 \
      MPICC=/usr/local/Cellar/mpich/3.2_3/bin/mpicc \
      MPICXX=/usr/local/Cellar/mpich/3.2_3/bin/mpicxx \
      CFLAGS="-O3 -Wall" \
      CXXFLAGS="-O3 -Wall -std=gnu++11" \
      FFLAGS="-O3 -Wall" \
      FCFLAGS="-O3 -Wall" \
      CPPFLAGS="-DOMPI_SKIP_MPICXX" \
      --with-hypre=$PETSC_DIR/$PETSC_ARCH \
      --with-samrai=$HOME/sfw/samrai/2.4.4/sierra-g++-opt \
      --with-hdf5=/usr/local/Cellar/hdf5/1.10.1 \
      --with-silo=/usr/local/Cellar/silo/4.10.2 \
      --with-boost=/usr/local/Cellar/boost/1.64.0 \
      --enable-libmesh \
      --with-libmesh=$HOME/sfw/sierra/libmesh/1.0.0/1.0.0-opt \
      --with-libmesh-method=opt
      make
      make check

You may now compile and run the IBAMR examples with compiler optimizations enabled, e.g.,

    cd $HOME/sfw/ibamr/ibamr-objs-opt/examples/IB/explicit/ex0
    make examples
    ./main2d input2d 


***
## Getting help

If you experience difficulties building IBAMR, please contact the [IBAMR Users](http://groups.google.com/group/ibamr-users) or [IBAMR Developers](http://groups.google.com/group/ibamr-dev) Google Groups for further assistance.  If you experience difficulties building any of the required third-party libraries, please attempt to contact the maintainers of those libraries, or request help through the IBAMR Users or IBAMR Developers Google Groups.