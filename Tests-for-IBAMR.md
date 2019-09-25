# Writing IBAMR tests

## Overview

IBAMR previously used gtest to run some of the example programs as tests. This
approach has been superceded by one based on our own dedicated test runner
(`attest`).

The test runner requires `numdiff` and python 3.5 or newer to run.

## Design goals

The goal of the test suite is to design a system that lets IBAMR developers
easily write unit tests for small pieces of functionality. The tests should be
compiled by the build system like other example programs. The test runner should
be completely separate from the build system and should be able to run tests in
parallel and, when requested, use multiple MPI processes for each test.

Furthermore: by decoupling the test runner from the build system we accomplished
the following:
1. one can easily run tests in parallel
2. tests that fail to run are marked as such instead of producing no output
3. we can launch tests with `mpiexec` to test IBAMR's parallel capabilities
4. one executable can easily correspond to multiple tests. For example:
   `tests/IBFE/interpolate_velocity_01.cpp` corresponds to eight distinct tests
   (four serial and four parallel).

At the current time test input and output files are symbolically linked and not
copied from the source directory into the build directory. This makes
manipulating input and output files easier since changes in the test directory
are automatically propagated to the source directory.

## actually running tests

*note*: the test runner requires `numdiff` and python 3.5 or newer to run.

At the current time one needs to inform `configure` about the `numdiff` and
`mpiexec` executables in order to run the test suite. This can be done by
providing them as arguments to configure, e.g.,
```shell
../configure MPIEXEC=$MPIEXECBIN                                       \
             NUMDIFF=$NUMDIFFBIN                                       \
             # other configure flags go here...
```
where `MPIEXECBIN` and `NUMDIFFBIN` are paths to both executables.

One can compile all test executables by running
```
make tests
```
inside the IBAMR build directory. This command will also create symbolic links
in the build directory to all known test input and output files.

This command also generates a small configuration file `attest.conf` which
contains default settings for `attest`. These settings are overridden by any
flags passed to the `attest` executable.

after compiling the tests via, e.g., `make -j24 tests`, one can run the tests by
invoking `attest`:
```
./attest
```
`attest` will automatically locate tests (defined by the input file, executable,
and output file triples) and run them. One can executable `attest` in parallel
by running, e.g.,
```
./attest -j8
```
to use 8 cores. One can execute a subset of all tests with the `-R` flag:
```
./attest -j8 -R hmax
```
will only run tests whose file name includes `hmax`.

## Writing a new test

### What files constitute a test

A new test consists of three files:
1. an input file (i.e., what all the example programs use) that will be read by
   `AppInitializer`
2. a source file that will be compiled into an executable. Multiple tests may
   use the same executable.
3. an output file. This has the same base name as the input file but ends in
   `.output` instead of `.input`.

The naming convention is that the test name is given by the name of the input
file up to, but not including, the `.input` suffix. The source file should have
the same name as the input file up to the first period. For example: the first
interpolation test has the following files:
- `interpolate_velocity_01.a.mpirun=4.input`
- `interpolate_velocity_01.cpp` (which matches the name of the input file, up to
  the first period)
- `interpolate_velocity_01.a.mpirun=4.output`

Another test which uses the same input file is
- `interpolate_velocity_01.b.input`
- `interpolate_velocity_01.cpp`
- `interpolate_velocity_01.b.output`

Note that these tests have the same source file (and will therefore use the same
executable): one way to add new tests is to simply add new input and output
files for existing test executables.

### sending information to `attest` about a test
Some test-specific options in `attest` can be set by storing data between periods
in the input and output files. `attest` currently supports two arguments supplied
in this way:
1. Tests can be executed with `mpirun` by supplying `.mpirun=X.` in the file names.
For example, the test corresponding to`interpolate_velocity_01.a.mpirun=4.input`
and `interpolate_velocity_01.a.mpirun=4.output` will be run with 4 MPI processes.
2. Tests can be run and then started again from some previously generated checkpoint
by specifiying `.restart=X.` in the file names. For example, the test with input file
`explicit_ex4_2d.restart=50.input` will be run to completion and then started a second
time with the additional command-line arguments of `./restart/` and `50` to indicate
that there is restart data in the `./restart/` directory and that we should resume at
checkpoint `50`.

### requirements on tests

Each input file should contain the following section:
```
Main {
// ...
   log_file_name               = "output"
   log_all_nodes               = FALSE
// ...
}
```
that is, the test runner assumes that all output goes to a file simply named
`output`. The test runner will compare this file to the provided output file to
determine whether a test passed or failed.

The intent of this is the following: rather than assertion-based testing, one
can output a bunch of data (norms, computed volumes, etc) to a log file. We
compare those values (possibly hundreds of lines of output) against a known log
file to determine whether or not the test has passed.

*Important*: the number of solver iterations is usually not a stable quantity:
small changes to the library may, for example, cause the number of iterations to
change from 5 to 6 while the residual changes only by a very small amount. We
recommend disabling logging iteration counts inside `IBHierarchyIntegrator` by
writing, for example,
```
IBHierarchyIntegrator {
   start_time          = START_TIME
   end_time            = END_TIME
   grow_dt             = GROW_DT
   num_cycles          = NUM_CYCLES
   regrid_cfl_interval = REGRID_CFL_INTERVAL
   dt_max              = DT
   error_on_dt_change  = ERROR_ON_DT_CHANGE
   enable_logging      = ENABLE_LOGGING
   enable_logging_solver_iterations = FALSE
}
```

