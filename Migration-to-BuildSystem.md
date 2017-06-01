> #### NOTE: this is internal documentation for those working on the migration to BuildSystem (the build system that PETSc uses). See [Pull Request #11](https://github.com/IBAMR/IBAMR/pull/11) . This is NOT the current build system. For current building instructions see the [Building](https://github.com/IBAMR/IBAMR/wiki/Building) page of the IBAMR wiki.

### Contents:
* [Getting started](#getting-started)
* [Example invocation](#example-invocation)
* [Current known issues](#current-known-issues)
* [How BuildSystem builds dependencies](#how-buildsystem-builds-dependencies)
* [Hypre](#hypre)
* [SAMRAI](#samrai)
* [Boost](#boost)
* [Muparser](#muparser)
* [Silo](#silo)
* [Eigen](#eigen)
* [Blas/Lapack](#blas-and-lapack)
* [HDF5](#hdf5)
* [Building IBAMR](#building-ibamr)
* [Building external applications that depend on IBAMR](#how-to-build-external-applications)

### Getting started

Currently, BuildSystem can build most all dependencies for IBAMR (there are intermittent issues with libMesh depending on the compiler used). 

The *very* basic idea (please feel free to correct if an error is found) is that first, `$IBAMR_DIR/config/configure.py` first does the work that must be done by IBAMR without the aid of PETSc, like, for example, checking that `$PETSC_DIR` and  `$PETSC_ARCH ` exist. **This is probably the most appropriate place to implement an option to download PETSc and build it** (Some work has been done on this by @deleeke on the branch `deleeke/feature-petsc-configure-make` in the script `$IBAMR_DIR/easy_build.py`. This would probably benefit from being moved to within `$IBAMR_DIR/config/configure.py` before the checks of the PETSc environment variables. 

A brief look at `$IBAMR_DIR/config/configure.py`:
Within `configure.py` many methods are defined that are used internally. Scrolling past all of these, you see that when `configure.py` is run, only the method `configure()` is called:
```python
# the first line is just python boilerplate, much like Java "main" method
if __name__ == '__main__': 
  configure([])
```
Looking in `configure()`:
```python
def configure(configure_options):

# ... skipping other checks ...

  # Should be run from the toplevel
  configDir = os.path.abspath('config')
  if not os.path.isdir(configDir):
    raise RuntimeError('Run configure from $'+package.upper()+'_DIR, not '+os.path.abspath('.'))
# os.path.join just makes a pretty looking path string out of the two arguments you give it --> i.e. this will create the string `$IBAMR_DIR/config/BuildSystem`
  bsDir     = os.path.join(configDir, 'BuildSystem') 
  
  if not os.path.isdir(bsDir): 
  # this directory does not exist though! BuildSystem is housed in PETSc, so it looks for it there
    if not 'PETSC_DIR' in os.environ:
      raise RuntimeError('Need to set PETSC_DIR in the environment')
# ... skipping other version checks ...
    # here, we construct the path to the location of the BuildSystem module,
    # $PETSC_DIR/config/BuildSystem
    bsDir   = os.path.join(os.environ['PETSC_DIR'], 'config', 'BuildSystem')
    if not os.path.isdir(bsDir):
      raise RuntimeError('Could not find BuildSystem')
   # The next line inserts the BuildSystem directory into the front of our $PATH, so all submodules of BuildSystem are available by name to import
  sys.path.insert(0, bsDir)
  # The next line inserts $IBAMR_DIR/config into the path as well, so the python module $IBAMR_DIR/config/IBAMR is available to import
  sys.path.insert(0, configDir) 
```

With these two modules inserted into the system path, we gain access to all submodules of BuildSystem:
```
└── BuildSystem
     ├── config
     │   ├── compile
     │   ├── packages
     │   ├── regression
     │   └── utilities
```
As well as,
```
└── IBAMR
    ├── packages
    └── utilities
```

Additionally, from within packages defined in `$IBAMR_DIR/config/IBAMR/packages` we can define dependencies on other packages defined in that same location (they all might depend on PETSc or the PETSc developers just don't see a need to provide support for them in BuildSystem). An example of this can be seen in how SAMRAI is made to depend on Silo. See `$IBAMR_DIR/config/IBAMR/packages/SAMRAI.py` in the `setupDependencies` method.

Mostly, we deal with packages that belong to the subclasses `config.packages.CMakePackage`, `config.packages.Package`, and `config.packages.GNUPackage`. Many examples of these can be found in `$PETSC_DIR/config/BuildSystem/config/packages/` . Discussion of the different methods available to override can be found in `$PETSC_DIR/config/BuildSystem/config/package.py` just before the definition of `class GNUPackage(Package)`

During the configure step, packages that the user request to be built with `--download-packagename` in the `./configure` invocation are downloaded from a location specified in the package module.

To add command line arguments to use in a packages, simply query the python dictionary `self.framework.argDB['your-command-line-option']` to find out the value associated with that key. Additionally you can add information about this command line argument and what it does to users via ./configure.py --help by overriding the method `setupHelp` in your package. See `$PETSC_DIR/config/BuildSystem/config/packages/MPI.py` for an example of this.

### Example invocation

#### Build PETSc

```bash
cd $HOME
mkdir sfw && cd sfw
mkdir petsc && cd petsc
git clone https://bitbucket.org/petsc/petsc  petsc-master
cd petsc-master
git fetch origin
git checkout knepley/ibamr
export PETSC_DIR=$PWD
export PETSC_ARCH=build-ibamr
./configure --CC=gcc --CXX=g++ --FC=gfortran \
  --download-openmpi --download-fblaslapack
make
```

#### Build IBAMR

```bash
cd $HOME/sfw
mkdir ibamr
cd ibamr
git clone https://github.com/IBAMR/IBAMR.git ibamr-buildsystem
cd ibamr-buildsystem
export IBAMR_DIR=$PWD
export IBAMR_ARCH=build
git fetch origin
git checkout knepley/feature-petsc-configure-make
./configure.new --with-mpi-dir=$PETSC_DIR/$PETSC_ARCH \
 --download-fblaslapack \
 --download-muparser \
 --download-samrai \
 --download-hdf5 \
 --download-silo \
 --download-eigen \
 --download-boost \
 --download-libmesh
make
```

### Current Known Issues
* Building with Hypre may or may not currently be broken
* Building boost is hit or miss on Jenkins for unidentified reasons (possibly unpacking tarball)
* Possibly insufficient checks for valid configuration
	*  For individual packages this should be done in packages in the setupDependencies method. Possibly must be done in $IBAMR_DIR/config/configure.py (??)
* When example are built, it is difficult to associate them with their given input files as they are installed all in the same directory
*  building libMesh is currently broken with clang/clang++ compilers. 
	* See build #272 ( https://boycegvm01.castle.unc.edu/job/IBAMR_pr_LLVM/272 ) in Jenkin's job IBAMR_pr_LLVM. IBAMR build fails using BuildSystem while BuildSystem is checking status of built libMesh. Does not fail with gcc/g++ for some reason
* Boost does not need to be installed, and this takes a decent amount of time. To cut down on build time, there should be an option to only install the headers. @deleeke worked on this option and you can find the changes at https://bitbucket.org/deleeke/petsc/branch/deleeke/feature-boost-headers-only . These would need to be merged to https://bitbucket.org/petsc/petsc/branch/knepley/ibamr to take effect.
* There needs to be clear documentation for how to use and modify the new makefiles, i.e. how the library, examples, and tests are built

### How BuildSystem builds dependencies
Discussion of how packages are built can be found in`$PETSC_DIR/config/BuildSystem/config/package.py` just before the definition of `class GNUPackage(Package)`

### HYPRE
	
The HYPRE package is defined in `$PETSC_DIR/config/BuildSystem/config/packages/hypre.py`

### SAMRAI
The SAMRAI package is defined in `$IBAMR_DIR/config/IBAMR/packages/SAMRAI.py`
	
### Boost
The Boost package is defined in `$PETSC_DIR/config/BuildSystem/config/packages/boost.py`

### libMesh
The libMesh package is defined in `$IBAMR_DIR/config/IBAMR/packages/libmesh.py`

### muParser
The muParser package is defined in $IBAMR_DIR/config/IBAMR/packages/muparser.py
	
### Silo
The Silo package is defined in `$IBAMR_DIR/config/IBAMR/packages/silo.py`
	
### Eigen
The Eigen package is defined in `$PETSC_DIR/config/BuildSystem/config/packages/eigen.py`

### BLAS and LAPACK
The combined BLAS and LAPACK package is defined in `$PETSC_DIR/config/BuildSystem/config/packages/fblaslapack.py`


### HDF5
The HDF5 package is defined in `$PETSC_DIR/config/BuildSystem/config/packages/hdf5.py`

### Building IBAMR
>#TODO

### How To Build External Applications
>#TODO