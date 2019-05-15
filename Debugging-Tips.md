This page collects a few suggestions and strategies for debugging IBAMR codes. Most applications that use IBAMR use MPI, which is the main source of complexity in locating bugs and causes of crashes.

All of these fixes assume that the program being debugged is compiled with debug information. It is possible, but more difficult, to compile without debugging information since line numbers (and some function names, due to inlining) will no longer be visible. For development purposes it is usually a good idea to compile with both optimizations and debugging enabled, but not all features of the debugger will be available with optimized code (again due to inlining).

# Suggestions for dealing with bugs and crashes
If you have an example that reliably encounters a bug then you have already made good progress towards eliminating the bug. It helps a lot to also do the following:
1. Try to reproduce the bug with a smaller number of grid points.
2. Try to reproduce the bug with fewer processors.
3. Try to remove any function calls that are not related to the bug (such as saving output).
Removing extra code will make the bug more obvious (even if we are still using a debugger) and will make the program run faster, which is always helpful (it may take a few different runs to locate the bug).

# Strategy 1: run a debugger in parallel
A straightforward way to debug MPI codes is to simply launch GDB with `mpirun`:
```
  mpirun -np 4 xterm -e gdb --args ./my_executable ./my_input_file
```
Other terminal emulators, such as `konsole`, can be used above instead of `xterm`. This approach will pop-up four new windows with four copies of GDB running (one for each MPI process).

# Strategy 2: run with valgrind
Valgrind is a program that executes other programs in a simulated environment. Valgrind is very good at finding memory-related bugs (such as freeing the same block of memory twice or reading uninitialized memory). One can execute a program with valgrind in the following way:
```
valgrind ./executable exec.input
```
Thats it: no recompilation needed.

Valgrind can also generate information on where a program spends most of its time:
```
valgrind --tool=callgrind ./executable exec.input
```
here valgrind will generate a report showing how many instructions (and how much estimated wall time) was used in each function. KcacheGrind is a good way to visualize the output.

Valgrind can also be used when running a program over an MPI network, though it is a bit tricky. Valgrind needs to replace some MPI libraries with its own implementation to work correctly, so its own MPI wrappers must be loaded with the `LD_PRELOAD` environment variable to work correctly. A real example of a shell script that does this the following:
```bash
#!/bin/bash
PREFIX=/not_backed_up/drwells/spack/opt/spack/linux-ubuntu16.04-x86_64/gcc-8.2.0/valgrind-3.14.0-qvjiq77owndyxfjkiy3u3tfhefocpzm5

LD_PRELOAD=$PREFIX/lib/valgrind/libmpiwrap-amd64-linux.so   \
           mpich-mpirun -np 2 $PREFIX/bin/valgrind ./free_falling_cyl_constraint_ib ./*.input
```
Here valgrind is installed under `$PREFIX` and (on this particular machine) the MPI wrapper library is `libmpiwrap-amd64-linux.so` (this is different for different platforms). Executing this script yields
```
==38998== Conditional jump or move depends on uninitialised value(s)
==38998==    at 0x6F2A15: IBAMR::IBHydrodynamicSurfaceForceEvaluator::~IBHydrodynamicSurfaceForceEvaluator() (I
BHydrodynamicSurfaceForceEvaluator.cpp:188)                                                                   
==38998==    by 0x6F2A97: IBAMR::IBHydrodynamicSurfaceForceEvaluator::~IBHydrodynamicSurfaceForceEvaluator() (I
BHydrodynamicSurfaceForceEvaluator.cpp:191)                                                                   
==38998==    by 0x47BABD: SAMRAI::tbox::Pointer<IBAMR::IBHydrodynamicSurfaceForceEvaluator>::deleteObject() (Po
inter.C:112)                                                                                                  
==38998==    by 0x468F28: SAMRAI::tbox::Pointer<IBAMR::IBHydrodynamicSurfaceForceEvaluator>::~Pointer() (Pointe
r.I:43)                                                                                                       
```
which correctly indicates that there is a memory access bug inside `IBHydrodynamicSurfaceForceEvaluator`. In this case the line number is not quite right (see #564) but valgrind did find the correct function.