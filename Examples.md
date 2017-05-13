Packaged with the library are a number of example applications that demonstrate the construction of models using the methods available through IBAMR.

# Contents
* [Where are the examples?](#locations-of-the-examples)
* [Which of the files contains the source code?](#example-source-code)
* [How to run the examples in the library](#how-to-run-the-examples-in-the-library)
* [Translating examples into your own application](#translating-examples-into-your-own-application)

# Locations of the examples

Examples can be found in the following locations:

```
IBAMR_SRC_DIR
|
├── examples
│   ├── adv_diff
│   ├── advect
│   ├── CIB
│   ├── CIBFE
│   ├── ConstraintIB
│   ├── IB
│   │   ├── explicit
│   │   └── implicit
│   ├── IBFE
│   │   └── explicit
│   ├── IMP
│   │   └── explicit
│   └── navier_stokes
├── ibtk
│   ├── examples
│   │   ├── CCLaplace
│   │   ├── CCPoisson
│   │   ├── PETScOps
│   │   │   └── ProlongationMat
│   │   ├── PhysBdryOps
│   │   ├── SCLaplace
│   │   ├── SCPoisson
│   │   └── VCLaplace
```
# Example source code
The example source code can be found in the file named `example.cpp` in each of these examples. You will notice that these files do not contain a main method. Rather, the example is run from within either `ex_main.cpp` or `test_main.cpp` which contain main methods. 

This is simply a convenience to enable their usage as a part of the (still developing) automated testing executed by our continuous integration system.

# How to run the examples in the library
To run the examples, navigate to the example you are interested in and run `make examples`. This will create executables named `main2d` and `main3d` (not all examples will generate both, some examples are only 2d or only 3d). 
You can then run the example by invoking `./main2d input2d` or `./main3d input3d`

# Translating examples into your own application

Say, for example, you would like to make a model much like the 2D one found in `IBAMR_SRC_DIR/examples/IBFE/explicit/ex0`. 

You could do the following:

```
$ mkdir ~/my_ibamr_app
$ cd ~/sfw/ibamr/IBAMR/examples/IBFE/explicit/ex0/
$ ls
example.cpp  ex_main.cpp  input2d  input2d.test  Makefile.am  Makefile.in  test_main.cpp
$ cp example.cpp input2d ~/my_ibamr_app/.
$ ls ~/my_ibamr_app/
example.cpp  input2d
```
Then, it is necessary to create a [Makefile](https://github.com/IBAMR/IBAMR/wiki/Contributing#how-to-build-an-external-application) in your application's directory (for this example, it is `~/my_ibamr_app`) that links to the IBAMR libs properly, an example of which can be found [here](https://github.com/IBAMR/IBAMR/wiki/Contributing#how-to-build-an-external-application)

Since `example.cpp` does not have a main method due to how it is invoked in the library, you must

1) Re-name the method named `bool run_example` to `int main and discard arugments other than `argc` and `argv`
```diff
  *                                                                             *
  *******************************************************************************/
 
-bool run_example(int argc, char** argv, std::vector<double>& u_err, std::vector<double>& p_err)
+int main(int argc, char** argv)
 {
     // Initialize libMesh, PETSc, MPI, and SAMRAI.
     LibMeshInit init(argc, argv);
```
2) Remove any references to those additional arguments to `run_example`
```diff
-    // resize u_err and p_err to hold error data
-    u_err.resize(3);
-    p_err.resize(3);
-
     { // cleanup dynamically allocated objects prior to shutdown
```
```diff
                      << std::setprecision(10) << hier_cc_data_ops.L1Norm(u_cloned_idx, wgt_cc_idx) << "\n"
                      << "  L2-norm:  " << hier_cc_data_ops.L2Norm(u_cloned_idx, wgt_cc_idx) << "\n"
                      << "  max-norm: " << hier_cc_data_ops.maxNorm(u_cloned_idx, wgt_cc_idx) << "\n";
-                     
-                     u_err[0] = hier_cc_data_ops.L1Norm(u_cloned_idx, wgt_cc_idx);
-                     u_err[1] = hier_cc_data_ops.L2Norm(u_cloned_idx, wgt_cc_idx);
-                     u_err[2] = hier_cc_data_ops.maxNorm(u_cloned_idx, wgt_cc_idx);
+
             }
```

```diff
                      << std::setprecision(10) << hier_sc_data_ops.L1Norm(u_cloned_idx, wgt_sc_idx) << "\n"
                      << "  L2-norm:  " << hier_sc_data_ops.L2Norm(u_cloned_idx, wgt_sc_idx) << "\n"
                      << "  max-norm: " << hier_sc_data_ops.maxNorm(u_cloned_idx, wgt_sc_idx) << "\n";
-                     
-                     u_err[0] = hier_sc_data_ops.L1Norm(u_cloned_idx, wgt_sc_idx);
-                     u_err[1] = hier_sc_data_ops.L2Norm(u_cloned_idx, wgt_sc_idx);
-                     u_err[2] = hier_sc_data_ops.maxNorm(u_cloned_idx, wgt_sc_idx);
+
             }
```

```diff
                  << std::setprecision(10) << hier_cc_data_ops.L1Norm(p_cloned_idx, wgt_cc_idx) << "\n"
                  << "  L2-norm:  " << hier_cc_data_ops.L2Norm(p_cloned_idx, wgt_cc_idx) << "\n"
                  << "  max-norm: " << hier_cc_data_ops.maxNorm(p_cloned_idx, wgt_cc_idx) << "\n"
                  << "+++++++++++++++++++++++++++++++++++++++++++++++++++\n";
-                 
-                 p_err[0] = hier_cc_data_ops.L1Norm(p_cloned_idx, wgt_cc_idx);
-                 p_err[1] = hier_cc_data_ops.L2Norm(p_cloned_idx, wgt_cc_idx);
-                 p_err[2] = hier_cc_data_ops.maxNorm(p_cloned_idx, wgt_cc_idx);
+
```


3) change the return value from `return true` to `return 0` 
```diff
     } // cleanup dynamically allocated objects prior to shutdown
 
     SAMRAIManager::shutdown();
-    return true;
-} 
+    return 0;
+}
 
 void
 output_data(Pointer<PatchHierarchy<NDIM> > patch_hierarchy,
```

Now, with the aforementioned [Makefile](https://github.com/IBAMR/IBAMR/wiki/Contributing#how-to-build-an-external-application) in place, you can run `make main2d` and the example will compile and can be run by invoking `./main2d input2d`. From there, you can modify the application to meet your needs.

A similar process can be used for 3D versions of the examples using a makefile that links to the 3D libraries.