### writing a simple test

One can write a very simple test that just prints 'hello, world' to the screen
with the following files:
- `hello_world.input`: a blank input file. We don't necessarily need to ever
  read the input file, but it does need to exist to identify a test.
- `hello_world.cpp`: source code. In this case
```cpp
#include <fstream>

int main()
{
    std::ofstream out("output");
    out << "hello, world\n";
}
```
again, it doesn't matter if we ever use `AppInitializer` or not: all that
matters is that the relevant test output is stored in a file `output` created in
the working directory of the executed test.
- `hello_world.output`: known test output. In this case
```
hello, world
```
Once the test is written we need to add the executable to the `Makefile.am` file
in the relevant test subdirectory. Suppose we wanted to add our new test to the
`IBTK` tests. The current makefile is
```make
include $(top_srcdir)/config/Make-rules

EXTRA_PROGRAMS = elem_hmax_01 elem_hmax_02 mpi_type_wrappers

elem_hmax_01_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2
elem_hmax_01_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
elem_hmax_01_SOURCES = elem_hmax_01.cpp

elem_hmax_02_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=3
elem_hmax_02_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
elem_hmax_02_SOURCES = elem_hmax_02.cpp

mpi_type_wrappers_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2
mpi_type_wrappers_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
mpi_type_wrappers_SOURCES = mpi_type_wrappers.cpp

tests: $(EXTRA_PROGRAMS)
	if test "$(top_srcdir)" != "$(top_builddir)" ; then \
	  ln -f -s $(srcdir)/*input $(PWD) ; \
	  ln -f -s $(srcdir)/*output $(PWD) ; \
	fi ;
.PHONY: tests
````

we would add our new test as a new executable by changing this to
```make
include $(top_srcdir)/config/Make-rules

EXTRA_PROGRAMS = elem_hmax_01 elem_hmax_02 mpi_type_wrappers hello_world # *

elem_hmax_01_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2
elem_hmax_01_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
elem_hmax_01_SOURCES = elem_hmax_01.cpp

elem_hmax_02_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=3
elem_hmax_02_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
elem_hmax_02_SOURCES = elem_hmax_02.cpp

mpi_type_wrappers_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2
mpi_type_wrappers_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS)
mpi_type_wrappers_SOURCES = mpi_type_wrappers.cpp

hello_world_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2 # *
hello_world_LDADD = $(IBAMR_LDFLAGS) $(IBAMR2d_LIBS) $(IBAMR_LIBS) # *
hello_world_SOURCES = hello_world.cpp # *

tests: $(EXTRA_PROGRAMS)
	if test "$(top_srcdir)" != "$(top_builddir)" ; then \
	  ln -f -s $(srcdir)/*input $(PWD) ; \
	  ln -f -s $(srcdir)/*output $(PWD) ; \
	fi ;
.PHONY: tests
```
where lines ending with `# *` are new (of course, adding that comment to the
real make file is not necessary, but it helps us see the changes here). As
usual, one will need to run `autoreconf` after changing an automake file.

The rest of the test infrastructure looks in subdirectories of `tests` for input
and output files: there is no need to record any more information than the
compilation instructions for the test executable.

### adding a new test directory

One can add new test directories in the normal way: simply add it to the end of
`AC_CONFIG_FILES` in `configure.ac`. New directories should be structured in the
same way as `tests/IBTK/`: take a look at `tests/IBTK/Makefile.am` to see how to
do it.

### dealing with additional input files

Some tests, such as `tests/multiphase_flow/free_falling_cyl_cib.mpirun=4.input`,
require some data files in addition to the standard input file. For example:
some classes take, as input, file names of geometry files that are assumed to be
in the current directory. This won't work with `attest` since `attest` always
runs tests in temporary directories (i.e., neither the build nor source
directories). At the current time, the best way to handle this is to let the
executable load the data files itself from the original source directory. For
this test, in particular, we do the following with automake:
```make
free_falling_cyl_cib_CXXFLAGS = $(AM_CXXFLAGS) -DNDIM=2
-DSOURCE_DIR=\"$(abs_srcdir)\" free_falling_cyl_cib_LDADD = $(IBAMR_LDFLAGS)
$(IBAMR2d_LIBS) $(IBAMR_LIBS) free_falling_cyl_cib_SOURCES =
free_falling_cyl_cib.cpp
```
this way the absolute path to the source directory is available, as a
preprocessor constant, to the input file. The program then copies the necessary
data file itself:
```cpp
{
    std::ifstream structure_vertex_stream(SOURCE_DIR "/cylinder2d_free_fall.vertex");
    std::ofstream structure_cwd("cylinder2d_free_fall.vertex");
    structure_cwd << structure_vertex_stream.rdbuf();
}
```
after this code, which is at the top of `main` executes, the required input file
will be copied from the source directory into the actual test execution directory.