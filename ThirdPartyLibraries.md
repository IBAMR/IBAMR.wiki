# Instructions on building the third-party libraries required by IBAMR.

# Building the Third-Party Libraries

## General notes

- Always use the **same** C/C++/Fortran compilers to build **all** of the required libraries.
- All third-party libraries that require MPI (i.e., PETSc, *hypre*, `libMesh`, and SAMRAI), as well as IBAMR, **must** use the **same** MPI library.
- All third-party libraries that require BLAS/LAPACK (i.e., PETSc, hypre, and SAMRAI), as well as IBAMR, should use the **same** BLAS/LAPACK libraries. IBAMR configure should now ensure that this happens automatically.
- SAMRAI **must** be patched to work properly with IBAMR.  See instructions below.
- SAMRAI **must** be configured with the flag `--enable-implicit-template-instantiation`.
- It is highly recommended to use debugging builds of PETSc and SAMRAI with IBAMR when developing new models or code.  Use optimized builds of PETSc, SAMRAI, and IBAMR only for production runs (i.e., after all model or method development work has been completed).

## Before starting

- Determine which C, C++, and Fortran compilers are available on your system. Development on IBAMR is carried out primarily using the GNU compiler suite (`gcc`, `g++`, and `gfortran`) and the Intel compiler suite (`icc`, `icpc`, and `ifort`).
- Determine whether the BLAS and LAPACK libraries have been installed on your system. Prefer to use an optimized vendor-supplied BLAS/LAPACK library when possible.  Non-optimized BLAS/LAPACK libraries can also be installed and built automatically by the PETSc configuration script.
- Determine whether MPI is installed on your system.  Prefer to use a vendor-supplied MPI implementation when possible; otherwise, MPICH2 can be installed and built automatically by the PETSc configuration script.

## Plan of attack

First, download and install the serial libraries:
- [HDF5](http://www.hdfgroup.org/HDF5), a general purpose library and file format for storing scientific data,
- [Silo](https://wci.llnl.gov/codes/silo), a general purpose library and file format for storing scientific data for visualization and post-processing, and
- [Boost](http://www.boost.org), a collection of C++ standard libraries.

The build process for each of these libraries follows the "`configure`, `make`, `make install`" paradigm.  IBAMR is currently used and tested with HDF5 1.8.12, Silo 4.9.1, and Boost 1.53, although earlier versions are likely to work.

Next, download and install [PETSc](http://www.mcs.anl.gov/petsc/petsc-as).  Instructions on building PETSc are available from: http://www.mcs.anl.gov/petsc/petsc-as/documentation/installation.html.  PETSc's build system can also automatically install MPI, BLAS/LAPACK, and *hypre*.  If you have PETSc build *hypre*, PETSc will install hypre in the directory `PETSC_DIR``/``PETSC_ARCH`.  IBAMR is currently used and tested with PETSc 3.3.X and 3.4.X. It is recommended that PETSc be configured with the option `--with-x=0`.

Next, if you did not have PETSc build *hypre*, download and install [hypre](https://computation.llnl.gov/casc/hypre/software.html).  IBAMR is currently used and tested with *hypre* 2.9.0b, although earlier versions are likely to work.

Finally, download [SAMRAI](https://computation.llnl.gov/casc/SAMRAI).  IBAMR uses SAMRAI 2.4.4.  Before building SAMRAI, it is necessary to patch SAMRAI using the patch file [SAMRAI-v2.4.4-patch-121212.gz](http://ibamr.googlecode.com/files/SAMRAI-v2.4.4-patch-121212.gz).  To unpack and patch SAMRAI, do:

<code language="sh">
tar xvfz /path/to/SAMRAI-v2.4.4.tar.gz
tar xvfz /path/to/SAMRAI-docs-v2.4.4.tar.gz
cd SAMRAI
./source/scripts/includes --link
gunzip -c /path/to/SAMRAI-v2.4.4-patch-121212.gz | patch -p2</code>
Next, configure and build SAMRAI.  SAMRAI **must** be configured with the flag `--enable-implicit-template-instantiation`.  SAMRAI also **must** be directed to link with your HDF5 installation; linking with other packages is optional.

## Getting help

If you experience difficulties building any of the required third-party libraries, please attempt to contact the maintainers of those libraries. You may also contact the [IBAMR Users Google Group](https://groups.google.com/forum/#!forum/ibamr-users) for further assistance.