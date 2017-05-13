# How to Contribute
Welcome! Thanks for contributing. This document is meant to help you get started -- not keep you from it. If you have any questions or if you find an error - email the developer mailing list and let us know!

> Note: This document is a work in progress, please direct any unanswered questions to the mailing list

## Contents
* [Developer mailing list](#developer-mailing-list)

* [Work flow](#work-flow) (includes pull request protocol)

* [Project tree layout](#project-tree-layout)

* [How to build an external application](#how-to-build-an-external-application)

* [How to add to the library](#how-to-add-to-the-library)
* [How to add a new class](#adding-a-new-class-to-an-existing-directory)

* [How get a new directory to build](#how-get-a-new-directory-to-build)

* [Tests](#tests)

* [Code Formatting](#code-formatting)

* [When to format](#when-to-format)

* [Pre-commit hook](#pre-commit-hook)

* [How to format old changes](#how-to-format-old-changes)

* [Code Style](#code-style)


## Developer mailing list 

[IBAMR-dev Google Group](https://groups.google.com/forum/#!forum/ibamr-dev)

Join the developer group and post with any questions, problems, or suggestions you may have. The mailing list is also an invaluable resource to search through for previous remedies to similar problems.

## Work flow
Members of the IBAMR organization on GitHub may be assigned a branch of the main repository. If this is not the case, you may create a [fork](https://help.github.com/articles/fork-a-repo/). Also see [GitHub Guide to Forking](https://guides.github.com/activities/forking/).

In general, IBAMR developers are working towards a work flow inspired by the [giflow](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) work flow ([additional reading](https://guides.github.com/introduction/flow/)). One primary difference is we do not maintain distinct `master` and `dev` branches. 

There are plans to begin official releases that will be packaged and distributed as compressed archives (.tar.gz).

Due to the fact that many changes may occur on master while a developer is working on their branch, it is recommended that the developer rebase their branch onto master before making a pull request.

In summary:
### Git 'Rebase Feature Branch Commits' Workflow
Summary: work from a 'feature' branch, but 'rebase' commits before merge

* Clone the remote repo and create a feature branch

> For example git checkout -b myusername/update-strain-rate

* Commits are made to the feature branch locally
* The feature branch should be pushed to the remote regularly
* Feature branch may be shared by other developers
* Once ready for pull-request to merge into master feature branch commits are rebased (git rebase -i master) into single commit onto tip of master.
* Pull request is made
* Reviewers request changes
* Once changes are made, pull request can be merged

> Note: Rebasing is useful, but has its dangers. Do not rebase a branch and push it to the remote without notifying other developers that have a copy of the branch that you are re-writing history.

### Resources related to git:
[Pull Requests](https://www.atlassian.com/git/tutorials/making-a-pull-request)

[All the Atlassian Git tutorials](https://www.atlassian.com/git/tutorials)

[Re-writing history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

## Project tree layout
_Redacted and annotated_
```
 .
 |-include
 |---ibamr
 |------(this is where all headers go for ibamr library classes)
 |-lib
 |---(this is where the Makefile.am lives that defines what is built with `make lib`)
 |-m4
 |---(macros the configure uses to find out how to link to petsc, libmesh, etc)
 |-scripts
 |----(scripts for development)
 |-src
 |---(this is the where the source code for the main library lives)
 |-doc
 |---(files related to Doxygen)
 |-examples
 |-------(examples are sorted by method used)
 |-----------(several examples of each method each in their own directory)
 |-tests
 |---(these are likely depreciated)
 |-config
 |-ibtk
 |---config
 |---contrib
 |-------(bundled boost -- only use if libMesh not enabled)
 |-------(bundled Eigen)
 |-------(bundled muparser)
 |-------(bundled autotools)
 |---examples
 |---include
 |---lib
 |---src
```

## How to build an external application

To compile an application that depends on the IBAMR library, it is necessary to link to the IBAMR library. The following Example Makefile for 2D application demonstrates one way to do this:
_2D Makefile_
```make
######################################################################
## Here specify the location of the IBAMR source and the location
## where IBAMR has been built.

IBAMR_SRC_DIR = /path/to/IBAMR_SRC_DIR
IBAMR_BUILD_DIR = /path/to/IBAMR_BUILD_DIR

######################################################################
## Include variables specific to the particular IBAMR build.
include $(IBAMR_BUILD_DIR)/config/make.inc

## Needed for Xcode to capture compiler errors and warnings.
ifdef XCODE_VERSION_ACTUAL
CXXFLAGS += -fno-color-diagnostics
endif

######################################################################
## Build the application.
##
## NOTE: The following assumes that all .cpp files in the present
##       directory are used to build the executable.

SRC = $(wildcard *.cpp)
CPPFLAGS += -MD -MP
PDIM = 2
OBJS = $(SRC:%.cpp=%.o) $(IBAMR_LIB_2D) $(IBTK_LIB_2D)

main2d: $(OBJS)
	$(CXX) $(CXXFLAGS) $(OBJS) $(LDFLAGS) $(LIBS) -DNDIM=$(PDIM) -o $@
clean:
	$(RM) main2d
	$(RM) *.o *.lo *.objs *.ii *.int.c 
	$(RM) -r .libs

-include $(SRC:%.cpp=%.d)
```

Then, for this example, `make main2d` would compile the application using the 2D libraries. 
Setting PDIM = 3 and other instances of `2D` to `3D` would make this compile against the 3D libraries.

_3D Makefile_
```make
######################################################################
## Here specify the location of the IBAMR source and the location
## where IBAMR has been built.
IBAMR_SRC_DIR = /home/elijah/sfw/ibamr/IBAMR
IBAMR_BUILD_DIR = /home/elijah/sfw/ibamr/ibamr_master_build

######################################################################
## Include variables specific to the particular IBAMR build.
include $(IBAMR_BUILD_DIR)/config/make.inc

## Needed for Xcode to capture compiler errors and warnings.
ifdef XCODE_VERSION_ACTUAL
CXXFLAGS += -fno-color-diagnostics
endif

######################################################################
## Build the application.
##
## NOTE: The following assumes that all .cpp files in the present
##       directory are used to build the executable.

SRC = $(wildcard *.cpp)
CPPFLAGS += -MD -MP
PDIM = 3
OBJS = $(SRC:%.cpp=%.o) $(IBAMR_LIB_3D) $(IBTK_LIB_3D)

main3d: $(OBJS)
	$(CXX) $(CXXFLAGS) $(LDFLAGS) $(OBJS) $(LDFLAGS) $(LIBS) -DNDIM=$(PDIM) -o main3d

clean:
	$(RM) main3d_thin exe
	$(RM) *.o *.lo *.objs *.ii *.int.c 
	$(RM) -r .libs

-include $(SRC:%.cpp=%.d)
```

## How to add to the library
If you are modifying code in existing files, there is no need to modify any of the make files. 

### Adding a new class to an existing directory
If you are adding a new class to an existing directory in `src`, you need to place the header with the class declaration in `include/ibamr/` and modify the `lib/Makefile.am` to build the new code when `make lib` is invoked in the build directory.

Example:
I'm going to add a new class called GreatUtility. It will be implemented in MyGreatUtility.cpp and available to other developers via `#include "ibamr/GreatUtility.h"`

It will be included in both 2D and 3D versions of the library, so I add it to the definition of `DIM_INDEPENDENT_SOURCES` in `lib/Makefile.am`

```
## Dimension-dependent libraries
DIM_INDEPENDENT_SOURCES = \
 # this is a very long list, somewhat alphabetized
../src/navier_stokes/StaggeredStokesSolverManager.cpp \
../src/navier_stokes/StokesBcCoefStrategy.cpp \
../src/utilities/ConvectiveOperator.cpp \
../src/utilities/MyGreatUtility.cpp
``` 
Additionally, I need to let it know where to find the header!
```
pkg_include_HEADERS += \
 # this is a very long list, somewhat alphabetized
../include/ibamr/AdvDiffCenteredConvectiveOperator.h \
../include/ibamr/AdvDiffConvectiveOperatorManager.h \
../include/ibamr/GreatUtility.h
``` 

`configure` defines some handy variables that we can use in the Makefile.am if need be. For example, I've realized that MyGreatUtility really only works if libMesh is enabled. I'll delete the line where I added it to `DIM_INDEPENDENT_SOURCES` and put it in a new place:
```
if LIBMESH_ENABLED
  DIM_INDEPENDENT_SOURCES += \
  ../src/IB/CIBFEMethod.cpp \
  ../src/IB/IBFECentroidPostProcessor.cpp \
   # this is a long list, somewhat alphabetized
   ../src/utilities/MyGreatUtility.cpp
```

### How get a new directory to build
> TODO

## Tests
Currently, the majority of the tests in the library are integration tests, specifically usage model tests, that ensure that example applications compile, run, and re-produce results within an acceptable error margin of analytic or past results.

>Note: It is a goal of the development team to move towards more granular unit tests where individual classes and methods are tested. 

More about how to use the `gtest` library to write tests for your contributions can be found [in GTESTS.md in the source directory](https://github.com/IBAMR/IBAMR/blob/master/GTESTS.md).

## Code Formatting
`clang-format` is recommended as a tool to format your code to make sure to conform to the code-style that is used in the IBAMR project. Pre-commit hooks can be set up that check to see if you have formatted the code in conformation to the standards set in `.clang-format`, located in the root directory of IBAMR. 

### When to format
Incremental clang-formatting of changes at each commit made by the developer in question is recommended -- this can be achieved by running clang-format via git, in which case changes are only applied to files changed on this commit.
Example:
```
me@mymachine - $ git status
On branch my_clang_format_example
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   changes.cpp

$ git diff HEAD
      1 diff --git a/changes.cpp b/changes.cpp
      2 new file mode 100644
      3 index 0000000..27fb79b
      4 --- /dev/null
      5 +++ b/changes.cpp
      6 @@ -0,0 +1,3 @@
      7 +int main {
      8 +    return 0;
      9 +}

```
Here, I have added a new file and written some code that does not conform to desired standards.

This can be rectified by running clang-format through git:
```
$ git clang-format --extensions=C,c,cpp,h
changed files:
    changes.cpp
me@mymachine - $ git diff
      1 diff --git a/changes.cpp b/changes.cpp
      2 index 27fb79b..9ad97c2 100644
      3 --- a/changes.cpp
      4 +++ b/changes.cpp
      5 @@ -1,3 +1,4 @@
      6 -int main {
      7 +int main
      8 +{
      9      return 0;
     10  }
```

Now the changed portions of files will conform to the standards defined in the .clang-format file.

### Pre-commit hook
If you, like many people, need a reminder to perform this operation, it is possible to set up pre-commit hooks to force you to do so. if `clang-format` is the name of your clang-format, a script to set up this pre-commit hook is available in the `scripts/` directory.

NOTE: This script will create a file, `.git/hooks/pre-commit` . 
It may require some modification to work in your environment.
```
me@mymachine - $ ./scripts/setup_clang_format_precommit_hook.sh 
me@mymachine - $ ls .git/hooks/pre-commit

.git/hooks/pre-commit
```


### How to format old changes
If you have already committed changes that are not formatted,  see `scripts/reformat.sh` for an example of how to search for files that you would like to format. 
> Note: It is preferable that you only format files related to your changes to avoid churn in otherwise unchanged files. For example, different versions of clang-format can treat the alphabetization of #include statements differently.

In general, to apply changes to an entire file invoke clang-format as follows:

```
me@mymachine - $ clang-format -i -style=file $FILENAME 
```

## Code Style
Here are detailed some items of interest: _items are shown with matching specification present in .clang-format_

- Curly Braces:
        - Should be on their own line:   `BreakBeforeBraces: Allman`
        
- Various white space considerations: 
        - Return type on separate line, above declaration:  `PenaltyReturnTypeOnItsOwnLine: 60`
        - Spaces around operators: `SpaceBeforeAssignmentOperators: true`

- Includes in alphabetical order within a group (i.e. within any block separated by new lines, a group of includes should be in alphabetical order)

- Constructors should be all on one line, or each argument on its own line
`ConstructorInitializerAllOnOneLineOrOnePerLine: true`