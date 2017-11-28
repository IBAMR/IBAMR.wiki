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
* [Additional resources for those new to python](#additional-resources)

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

```python
# in file $IBAMR_DIR/config/IBAMR/packages/SAMRAI.py

  def setupDependencies(self, framework):
    config.package.GNUPackage.setupDependencies(self, framework)
    self.setCompilers = framework.require('config.setCompilers', self)
    self.compilers    = framework.require('config.compilers', self)
    self.mpi  = framework.require('config.packages.MPI', self)
    self.hdf5 = framework.require('config.packages.hdf5', self)
    
    # we hand the require() method from the framework module
    # a string indicating the name of the package we require
    self.silo = framework.require('IBAMR.packages.silo', self)
    self.deps = [self.mpi, self.hdf5, self.silo]
    return
```

Mostly, we deal with packages that belong to the subclasses `config.packages.CMakePackage`, `config.packages.Package`, and `config.packages.GNUPackage`. Many examples of these can be found in `$PETSC_DIR/config/BuildSystem/config/packages/` . Discussion of the different methods available to override can be found in the comments of [`$PETSC_DIR/config/BuildSystem/config/package.py`](#how-buildsystem-builds-dependencies)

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
 --download-libmesh \
 --with-libmesh-method=dbg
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
Discussion of how packages are built can be found in [`$PETSC_DIR/config/BuildSystem/config/package.py` just before the definition of `class GNUPackage(Package)`](https://bitbucket.org/petsc/petsc/src/fa0ef12f0beb1c7ccc82b23065e30ef8575e0465/config/BuildSystem/config/package.py?at=knepley%2Fibamr&fileviewer=file-view-default#package.py-937)

```python
'''
config.package.GNUPackage is a helper class whose intent is to simplify writing configure modules
for GNU-style packages that are installed using the "configure; make; make install" idiom.

Brief overview of how BuildSystem\'s configuration of packages works.
---------------------------------------------------------------------
    Configuration is carried out by "configure objects": instances of classes desendant from config.base.Configure.
  These configure objects implement the "configure()" method, and are inserted into a "framework" object,
  which makes the "configure()" calls according to the dependencies between the configure objects.
    config.package.Package extends config.base.Configure and adds instance variables and methods that facilitate
  writing classes that configure packages.  Customized package configuration classes are written by subclassing
  config.package.Package -- the "parent class".

    Packages essentially encapsulate libraries, that either
    (A) are already (prefix-)installed already somewhere on the system or
    (B) need to be dowloaded, built and installed first
  If (A), the parent class provides a generic mechanism for locating the installation, by looking in user-specified and standard locations.
  If (B), the parent class provides a generic mechanism for determining whether a download is necessary, downloading and unpacking
  the source (if the download is, indeed, required), determining whether the package needs to be built, providing the build and
  installation directories, and a few other helper tasks.  The package subclass is responsible for implementing the "Install" hook,
  which is called by the parent class when the actual installation (building the source code, etc.) is done.  As an aside, BuildSystem-
  controled build and install of a package at configuration time has a much better chance of guaranteeing language, compiler and library
  (shared or not) consistency among packages.
    No matter whether (A) or (B) is realized, the parent class control flow demands that the located or installed package
  be checked to ensure it is functional.  Since a package is conceptualized as a library, the check consists in testing whether
  a specified set of libraries can be linked against, and ahat the specified headers can be located.  The libraries and headers are specified
  by name, and the corresponding paths are supplied as a result of the process of locating or building the library.  The verified paths and
  library names are then are stored by the configure object as instance variables.  These can be used by other packages dependent on the package
  being configured; likewise, the package being configured will use the information from the packages it depends on by examining their instance
  variables.

    Thus, the parent class provides for the overall control and data flow, which goes through several configuration stages:
  "init", "setup", "location/installation", "testing".  At each stage, various "hooks" -- methods -- are called.
  Some hooks (e.g., Install) are left unimplemented by the parent class and must be implemented by the package subclass;
  other hooks are implemented by the parent class and provide generic functionality that is likely to suit most packages,
  but can be overridden for custom purposes.  Each hook typically prepares the state -- instance variables -- of the configure object
  for the next phase of configuration.  Below we describe the stages, some of the more typically-used hooks and instance variables in some
  detail.


  init:
  ----
  The init stage constructs the configure object; it is implemented by its __init__ method.
  Parent package class sets up the following useful state variables:
    self.name             - derived from module name                      [string]
    self.package          - lowercase name                                [string]
    self.PACKAGE          - uppercase name                                [string]
    self.downloadname     - same as self.name (usage a bit inconsistent)  [string]
    self.downloaddirnames - same as self.name (usage a bit inconsistent)  [string]
  Package subclass typically sets up the following state variables:
    self.download         - url to download source from                   [string]
    self.includes         - names of header files to locate               [list of strings]
    self.liblist          - names of library files to locate              [list of lists of strings]
    self.functions        - names of functions to locate in libraries     [list of strings]
    self.cxx              - whether C++ compiler, (this does not require that PETSc be built with C++, should it?) is required for this package      [bool]
    self.functionsFortran - whether to mangle self.functions symbols      [bool]
  Most of these instance variables determine the behavior of the location/installation and the testing stages.
  Ideally, a package subclass would extend only the __init__ method and parameterize the remainder of
  the configure process by the appropriate variables.  This is not always possible, since some
  of the package-specific choices depend on


  setup:
  -----
  The setup stage follows init and is accomplished by the configure framework calling each configure objects
  setup hooks:

    setupHelp:
    ---------
    This is used to define the command-line arguments expected by this configure object.
    The parent package class sets up generic arguments:
      --with-<package>         [bool]
      --with-<package>-dir     [string: directory]
      --download-<package>     [string:"yes","no","filename"]
      --with-<package>-include [string: directory]
      --with-<package>-lib     [string: directory]
    Here <package> is self.package defined in the init stage.
    The package subclass can add to these arguments.  These arguments\' values are set
    from the defaults specified in setupHelp or from the user-supplied command-line arguments.
    Their values can be queried at any time during the configure process.

    setupDependencies:
    -----------------
    This is used to specify other conifigure objects that the package being configured depends on.
    This is done via the configure framework\'s "require" mechanism:
      self.framework.require(<dependentObject>, self)
    dependentObject is a string -- the name of the configure module this package depends on.

    The parent package class by default sets up some of the common dependencies:
      config.compilers, config.types, config.headers, config.libraries, config.packages.MPI,
    among others.
    The package subclass should add package-specific dependencies via the "require" mechanism,
    as well as list them in self.deps [list].  This list is used during the location/installation
    stage to ensure that the package\'s dependencies have been configured correctly.

  Location/installation:
  ---------------------
  These stages (somewhat mutually-exclusive), as well as the testing stage are carried out by the code in
  configureLibrary.  These stages calls back to certain hooks that allow the user to control the
  location/installation process by overriding these hooks in the package subclass.

  Location:
  --------
  [Not much to say here, yet.]

  Installation:
  ------------
  This stage is carried out by configure and functions called from it, most notably, configureLibrary
  The essential difficulty here is that the function calls are deeply nested (A-->B-->C--> ...),
  as opposed to a single driver repeatedly calling small single-purpose callback hooks.  This means that any
  customization would not be able to be self-contained by would need to know to call further down the chain.
  Moreover, the individual functions on the call stack combine generic code with the code that is naturally meant
  for customization by a package subclass.  Thus, a customization would have to reproduce this generic code.
  Some of the potentially customizable functionality is split between different parts of the code below
  configure (see, e.g., the comment at the end of this paragraph).
    Because of this, there are few opportunities for customization in the installation stage, without a substantial
  restructuring of configure, configureLibrary and/or its callees. Here we mention the main customizable callback
  Install along with two generic services, installNeeded and postInstall, which are provided by the parent class and
  can be used in implementing a custom Install.
    Comment: Note that configure decides whether to configure the package, in part, based on whether
             self.download is a non-empty list at the beginning of configure.
             This means that resetting self.download cannot take place later than this.
             On the other hand, constructing the correct self.download here might be premature, as it might result
             in unnecessary prompts for user input, only to discover later that a download is not required.
             Because of this a package configure class must always have at least dummy string for self.download, if
             a download is possible.

  Here is a schematic description of the main point on the call chain:

  configure:
    check whether to configure the package:
    package is configured only if
      self.download is not an empty string list and the command-line download flag is on
      OR if
      the command-line flag "-with-"self.package is present, prompting a search for the package on the system
      OR if
      the command-line flag(s) pointing to a package installation "-with-"self.package+"-dir or ...-lib, ...-include are present
    ...
    configureLibrary:
      consistencyChecks:
        ...
        check that appropriate language support is on:
          self.cxx            == 1 implies C++ compiler must be present
          self.fc             == 1 implies Fortran compiler must be present
          self.noMPIUni       == 1 implies real MPI must be present
      ...
      generateGuesses:
        ...
        checkDownload:
          ...
          check val = argDB[\'download-\'self.downloadname.tolower()\']
          /*
           note the inconsistency with setupHelp: it declares \'download-\'self.package
           Thus, in order for the correct variable to be queried here, we have to have
           self.downloadname.tolower() == self.package
          */
          if val is a string, set self.download = [val]
          check the package license
          getInstallDir:
            ...
            set the following instance variables, creating directories, if necessary:
            self.installDir   /* This is where the package will be installed, after it is built. */
            self.includeDir   /* subdir of self.installDir */
            self.libDir       /* subdir of self.installDir */
            self.confDir      /* where packages private to the configure/build process are built, such as --download-make */
                              /* The subdirectory of this 'conf' is where where the configuration information will be stored for the package */
            self.packageDir = /* this dir is where the source is unpacked and built */
            self.getDir():
              ...
              if a package dir starting with self.downloadname does not exist already
                create the package dir
                downLoad():
                  ...
                  download and unpack the source to self.packageDir,
          Install():
            /* This must be implemented by a package subclass */

    Install:
    ------
    Note that it follows from the above pseudocode, that the package source is already in self.packageDir
    and the dir instance variables (e.g., installDir, confDir) already point to existing directories.
    The user can implement whatever actions are necessary to configure, build and install
    the package.  Typically, the package is built using GNU\'s "configure; make; make install"
    idiom, so the customized Install forms GNU configure arguments using the compilers,
    system libraries and dependent packages (their locations, libs and includes) discovered
    by configure up to this point.

    It is important to check whether the package source in self.packageDir needs rebuilding, since it might
    have been downloaded in a previous configure run, as is checked by getDir() above.
    However, the package might now need to be built with different options.  For that reason,
    the parent class provides a helper method
      installNeeded(self, mkfile):
        This method compares two files: the file with name mkfile in self.packageDir and
        the file with name self.name in self.confDir (a subdir of the installation dir).
        If the former is absent or differs from the latter, this means the source has never
        been built or was built with different arguments, and needs to be rebuilt.
        This helper method should be run at the beginning of an Install implementation,
        to determine whether an install is actually needed.
    The other useful helper method provided by the parent class is
       postInstall(self, output,mkfile):
         This method will simply save string output in the file with name mkfile in self.confDir.
         Storing package configuration parameters there will enable installNeeded to do its job
         next time this package is being configured.

  testing:
  -------
  The testing is carried out by part of the code in config.package.configureLibrary,
  after the package library has been located or installed.
  The library is considered functional if two conditions are satisfied:
   (1) all of the symbols in self.functions have been resolved when linking against the libraries in self.liblist,
       either located on the system or newly installed;
   (2) the headers in self.includes have been located.
  If no symbols are supplied in self.functions, no link OR header testing is done.



  Extending package class:
  -----------------------
  Generally, extending the parent package configure class is done by overriding some
  or all of its methods (see config/BuildSystem/config/packages/hdf5.py, for example).
  Because convenient (i.e., localized) hooks are available onto to some parts of the
  configure process, frequently writing a custom configure class amounts to overriding
  configureLibrary so that pre- and post-code can be inserted before calling to
  config.package.Package.configureLibrary.

  In any event, Install must be implemented anew for any package configure class extending
  config.package.Package.  Naturally, instance variables have to be set appropriately
  in __init__ (or elsewhere), package-specific help options and dependencies must be defined.
  Therefore, the general pattern for package configure subclassing is this:
    - override __init__ and set package-specific instance variables
    - override setupHelp and setupDependencies hooks to set package-specific command-line
      arguments and dependencies on demand
    - override Install, making use of the parent class\'s installNeeded and postInstall
    - override configureLibrary, if necessary, to insert pre- and post-configure fixup code.

  GNUPackage class:
  ----------------
  This class is an attempt at making writing package configure classes easier for the packages
  that use the "configure; make; make install" idiom for the installation -- "GNU packages".
  The main contribution is in the implementation of a generic Install method, which attempts
  to automate the building of a package based on the mostly standard instance variables.


  Besides running GNU configure, GNUPackage.Install runs installNeeded, make and postInstall
  at the appropriate times, automatically determining whether a rebuild is necessary, saving
  a GNU configure arguments stamp to perform the check in the future, etc.

  setupHelp:
  ---------
  This method extends config.Package.setupHelp by adding two command-line arguments:
    "-download-"+self.package+"-version" with self.downloadversion as default or None, if it does not exist
    "-download-"+self.package+"-shared" with False as the default.

  Summary:
  -------
  In order to customize GNUPackage:
    - set up the usual instance variables in __init__, plus the following instance variables, if necessary/appropriate:
        self.downloadpath
        self.downloadext
        self.downloadversion
    - override setupHelp to declare command-line arguments that can be used anywhere below
      (GNUPackage takes care of some of the basic args, including the download version)
    - override setupDependencies to process self.odeps and enable this optional package feature in the current externalpackage.
    - override setupDownload to control the precise download URL and/or
    - override setupDownloadVersion to control the self.downloadversion string inserted into self.download between self.downloadpath and self.downloadext
'''
```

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

### Additional Resources

Tutorials:

[The python.org Python 2.7 tutorial](https://docs.python.org/2/tutorial/index.html)

[Learn Python The Hard Way](https://learnpythonthehardway.org/book/)

Especially useful documentation:
[The `os` module docs](https://docs.python.org/2/library/os.html?highlight=os#module-os)